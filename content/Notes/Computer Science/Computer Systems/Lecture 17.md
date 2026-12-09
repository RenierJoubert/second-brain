#cs #ComputerSystems #C 

# Unit 2b
> How can we write asynchronous code so it looks synchronous?

![[Pasted image 20261207212344.png]]

![[Pasted image 20261207212355.png]]

![[Pasted image 20261207212420.png]]

![[Pasted image 20261207212615.png]]

Each of these lines is an execution stream, the first is the stream that continues after the disk read is called, the second is the stream that executes after the CPU is interrupted from the disk read and so on.

But what if we had has many CPU's as we wanted? Then we could assign a CPU to each one of these tasks. That is, one CPU could run the main program from start to finish, and poll while waiting for the disk read, the other could do the work in the meantime, and so on.

![[Pasted image 20261207214512.png]]

![[Pasted image 20261207214617.png]]

Dijstra here is talking about threads (he called a thread a process). A thread is a single stream of synchronous execution. **But**, they can be paused and resumed, that is they can be stopped when we are waiting for an event, and they can be resumed when the event fires. 

These threads can coexist with other threads, and share a single CPU. 

![[Pasted image 20261207214822.png]]

![[Pasted image 20261207214905.png]]

We will use uthread to implement threads in C.

![[Pasted image 20261207215004.png]]

So we can block a thread and send it to the block queue. The block queue itself could be comprised of multiple queues as we might want to block threads for different reasons. We can unblock a thread to put it back into the ready queue.

When a thread's execution is finished we can then join it with another thread and give that thread its return value. Or, we can just detach it if execution does not need to be continued elsewhere.

If a currently running but maybe less important thread is running, we can yield it to put it back in the ready queue, enabling more important threads to run.

## Creating Threads

![[Pasted image 20261207215518.png]]

When we create a thread it is considered runnable, but might not start right away since the CPU could be busy. To create a thread we declare a thread and call `uthread_create()`, passing it a procedure to run and parameters for that procedure.

## Blocking / Unblocking

![[Pasted image 20261207215710.png]]

To block a thread, we first save its state, pause it, and then switch to a different thread. A blocked thread cannot rejoin the ready queue until it is unblocked.
## Joining

![[Pasted image 20261207215954.png]]

When a thread completes its execution, it will probably have some data that we would like to pass onto another thread. 

To join threads, we need to first block the mother thread that will join our target thread. This is done with `uthread_join(target_thread, void** returnValuePtr)` on our current thread (mother thread). This blocks the mother thread until the target thread completes and we get its return value, at that point the mother thread resumes execution.

## Detaching

![[Pasted image 20261207220507.png]]

If a thread runs and no other threads want to join with it, then we detach the thread. That involves notifying the thread that it will not be joined. This makes it so the thread will be freed if it is dead, or it will be flagged to be freed when it completes. 

## Yielding

![[Pasted image 20261207221036.png]]

When we yield a thread we just save its state and then throw it back into the ready queue, this lets another thread in the queue get a chance at running. Then when the CPU is free later the yielded thread can be run again and have its state restored so it can continue where it left off.

![[Pasted image 20261207221402.png]]

![[Pasted image 20261207221622.png]]

![[Pasted image 20261207221633.png]]

## Threads and a Disk Read

> In our previous solution to optimize a disk read, we created a special asynchronous disk read function that takes a function pointer to some handler function that will run when the ISR is called. But can we optimize this more with threads?

![[Pasted image 20261207222017.png]]

Yes we can optimize a disk read more. We can create one thread for a disk read, and then another for whatever work we want to do while we wait. In the slide above, we call our asynchronous disk read function, passing it an interrupt handler as usual. After this block the thread and let the CPU do some other work. Then, when disk read is done, the handler function (in this case it is `unblockWaitingThread()`) unblocks the disk read thread and we continue execution there.



