#cs #ComputerSystems #C 

# PIO, DMA, Interrupts Continued

![[Pasted image 20261202175602.png]]

For a high level overview, PIO is far stricter than DMA as it greatly limits I/O controller's ability to communicate and do work without permission by the CPU. In DMA the controllers can freely work with the computers main memory, but the CPU has little to no awareness of this. And interrupts can be used to transfer control from the I/O controllers to the CPU when work is done / something has gone wrong. 

## Interrupt Implementation

![[Pasted image 20261202175901.png]]

To implement interrupts, we use 3 new unique and special CPU registers. These allows us to check if we are being interrupted, what controller is interrupting us, and what to do about it. 

## Interruption Control Flow

![[Pasted image 20261202180223.png]]

In this example, the CPU is running some program and then an interruption occurs, the CPU first detects this, then uses the interruptControllerID register to find the corresponding **Interrupt Service Routine** for that controller by doing base + offset with the **interruptVectorBase register** (the base of the jump table). The CPU then jumps to that corresponding ISR and returns with the `rti` instruction when done (where the program was originally interrupted).

![[Pasted image 20261202180737.png]]


![[Pasted image 20261202180747.png]]

![[Pasted image 20261202180756.png]]

![[Pasted image 20261207005119.png]]

A hard disk is an I/O device, so when we need to read/write to it, we use PIO to notify the I/O controller, in which the CPU will send the operation, the block number (where we are doing our operation on disk), and the memory address (where we are doing our operation). For example, if we were reading then we would be reading the data at the provided block and writing it into the memory address. This is done through DMA and the I/O controller is responsible for it. When the I/O controller is done it interrupts the CPU to let the CPU know.

![[Pasted image 20261207005534.png]]

![[Pasted image 20261207005550.png]]

![[Pasted image 20261207005624.png]]

![[Pasted image 20261207005827.png]]

The CPU is not going to sit and wait around for the I/O controller to read the requested data and write it to the buffer, so it sends the PIO request `requestDiskRead` and returns right away. This means XZY is probably most likely. 

To make this code actually asynchronous so this is not a problem, we can do the following:

![[Pasted image 20261207010415.png]]

![[Pasted image 20261207010430.png]]

So we use **events** to set off our **event handlers**. Where each handler is *registered* to a specific event.

![[Pasted image 20261207010620.png]]

![[Pasted image 20261207010814.png]]

So for a disk read, the CPU sends a PIO message to the I/O controller for the disk, it does this by writing to the device memory (Special controller registers). This PIO message is a struct and each field of the struct is stored in device memory.

Essentially, in each disk read call, we declare a pointer to the device memory for the disk. This pointer is the type of our struct (so it takes the format of the PIO message), then in the function call we can update the fields of the struct with the parameters passed into the function.

Also see that the disk read function registers the event handler using enqueue_handler so it is in place when the event (the interrupt) occurs.

Now, to incorporate interrupts:

![[Pasted image 20261207011651.png]]

This slide takes place after the CPU is interrupted, when the CPU is interrupted it jumps to the ISR for the controller interrupting it. The ISR then dequeues the handler (the previous disk read function created the handler struct and enqueued it with all the relevant data), after the handler is dequeued the ISR calls the handler function in the handler with all the data.

![[Pasted image 20261207013502.png]]

In this example, the handler function called after the read is done is `computeChecksum()` and this is done by the ISR. When `computeChecksum()` returns with its value in `r0` the ISR does not do anything with it, so it is just lost. 

![[Pasted image 20261207013850.png]]

Because the ISR loses our data, if we want to do something with it we need to do that in the handler function.

![[Pasted image 20261207014010.png]]

But this is an issue because we might want to do many many things with this data before we lost it, and it would be quite suboptimal to fit all of that work into the same handler. 

![[Pasted image 20261207014132.png]]

![[Pasted image 20261207014203.png]]

So, to do work with our data, we need to pass a function pointer as a parameter for the handler, that way the handler can call that function with our data. 

But to do that we also need to pass that function pointer as a parameter into the original function call so we can register it (enqueue it like we would with the handler).

But if that function that is doing our desired work (the callback function) needs extra parameters, those parameters need to also be registered. 

![[Pasted image 20261207014710.png]]

![[Pasted image 20261207014750.png]]

In unit 2b we will use a new abstraction to cast a guise of synchrony over our programs...