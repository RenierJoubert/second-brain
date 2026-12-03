#cs #ComputerSystems #C

## Void pointers
> Void pointers do not have a type, this means they cannot be de-referenced. So if we want to *use* a void pointer we need to cast it to a different pointer type. But generally, in C we use it to just represent a pointer to anything.

To use a void pointer we need to cast it to another pointer type, and there is no type checking on this cast. We can often do an implicit cast instead of explicitly.

## Type Def

We can type:
``` C
typedef struct thisIsALongAndPointlessStructName * foo_t;
```

This helps with readability by creating a new type name for a type expression. The convention is to end type names with `_t`.

![[Pasted image 20261105123957.png]]

For example now we are working with an array of elements. 

## Implementing Generics in C
> Ie. the generic map function from racket!

![[Pasted image 20261114232105.png]]

![[Pasted image 20261114232128.png]]

## Using Function Pointers to Fix Ref Count

![[Pasted image 20261105125010.png]]

This is annoying, we only need to ref count the element.

![[Pasted image 20261105125038.png]]

![[Pasted image 20261114232520.png]]

We use the finalizer function to free the memory pointed to by parts of the struct before we free the struct. Namely, we call it right before the struct element is about to be freed.

# Starting Unit 2

## The Big Picture

In unit 2 we will begin writing code that works the way we think it will work, even when the operations going on (there are many) are unpredictable.

Specifically, in 2a we begin by discarding our two central assumptions:

1. There is only the CPU and memory
2. There is only one thing happening at a time

This asynchronicity is necessary for some tasks, although it does make writing and debugging harder. 

## CPU and Memory in Unit 2

![[Pasted image 20261105131617.png]]

![[Pasted image 20261202171040.png]]

## I/O Mapped Memory
Each I/O controller is allocated a unique range of memory addresses that are after the main memory addresses used, so there can be no overlap. Moreover, these are not actual memory addresses and they do not actually involve memory. Instead, they point to the unique controller registers that can be used in the same way as memory, and these registers share the same address space as the main memory of the computer so we can work with them using the same instructions. In the example, we load one of these controller addresses into a cpu register, which in turn allows us to st and ld data into the controller address. 
## Programmed I/O
PIO is a method of moving data between the CPU and I/O controllers wherein the CPU controls the transfer of data. In PIO the CPU moves 1 word of data at a time to and from the controller. It works with I/O mapped memory to do this. 

A word is the amount of data a given CPU handles at once. It is the size of one register which in SM213 is 4 bytes.
## PIO Limitations

![[Pasted image 20261202173125.png]]

The limitations of PIO stem from discrepancies between the I/O controllers and the CPU. The CPU is much much faster compared to the controllers, so a lot the CPU's resources will be spent waiting for the controller device to complete its share of the work. This is exacerbated by the fact that the CPU controls the communication flow, and must first request data for it to be received. This means the CPU uses polling to repeatedly check for when the controller has finished its work, which is inefficient. 

![[Pasted image 20261202173613.png]]

![[Pasted image 20261202173651.png]]

Reading/writing I/O memory is so slow because of three main reasons:

1. I/O controllers cannot access the cache
2. The I/O bus is slow and the data has more hops
3. Controllers run much slower than the CPU

Because of these reasons, polling is generally not efficient if the poll has high overhead and is computationally expensive, and or if the probability the data is available on each poll is low. 

If we allow these two processors to work in tandem we can be much more efficient. We can do this by allowing both to communicate with each other, and allow them to work in parallel. 

## Autonomous Controller Operation
In autonomous controller operation we allow the controllers to work alongside the CPU. There are different ways this can be done. 

## Direct Memory Access
In DMA, we allow the controllers to access any main memory address, but the CPU is not involved in it. Namely, where in memory the controller will read/write and how much data it reads/writes are all specified by the CPU using PIO, but the CPU does not know how far along this process is or when it will be completed. 

## CPU Interrupts
CPU Interrupts can be used by the controllers to signal the CPU when needed, and the CPU checks for these on every cycle (this is done very quickly). If the CPU is interrupted, it immediately jumps to the given controllers **Interrupt Service Routine**.





