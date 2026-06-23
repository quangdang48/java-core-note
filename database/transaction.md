# Database Transaction & ACID

Notes from a session on transactions, `@Transactional`, and the race condition during user registration.

---

## 1. ACID — the 4 properties every transaction must guarantee

| Letter | Property | Answers the question | Who/what guarantees it |
|---|---|---|---|
| **A** | Atomicity | "If one of N writes fails, is anything half-written?" | `@Transactional` (Spring) + transaction log (DB) |
| **C** | Consistency | "Can the DB hold two rows with the same email?" | UNIQUE, FK, CHECK constraints (schema) |
| **I** | Isolation | "Do two concurrent requests 'see' each other and produce wrong results?" | Isolation level (READ COMMITTED / SERIALIZABLE...) |
| **D** | Durability | "After a 200 OK response, is the data definitely still there?" | WAL / fsync (DB engine) |

---

## 2. Atomicity — all-or-nothing

**Definition:** a transaction is an indivisible unit of work. It happens **entirely or not at all**. There is no "ran halfway" state.

### Classic example — money transfer

```java
@Transactional
public void transfer(Long fromId, Long toId, BigDecimal amount) {
    Account from = accountRepository.findById(fromId).get();
    Account to = accountRepository.findById(toId).get();

    from.setBalance(from.getBalance().subtract(amount));  // debit A
    accountRepository.save(from);

    // crash here → without atomicity = money vanishes

    to.setBalance(to.getBalance().add(amount));           // credit B
    accountRepository.save(to);
}
```

- **No atomicity:** crash after `save(from)` → A debited, B not credited → money lost.
- **With atomicity:** crash mid-way → everything rolls back, DB returns to its original state. Only 2 outcomes: both saves succeed, or no statement takes effect.

### Mechanism underneath: WAL / Undo log

- On UPDATE/INSERT inside an uncommitted transaction, the DB does **not** drop the old data; it writes the change to a log first (WAL in Postgres, undo log in MySQL/InnoDB).
- Each statement produces a log entry: "what changed, what the old value was".
- `COMMIT` → marks the transaction complete, changes become officially durable.
- `ROLLBACK` → reads the log backwards, reapplies old values, undoes each change.
- → Rollback is "free" even after 10 statements — the DB undoes based on the log; you don't track undo yourself.

### What atomicity does NOT protect (common misconception)

`@Transactional` only covers operations **within the same transactional resource** (usually one DB connection). It can NOT roll back:
- Sending email / SMS
- Calling an external REST API
- Writing a file
- Publishing a message to a queue (Kafka/RabbitMQ) — unless using a **transactional outbox** pattern

→ Real systems: persist to DB inside the transaction → commit → then publish event / send email (e.g. `@TransactionalEventListener(phase = AFTER_COMMIT)`). Avoids emailing a user whose transaction later rolls back.

---

## 3. Consistency — the DB is always in a valid state

A transaction moves the DB from **one valid state to another valid state**, never violating a constraint / rule / invariant.

"Valid" includes: UNIQUE, FOREIGN KEY, CHECK, NOT NULL. Example: with `email UNIQUE`, no transaction — whatever bug exists in the code — may commit two rows with the same email. The DB enforces this itself.

**Key distinction:**
- **Atomicity = the mechanism** (how all-or-nothing is guaranteed).
- **Consistency = the goal/result** (the DB always stays valid).
- Atomicity + Isolation + constraints are the tools used to achieve Consistency.

---

## 4. Isolation — concurrent transactions don't corrupt each other

Ideal: each transaction feels like it runs **alone**, even though hundreds run in parallel.

### Isolation levels (safety vs performance trade-off)

| Level | Description | Remaining problem |
|---|---|---|
| READ UNCOMMITTED | Reads even uncommitted data | Dirty read |
| READ COMMITTED (Postgres default) | Reads only committed data | Non-repeatable read |
| REPEATABLE READ (MySQL InnoDB default) | Re-reading within a transaction gives the same result | Phantom read; the "two duplicate INSERTs" race can still happen |
| SERIALIZABLE | As if transactions ran sequentially | Slowest, safest |

### Why Isolation doesn't stop two duplicate-email INSERTs

`existsByEmail()` (SELECT) and `save()` (INSERT) are **two separate statements**, not one atomic "check-and-insert". Under READ COMMITTED / REPEATABLE READ, having A and B both SELECT before anyone INSERTs is **valid per Isolation** — neither sees the other's uncommitted data, so both legitimately see the email as "not existing".

→ This is a **TOCTOU race condition** (Time-Of-Check to Time-Of-Use): not there at check time, already there at use (insert) time.

---

## 5. Durability — once committed, it's permanent

Once a transaction has **committed**, the data persists permanently, surviving power loss / crash / OS restart.

**Mechanism:** a successful `COMMIT` means the WAL is already flushed to disk (not just RAM/cache). If the server crashes afterward → on restart, the DB reads the WAL and **replays** transactions that were committed but not yet written to the main data files.

Link: `register()` returns `200 OK` → the transaction has committed → even if the server crashes a second later, the user is still there when it comes back up.

---

## 6. Case study: `register()` and the duplicate-email race condition

### Original code

```java
@Transactional
public User register(RegisterRequest request) {
    if (userRepository.existsByUsername(...)) throw ...;  // SELECT #1
    if (userRepository.existsByEmail(...)) throw ...;     // SELECT #2
    User user = User.builder()...build();
    return userRepository.save(user);                     // INSERT
}
```

3 separate SQL statements (2 SELECT + 1 INSERT), sent at 3 different moments.

### The race condition

```
t1   A: existsByEmail → false
t2   B: existsByEmail → false      (A hasn't inserted yet)
t3   A: save → INSERT OK
t4   B: save → INSERT ??? (duplicate email)
```

Both A and B pass the check because the email didn't exist at check time.

### Who stops B? → the UNIQUE constraint, NOT `@Transactional`

- `@Transactional` only guarantees atomicity **within one method / one transaction**. It doesn't know about or block two transactions running in parallel. The race happens **between** the two transactions → that's the Isolation domain, not Atomicity.
- The **UNIQUE constraint** (Consistency) is the real line of defense. It blocks at INSERT time, regardless of whether the two transactions "saw each other".

```sql
ALTER TABLE users ADD CONSTRAINT uk_users_email UNIQUE (email);
```

At `t4`, B's INSERT is rejected by the DB with `DataIntegrityViolationException`.

### Java code must catch it to return 409 instead of 500

```java
@Transactional
public User register(RegisterRequest request) {
    if (userRepository.existsByUsername(request.getUsername()))
        throw new BusinessException(ErrorCode.ERROR_409_2002);
    if (userRepository.existsByEmail(request.getEmail()))
        throw new BusinessException(ErrorCode.ERROR_409_2003);
    User user = User.builder()...build();

    try {
        return userRepository.save(user);
    } catch (DataIntegrityViolationException e) {
        // race at save time — DB detected the duplicate that the two exists() checks missed
        throw new BusinessException(ErrorCode.ERROR_409_2003);
    }
}
```

### Role of each layer

| Layer | Role |
|---|---|
| `existsByEmail/Username` (code check) | **UX optimization** — fail early, friendly message. NOT a reliable duplicate guard (has a race window) |
| **UNIQUE constraint (DB)** | The **real, 100%-reliable** duplicate guard, no matter how many parallel requests |
| `@Transactional` | Atomicity **within one request**. Does NOT stop two requests from colliding |
| `try-catch DataIntegrityViolationException` | Translates a DB-level error into a business-level error (409 Conflict) the client understands |

---

## 7. When `@Transactional` actually saves you

It only matters when there are **≥ 2 write statements (INSERT/UPDATE/DELETE)** in the same method.

```java
@Transactional
public User register(RegisterRequest request) {
    User saved = userRepository.save(user);       // write #1: OK
    walletService.createDefaultWallet(saved);      // write #2: FAILS
    return saved;
}
```

- **WITH `@Transactional`:** write #1 isn't truly committed yet (sits in the log). #2 throws → ROLLBACK → undoes #1 too. DB is clean, no user.
- **WITHOUT `@Transactional`:** write #1 auto-commits immediately, permanently. #2 throws → #1 can't be undone → an **orphan user** (user exists, no wallet) → NullPointerException later when code fetches the wallet.

### With only 1 INSERT, is `@Transactional` redundant?

Not redundant, because:
1. **Future-proofing** — the service layer often gains steps (wallet, role, audit log, event). Having it ready is a good convention, avoids forgetting later.
2. **Keeps `exists` + `save` in one transaction/connection** — avoids connection-pooling edge cases (transaction-per-statement may use different connections).

> Note: with a **single INSERT**, if the INSERT fails it creates no row on its own — transaction or not. `@Transactional` doesn't "save" a single-INSERT failure. It saves you with **multiple writes**: the first write succeeds, a later one fails → rollback so no orphan data is left behind.

---

## TL;DR

- **ACID** = Atomicity (the all-or-nothing mechanism), Consistency (the valid-state goal), Isolation (concurrency isolation), Durability (commit = permanent).
- `@Transactional` = atomicity within one request. Does not stop a race between two requests.
- The real duplicate-email/username guard = the **UNIQUE constraint** (DB level), not the code-level `exists()` check.
- `exists()` checks are only a UX optimization; they have a race window (TOCTOU).
- Catch `DataIntegrityViolationException` to translate the DB error into a 409 Conflict.
- Atomicity can't roll back side effects outside the DB (email, REST, queue) → use AFTER_COMMIT / the outbox pattern.
