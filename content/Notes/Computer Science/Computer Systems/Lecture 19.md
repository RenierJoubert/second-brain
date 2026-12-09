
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

