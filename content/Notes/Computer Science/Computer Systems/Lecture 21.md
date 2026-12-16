#cs #ComputerSystems #C 

# Synchronization Continued

## Condition Variables for Disk Reads

![[Pasted image 20261215143538.png]]

In this example, `scheduleRead()` in inside the mutex to ensure that there is a thread actually waiting for when the `readComplete` signal is fired. Namely, if `scheduleRead()` was outside of the mutex, the `read()` procedure would call `scheduleRead()` and when the read is completed the ISR calls the `onReadComplete()` procedure which acquires the mutex, signals the readComplete condition variable, and unlocks, except there is no thread waiting for the signal in the waiting queue of that condition variable, then when the rest of `read()` runs that thread will acquire the mutex and then wait forever since it scheduled the read before it was able to wait.

![[Pasted image 20261215144250.png]]

The main issue is the race condition occurring between the signal and the waiting thread: if the thread cannot go into the wait queue before the signal is returned then the waiting thread will wait forever. To fix this we put both the check and the signal inside of the mutex, making them atomic and allowing for wait to occur before the signal.

## Reading, Writing, and Efficiency

![[Pasted image 20261215144724.png]]

Concurrent data access is bad, but if that concurrent access is not changing the underlying data then it isn't a problem. Specifically, it does not make sense for us to bottleneck our code by only allowing 1 thread to read shared data at a time when the data is not being changed by it. For this reason we draw the distinction between reading and writing threads, reading threads only read shared data, so we can allow them to access the mutex concurrently with other reading threads. But, writing threads modify the underlying data so they still need exclusive access.

To implement this in our mutex we allow it to have three different states: free, held for reading, or held for writing. When it is held for reading we can let multiple readers access it.

![[Pasted image 20261215145204.png]]

This implementation is similar to reference counting, as we count how many reading threads have access to the mutex when it is locked for reading only, every time we unlock the mutex held for reading we decrement the reading thread count, once that hits zero we free the mutex.

### Fairness

![[Pasted image 20261215145409.png]]

When we allow read only concurrency this creates an equity issue as the lock could remain held by reading threads forever if many reading threads keep accessing the lock. To solve this problem we have two choices, firstly if a writer attempts to access the lock but fails, we can choose to prevent any new reading threads from accessing it, so eventually the writer can acquire it. Or, we can allow new reading threads while the writer waits, this allows more threads to run but could cause the writer to wait for a long time.

## Semaphores

![[Pasted image 20261215145750.png]]

A semaphore is an atomic counter (the check and increment/decrement occur simultaneously) that all threads can access, except its count can never go below 0, and if a thread attempts this it will be blocked.

The operations are `P(s)` or `wait(s)` where `s` is the semaphore. This decrements `s` but if `s == 0` the thread attempting to decrement is blocked until `s>0` and then the semaphore is decremented.

`V(s)` or `signal(s)` increments the semaphore and unblocks waiting threads if necessary.

![[Pasted image 20261215150217.png]]

![[Pasted image 20261215150319.png]]

In essence, semaphores are just a way to count threads and ensure only $n$ threads are accessing data at once. If we have $n$ slots available in our semaphore then whenever a thread wants to join, the count is decremented, but if the count reaches 0 and a thread wants to join, that thread is blocked. Whenever a thread terminates it increments the count (available slots) and signals waiting threads.

![[Pasted image 20261215150634.png]]

![[Pasted image 20261215151022.png]]

## Implementing Semaphores

![[Pasted image 20261215151047.png]]

We can implement a mutex using semaphores by initializing a semaphore with 1, representing the one available mutex. Then, whenever threads want to access shared data, they call `wait()`, which decrements the count and lets them access the data if the count is 1, or if the count is 0 the thread is forced to wait until the count is back to 1. When a thread terminates it calls `signal()` which increments the count and signals waiting threads.

![[Pasted image 20261215151426.png]]

In this example `readComplete` is the semaphore which we would initialize to zero, the `read()` procedure schedules the read and then calls wait on the semaphore, which unless the read has completed already, the count will still be zero and the thread will wait until it is signaled by the `onReadComplete()` procedure.

We don't face the same problem as before with a potential race condition because we can signal and wait in any order. This is because signal and wait are both atomic so they cannot be interleaved, and the semaphore signal is always received by threads.

![[Pasted image 20261215152319.png]]

![[Pasted image 20261215152412.png]]

If thread B is dependent on thread A, then we can initialize a semaphore for B to 0, then have thread A signal that semaphore when it finished.

If both threads A and B depend on each other, we initialize a semaphore for each of them to 0, then when thread A runs we signal semaphore A, then wait for semaphore B, when B runs we signal semaphore B then wait for semaphore A. In this case we must signal before we wait because if both threads wait before they signal then neither will ever move.

![[Pasted image 20261215153248.png]]

If we want to wait for say 100 threads to complete, we can create a semaphore with initial value 0, then create 100 threads where when each thread terminates it signals the semaphore, then in the main procedure we can run a for loop up to 100 where the code in the loop just runs wait. For example:

```C
uthread_sem_t done = uthread_sem_create(0);

void *worker(void *arg) {
  // do the work
  uthread_sem_signal(done);   
  return NULL;
}

// in main:
for (int i = 0; i < N; i++)
  uthread_create(worker, NULL);

for (int i = 0; i < N; i++)
  uthread_sem_wait(done);     // collect N "finished" tokens
```

Where `uthread_sem_wait(done)` only returns when the semaphore's count is greater than 0.

![[Pasted image 20261215153549.png]]

![[Pasted image 20261215153624.png]]

In deadlock, there are multiple threads competing for the same data access, but are also dependent on other threads to complete. This creates the issue of one thread acquiring a lock for x, y, and z, doing the work it needs and then unlocking x and y but still holding z because its waiting on another thread's signal, then another thread could come and lock x and y, but if this thread has to wait for a signal from the original thread, and the signal the original thread is waiting for needs lock x and y then we reach a deadlock where neither thread can move.

![[Pasted image 20261215153713.png]]

In live-lock, the threads are trying to prevent deadlock, but by doing so reach another form of standstill. In this example, the thread uses `tryLock()` which takes the lock if its free, but returns false instead of sleeping if it is not, but with this polite approach this thread could just end up cycling between having lock1 and lock2, never having both.

![[Pasted image 20261215154522.png]]

![[Pasted image 20261215154611.png]]

## Recursion

![[Pasted image 20261215154653.png]]

With recursive functions that call to a lock a mutex, its thread can hold the mutex and be able to unlock it, but when the function recurses to call lock again, it will still  have to wait even though it actually holds the mutex. This is an issue as the only thread able to unlock the mutex has just went to sleep. 

To fix this we introduce a re-entrant mutex, which allows a lock to be acquired more than once if and only if it is being acquired by the same thread, and the mutex is only released if unlock is called as many times as the lock was called. Each lock will increment the count and each unlock will decrement it, releasing at zero.

## Finding Deadlocks

![[Pasted image 20261215155324.png]]

![[Pasted image 20261215155531.png]]

## Dining Philosophers

![[Pasted image 20261215155621.png]]

![[Pasted image 20261215155655.png]]

![[Pasted image 20261215155721.png]]

## Avoiding Deadlocks

![[Pasted image 20261215155750.png]]

![[Pasted image 20261215155853.png]]

In practice to avoid deadlocks, we should try to avoid having multiple threads, shared variables, and many different locks. If we must use many different locks we should implement a hierarchy so that to acquire a lock, a thread must first acquire all locks before it. This means that any thread with a specific lock $i$ will already have all higher order locks as well, so any thread waiting for lock $i$ cannot have any locks lower than $i$, this way we avoid deadlock as the thread with $i$ is not waiting for any locks from the thread waiting for lock $i$.
## In Summary

![[Pasted image 20261215160010.png]]

