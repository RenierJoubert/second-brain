#cs #ComputerSystems #C 

# Implementing Threads

![[Pasted image 20261207222423.png]]

The problem in unit 2a with the return values was that if we wanted to do something with an asynchronous program's return value, we needed to use a "callback" function passed as a function pointer that would run inside the ISR. But this quickly creates issues when we need to do work with that data created from that callback, or if that callback function needs extra parameters.

In the code above, the function `checksumDiskData` allocated the memory for the buffer, and initializes the xsum value, then when it calls disk read, the disk read function then calls `uthread_self()` to store a pointer to the current thread in the `PendingRead` struct's `waitingThread` field, then it calls the async read function, passing the thread unblock function with it and then fuiblocking the current thread so `checksumDiskData` does not continue execution.

Finally, when the read finishes and interrupts the CPU, the ISR is run, which in turn calls the passed function (the thread unblock function) on the thread saved in `PendingRead`, which in this case will execute the rest of the `checksumDiskData` function after the disk read call. 

![[Pasted image 20261207230634.png]]

![[Pasted image 20261207230642.png]]

Basically, to implement a thread system we first need to keep the thread's state somewhere. If a thread is currently running, then we can keep its state in registers / the stack. If a thread is stopped we can store its state in its **Thread Control Block** (TCB) and on the stack.

We can have a TCB for each thread that will store the following:
1. Thread status (nascent, runnable, running, blocked, or dead)
2. The thread's stack pointer
3. Scheduling parameters

We then need to have two types of queues, one for threads we want to run, and one for threads that cannot run yet.

The ready queue will store all of the TCBs for all nascent and runnable threads, and the blocked queue(s) (because we might want multiple to be able to block threads for different reasons) will store the TCBs for all blocked threads.

![[Pasted image 20261119123844.png]]

## Yielding

![[Pasted image 20261207231436.png]]

In the example code above we run `assert(to_thread)` in our yield function to ensure that we have a thread to switch to. 
## Switching

![[Pasted image 20261207231655.png]]

So to implement a switch function, we need to first save all of $T_{a}$'s registers to the stack, then save the (current) stack pointer to $T_{a}$'s TCB. Afterwards, we set the stack pointer to the stack pointer saved in $T_{b}$'s TCB and restore the registers from the stack because we are now in the stack for $T_{b}$.

![[Pasted image 20261207232221.png]]

Recall that `volatile` just means that that data is variable to change, also note that we can write explicit assembly in our C code since C compiles to assembly!

![[Pasted image 20261207232434.png]]

We do not need to worry about saving the PC counter in this case because the PC is just stored in a register which is saved to the stack anyway.

![[Pasted image 20261207232606.png]]

When we call yield, the callee prologue of yield (before switch) saves the return address of the *from* thread to the `from` stack. Yield then calls **switch** which moves the stack pointer to the *to* thread's stack. The callee epilogue of yield then retrieves the return address to the `to` thread from the `to` thread's stack

## Scheduling

![[Pasted image 20261207233010.png]]

Whenever we have more threads than processors, we need to schedule them in some way. This involves a thread scheduling policy which is just a set of rules for what threads should be running. This policy should consider many things, some of which include:

- Are some threads more important than others?
- Should some threads be able to run for longer than others?
- Should all threads be guaranteed to make progress? How do we judeg this?
- Should one thread be able to stop another thread from running?

![[Pasted image 20261207233702.png]]

In a **Priority Round-Robin** we use a priority queue for the threads.

![[Pasted image 20261207233750.png]]

In priority based pre-emption we allow more important threads to yield current running threads if it is of higher priority.

In quantum-based pre-emption we assign each thread a set amount of runtime, and when the runtime is over the thread is pre-empted.

![[Pasted image 20261207234007.png]]

The problem with assigning a set runtime to each is thread however is that the scheduler cant run at the same time as the application thread, so how can it keep an eye on it if the thread is greedy? Also it is inefficient for the running thread to be repeatedly checking its available running time. 

To fix this we can use interrupts. This involves an I/O controller for a clock that interrupts our processor periodically. When interrupted the processor runs the ISR which calls the handler and compares the running time of the current thread to its allocated time (its quantum), pre-empting if the time has expired. 

![[Pasted image 20261207234923.png]]

In summary, threads give a piece of code the illusion of having a CPU all to itself. This is done by storing the thread's registers and PC on its stack, and then keeping its stack pointer in its TCB. This allows threads to stop, wait, and eventually resume, while allowing the CPU to do other work in the meantime. 
## Starting Synchronization
> Concurrent access of shared data is usually bad, how do we prevent this in unpredictable situations?

![[Pasted image 20261119132216.png]]

