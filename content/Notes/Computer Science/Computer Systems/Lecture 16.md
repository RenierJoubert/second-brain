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