# 1. Process

## Process is a program in execution. It's an execution of a program. A process has its own memmory space, code and data. A process can have multiple threads. Each thread is a separate path of execution within the process.

## Key note:

- A process is an instance of a program in execution.
- A process has its own memory space, code and data.
- A process can have multiple threads, which are separate paths of execution within the process.

# 2. Thread

## A thread is a separate path of execution within a process. A thread shares the same memory space, code and data with other threads in the same process. A thread can be created by extending the Thread class by implement the Runnable interface.

```
// Example of creating a thread by extending the Thread class
class MyThread extends Thread {
    public void run() {
        System.out.println("This is a thread created by extending the Thread class.");
    }
}
// Example of creating a thread by implementing the Runnable interface
class MyRunnable implements Runnable {
    public void run() {
        System.out.println("This is a thread created by implementing the Runnable interface.");
    }
}
```

## Key note:

- A thread is a separate path of execution within a process.
- A thread shares the same memory space, code and data with other threads in the same process.
- A thread can be created by extending the Thread class or by implementing the Runnable interface.

# 3. Thread Lifecycle

## A thread can be in one of the following states: New, Runnable, Running, Blocked, Waiting, Timed Waiting and Terminated.

- New: A thread is in the new state when it is created but not yet started.
- Runnable: A thread is in the runnable state when it is ready to run but not yet running.
- Running: A thread is in the running state when it is executing.
- Blocked: A thread is in the blocked state when it is waiting for a monitor lock
- Waiting: A thread is in the waiting state when it is waiting for another thread to perform a specific action.
- Timed Waiting: A thread is in the timed waiting state when it is waiting for another thread to perform a specific action for a specified amount of time.
- Terminated: A thread is in the terminated state when it has completed its execution or has been terminated by another thread.

## Key note:

- A thread can be in one of the following states: New, Runnable, Running, Blocked, Waiting, Timed Waiting and Terminated.
- A thread can transition between these states based on its execution and interactions with other threads.

# 4. Thread Synchronization

## Thread synchronization is the process of controlling the access of multiple threads to shared resources. It is used to prevent race conditions and ensure that only one thread can access a shared resource at a time. Thread synchronization can be achieved using the synchronized keyword, locks and semaphores.

```

```
