
# Synchronization

> How do we prevent concurrent access of data to allow threads to coordinate without unpredictable behaviour.

![[Pasted image 20261209012210.png]]

After implementing threads, we made our CPU far more efficient by allowing for parallelism in our code, but now we face a new issue: concurrency.

That is, what happens when two threads running at the same time are accessing the same data? And how do we manage the control flow between our threads when they depend on each other?

These problems are addressed with synchronization, which will ensure mutual exclusion (xor) of critical code, so only one thread can be working with it at a time. Synchronization also allows threads to wait for and signal events.

![[Pasted image 20261209012911.png]]

If two different threads are working on this stack, we can run into a lot of unpredictable outcomes, which we would like to avoid. 

Can we solve this problem by using a different data structure for our stack like linked lists?

![[Pasted image 20261209013139.png]]

![[Pasted image 20261209013152.png]]

Even with a linked list concurrent access still causes an error (if we are running only one thread at a time with no pre-emption then it is fine). Here is an example of what could have gone wrong:

![[Pasted image 20261209013421.png]]

In this example their operations are interleaved as follows:
1. The push thread sets its element's next pointer to the top of the stack
2. The pop thread creates a pointer to the top of the stack
3. The pop thread sets the top to the node below the top
4. The pop thread returns the old top and frees it
5. The push thread sets the top of the stack to its element

This creates a memory leak as we do not have any pointer to the new top that was created by pop, and the new top node has a dangling pointer. 

![[Pasted image 20261209014522.png]]

Shared data is any data that can be accessed by multiple threads, and we consider concurrent access of shared data a bug. A code is considered a critical section if it accesses shared data. A race condition is bug wherein a shared data is accessed by multiple threads and at least one is updating the shared data, creating unpredictable program behaviour. Mutual exclusion is a mechanism that prevents concurrent access of shared data.

## Locks

![[Pasted image 20261209014831.png]]

A threads needs a lock whenever it wants to access shared data. A lock can only be held by one thread at a time, and a thread wanting to access shared data must wait for the lock to become available if it is already being used by another thread. Threads use `lock` to acquire a lock, otherwise they wait, and they use unlock to release it.

![[Pasted image 20261209015216.png]]

![[Pasted image 20261209015333.png]]

![[Pasted image 20261214193520.png]]

![[Pasted image 20261214193555.png]]

This naive approach fails because for a thread to first obtain a lock, it first needs to check the lock, and then only claim it when it is free. This just creates another race condition, as one thread could check, see its available, then before it can claim it, another thread checks and see its available, then both set the lock to "1" and claim it.

![[Pasted image 20261214193812.png]]

This leads to the creation of the atomic memory exchange instruction. This instruction allows for reading and writing to be performed at once, simultaneously, without any possibility for other instructions to be interleaved into it. 

The semantics of this instruction are not sequential, they occur at the same time in the form of a swap: the data stored in memory at the address in `r[a]` is copied into `r[v]`, and the data in `r[v]` is copied into the memory at the address stored in `r[a]`. (switch the memory at the address in register a with the data stored in register v).

![[Pasted image 20261214194338.png]]

To pull this off, we need to use the memory bus because it controls the CPU's access to memory, and we could have multiple CPU cores trying to access that memory, when we only want one of them to be able to in this case, and a single core only controls itself, not the others. To do this the bus prevents any other memory accesses (read or write) until the atomic exchange is complete, this includes other atomic exchange instructions. (in real life other memory accesses would be allowed as long as they did not access the address in the exchange).

## Spinlocks

Spinlocks are a type of lock where the waiting thread 'spins' until the lock is acquired. This means looping over a memory read until the lock is held.

![[Pasted image 20261214195609.png]]

In essence, this thread will try to do an atomic exchange with the lock (swap the lock with 1 indicating it is in use), this swaps the old lock value in r1 (either a zero or one) with the register `r[0]`, if the lock was free then `r[0]` holds a zero and we branch to `held`, otherwise we keep looping. The issue with this is that the exchange instruction is expensive and slows us down so we would like to minimize its use for efficiency.

![[Pasted image 20261214200105.png]]

With the alternative implementation we loop using normal reads, then only attempt an exchange once the lock is free. But of course because of race conditions even if the lock is free our exchange could lose to another thread and we would need to begin looping again.

Generally spinlocks are necessary and they are not absurdly inefficient as long as the spinning thread does not need to wait forever, but they do waste CPU cycles like PIO polling.

## Blocking Locks

![[Pasted image 20261214200427.png]]

With blocking locks we can essentially put our inefficient and wasteful threads in time out until their locks are freed. This way we do not need to repeatedly check if the lock is free. Namely, if a thread attempts to acquire a held lock, it will be blocked and sent to a special queue: **the waiting queue for that specific lock**. Then, whenever the thread holding that lock dies, it will release the lock and unblock the the first thread in the waiting queue adding it to the ready queue. 

We can also apply this logic to events and not just locks. That is, we can put waiting threads into a waiting queue for a specific event (blocking them), then using the event signal to unblock those threads and move them to the ready queue.

![[Pasted image 20261214201005.png]]

Spinlocks are more efficient than blocking locks when the lock is uncontested and there are not many threads that want it, as threads will not have to wait for as long. But if the lock is sought after then we should implement a blocking lock which will be far less wasteful.

But **to implement a blocking lock we need to use spinlocks!** Namely, the blocking lock has shared data that is considered a critical section, so to prevent race conditions on this lock (ie threads seeing the blocking lock is free and attempting to claim it, or threads trying to add themselves to the waiting queue for the lock) we need to use a spinlock for these actions.

## Mutexes and Condition Variables

![[Pasted image 20261214201730.png]]

A **mutex** is a blocking lock that guarantees mutual exclusion. It has a lock and unlock operation.

A mutex on its own is not enough though, because it only prevents concurrent access, it does nothing however if the data is not available. For example, a thread could finally acquire the mutex but be disappointing as the data it was waiting for is not there yet, causing the thread to sleep with the mutex, preventing other threads from acquiring it.

This is where condition variables come in, as they allow threads to synchronize with each other. For example, it allows one thread waiting for an event to be notified by another thread that triggers that event etc. It does with its operations: wait, signal, and broadcast. That is, it can block a thread until another thread signals, unblock a thread waiting, or unblock all threads currently waiting.

Condition variables are associated to a mutex and can hold it, performing a lock and unlock depending on the thread that called it.

![[Pasted image 20261214202822.png]]

![[Pasted image 20261214203722.png]]

Condition variables are used by threads as follows:

1. The thread acquires the mutex
2. The event its waiting for has not happened yet, or its 'condition' is false
3. It calls `wait(uthread_cond_t)` on a condition variable and goes into that condition variable's queue
4. The mutex is released
5. Another thread calls `signal(uthread_cond_t)` which releases the thread from the condition variable's queue
6. The released thread waits to reacquire the mutex if it needs to
7. Once it reacquires the mutex the `wait` procedure returns

We can have many different conditions variables to handle specific events.

![[Pasted image 20261214203743.png]]

When we call signal on a condition variable it releases one thread from its waiting queue, but the released thread still needs to wait until the mutex is explicitly released to acquire it. For this reason another thread could potentially acquire it before that released thread, so the released thread has to re-check its wait condition in case something has changed. 

![[Pasted image 20261214204136.png]]

![[Pasted image 20261214204252.png]]

## Video Playback Example

![[Pasted image 20261214204451.png]]

![[Pasted image 20261214204502.png]]

![[Pasted image 20261214204526.png]]

In this example, the mutex is the buffer holding the frames. When the producer thread runs it locks the buffer so the consumer cannot change its data (remove frames), then while the buffer is less than the max size, the producer adds a frame at the current position, increasing the current position modulo its max size, then increases the size of the buffer. Once the buffer length is greater than or equal to the max size it stops its main loop, then calls wait on the `need_frames` condition variable, putting the producer thread into the waiting queue for that condition variable and freeing the mutex.

The consumer thread takes frames out of the buffer and sends them to the video driver, while it does this it also locks the buffer (mutex) so it cannot be changed, then while the buffer has frames it iterates over the buffer sending frames to the video driver. Once the buffer is at or below half its max size, the consumer signals the `need_frames` condition variable to wake up the producer thread, then unlocks the buffer mutex. 

![[Pasted image 20261214205639.png]]

![[Pasted image 20261214205848.png]]

![[Pasted image 20261214210413.png]]

In the `uthread_cond_wait` code, when a thread calls it, the mutex is unlocked for other threads, then the calling thread is blocked (added to the waiting queue), that call to `uthread_block()` only returns after the blocked thread is woken up by some signalling code, so at that point the `uthread_cond_wait` code locks the mutex for the waiting thread. If we did not use unlock and lock in our wait code we would never be able to signal the consumer, firstly because unlocking is what allows the producer to run, secondly because the locking is what allows the consumer to continue where it left off safely without concurrent data access.

![[Pasted image 20261214212009.png]]

CX works if and only if there is a single CX thread, because it uses `if` instead of `while`. The `while` thread checks its condition again after it is signaled, but the `if` thread checks only once and then continues immediately after it is signaled. This is problematic if we have multiple CX threads running, as one could set the flag to zero before another CX returns from wait.

![[Pasted image 20261214212944.png]]

![[Pasted image 20261214213030.png]]

![[Pasted image 20261214213119.png]]

![[Pasted image 20261214213202.png]]

![[Pasted image 20261214213211.png]]

![[Pasted image 20261214213312.png]]

## Disk Reads

