#cs #ComputerSystems #C


## Unit 1a: Numbers and Memory

> [!question]- Know the number of bits in a byte and the number of bytes in a short, int, and long
> A byte is 8 bits. `short` is 2 bytes, `int` is 4, and `long` is 8 in Java.
>
> For the 1-byte type, C uses `char` and Java uses `byte`. The slides use `long long` as C's 8-byte type, since the size of `long` in C depends on the machine.

> [!question]- Determine whether an address is aligned to a given size
> An address is aligned to size *n* if it is divisible by *n*. The last hexit is enough to check:
> - **2:** it is even
> - **4:** it is 0, 4, 8 or c
> - **8:** it is 0 or 8
>
> `0x2014` is aligned for an `int` but not for a `long`.

> [!question]- Translate between integers and values stored in memory for both big- and little-endian machines
> Big-endian puts the **most** significant byte at the lowest address. Little-endian puts the **least** significant byte there. For the `int` `0x12345678` at `0x1000`:
>
> | Address | `0x1000` | `0x1001` | `0x1002` | `0x1003` |
> |---|---|---|---|---|
> | Big | 12 | 34 | 56 | 78 |
> | Little | 78 | 56 | 34 | 12 |
>
> Whole bytes change places, never the two hexits inside a byte. SM213 is big-endian.

> [!question]- Evaluate and write Java expressions using bitwise operators (`&`, `|`, `<<`, `>>`, and `>>>`)
> - `&` keeps only the bits that are 1 in the mask: `x & 0xff` is the low byte.
> - `|` turns bits on: `x | 0x1` sets the lowest bit.
> - `x << n` multiplies by 2ⁿ.
> - `x >> n` shifts right and copies the sign bit in, so it divides by 2ⁿ, rounding down.
> - `x >>> n` shifts right and fills with zeros (Java only).
>
> To pull out byte 1 of `x`: `(x >> 8) & 0xff`.

> [!question]- Determine when sign extension is unwanted and eliminate it in Java using bit masking
> Java's `byte` is signed, so widening it to an `int` copies the sign bit. The byte `0x80` becomes `0xffffff80`, not `0x00000080`.
>
> That's unwanted when the byte is just raw bits or an unsigned value, such as when building an `int` out of 4 bytes. Mask it to clear the copied bits: `b & 0xff`.

> [!question]- Evaluate and write C/Java expressions that include type casting
> - **To a smaller type:** keep only the low-order bytes. `(char) 0x1234` is `0x34`.
> - **To a bigger type:** sign-extend if the *source* type is signed, zero-extend if it's unsigned.
> - **Pointer casts:** the address stays the same. Only the number of bytes read, and how they're interpreted, changes.

> [!question]- Translate integer values by hand (no calculator) between binary and hexadecimal, add/subtract hexadecimal numbers and convert small numbers between binary and decimal
> One hexit is exactly 4 bits, so convert 4 bits at a time from the right: `1010 1101` is `0xad`.
>
> Hex addition carries at 16, and a borrow is worth 16: `0x1110 - 0x10d4 = 0x3c`. For decimal, add up the powers: `0x3c` is 3×16 + 12 = 60.

## Unit 1b: Scalars, Arrays, and Structs

> [!question]- List the basic components of a simple computer and describe their function
> - **Memory** stores instructions and data as bytes, each with its own address.
> - **CPU** reads instructions from memory and carries them out. It contains:
> 	- **registers:** a few small, very fast storage slots (SM213 has 8, each 32 bits)
> 	- **ALU:** does the arithmetic and logic
> 	- **PC:** holds the address of the next instruction

> [!question]- Describe the exchange of data between registers and memory
> A **load** copies memory into a register and a **store** copies a register into memory.
>
> ```
> ld (r1), r0     # r0 = value at the address in r1
> st r0, (r1)     # value at the address in r1 = r0
> ```
>
> Memory is slow (about 100 cycles), so values are loaded once, worked on in registers, then stored.

> [!question]- Identify and describe the basic components of a machine instruction
> An **opcode** says what to do, and the **operands** say what to do it to: register numbers, an offset, or a constant.
>
> `ld $0x1000, r1` is `01ff00001000`: opcode 0, register 1, an unused byte, then the 4-byte constant. SM213 instructions are 2 or 6 bytes long.

> [!question]- Outline the steps a RISC machine performs to do arithmetic on numbers stored in memory
> Arithmetic only works on registers, so load, compute, then store. For `c = a + b`:
>
> ```
> ld $a, r0
> ld (r0), r0     # r0 = a
> ld $b, r1
> ld (r1), r1     # r1 = b
> add r0, r1      # r1 = a + b
> ld $c, r2
> st r1, (r2)     # c = r1
> ```

> [!question]- Outline the steps a simple CPU performs when it processes an instruction
> 1. **Fetch:** read the instruction at the PC, work out its size, split it into its parts, and move the PC past it (+2 or +6).
> 2. **Execute:** do what the opcode says, updating registers, memory or the PC.
>
> Then repeat.

> [!question]- Translate between array-element offsets and indices
> offset = index × element size, and address = base + offset.
>
> For `int a[10]` at `0x2000`, `a[3]` is at `0x2000` + 3×4 = `0x200c`. Going back, offset 12 is index 12 / 4 = 3.

> [!question]- Distinguish static and dynamic computation for access to global scalars and arrays in C
> **Static** means the compiler knows it. **Dynamic** means it's only known when the program runs.
> - **Static:** the address of a global, the base of `int b[10]`, the element size, the address of `b[3]`
> - **Dynamic:** the values stored in variables, so also the address of `b[i]`
>
> For `int *b`, the address of `b` itself is static, but the array it points to is dynamic. That costs one extra load.

> [!question]- Translate between C and assembly language for access to global scalars and arrays
> Get the address with `ld $name`, then load or store through it. For `x = b[i]`, with `i` already in `r1`:
>
> ```
> ld $b, r0
> ld (r0), r0         # only if b is an int *, not int b[10]
> ld (r0, r1, 4), r2  # r2 = b[i]
> ld $x, r0
> st r2, (r0)
> ```

> [!question]- Translate between C and assembly for code that performs simple arithmetic
> `add r0, r1` means `r1 = r1 + r0`: the result goes in the **second** register.
>
> There's no subtract, so negate with `not` then `inc`, and add. For `r2 = r0 - r1`:
>
> ```
> mov r1, r2
> not r2
> inc r2          # r2 = -r1
> add r0, r2
> ```
>
> Multiply by a power of 2 with `shl`: `shl $2, r0` is ×4.

> [!question]- Explain the difference between arrays in C and Java
> In Java, an array variable is always a reference to an array on the heap, which knows its length and checks every index.
>
> In C, the variable can be the array itself (`int b[10]`) or a pointer to one (`int *b`). C doesn't store the length or check bounds, and it allows pointer arithmetic: `b[i]` is the same as `*(b + i)`.

> [!question]- Read and write C code that includes structs
> A struct is a group of variables stored together. Use `.` on a struct and `->` on a pointer to one.
>
> ```c
> struct S { int i; int j; };
> struct S s;
> struct S *p = malloc(sizeof(struct S));
> s.i = 1;
> p->j = s.i;     // same as (*p).j
> ```
>
> Each member is aligned to its own size, and the struct's size is a multiple of its largest alignment.

> [!question]- Compare Java classes/objects with C structs
> A C struct is like a Java class with only public fields and no methods.
>
> Java objects live on the heap and are always used through references. A C struct can be a global, a local, part of another struct, or created with `malloc`. Assigning one struct to another copies every field, while assigning Java objects copies only the reference.

> [!question]- Explain the difference between static and non-static variables in Java
> A `static` variable belongs to the class, so there's one copy, and it can be used without an object.
>
> A non-static (instance) variable belongs to an object, so each object has its own copy, and you need a reference to reach it.

> [!question]- Explain the usage of ISAs’ base-plus-offset and indexed addressing modes
> - **Base-plus-offset**, `ld 8(r1), r0`: the address is `r1 + 8`. Use it when the offset is static, as with struct members and stack variables.
> - **Indexed**, `ld (r1, r2, 4), r0`: the address is `r1 + r2 × 4`. Use it when the index is dynamic, as in `b[i]`.
>
> The machine code stores the offset divided by 4, so `ld 8(r1), r0` is `1210`.

> [!question]- Distinguish static and dynamic computation for access to members of a static struct variable in C
> For a global `struct S s`, the address of `s` and the offset of `j` are both static, so the address of `s.j` is too. Only its value is dynamic. Reading it takes 1 memory read:
>
> ```
> ld $s, r0
> ld 4(r0), r1    # r1 = s.j
> ```

> [!question]- Distinguish static and dynamic computation for access to members of a non-static struct variable in C
> For a global `struct S *p`, the address of `p` and the offset of `j` are static. The address **stored in** `p` is dynamic, so it has to be loaded first. Reading `p->j` takes 2 memory reads:
>
> ```
> ld $p, r0
> ld (r0), r0     # r0 = p
> ld 4(r0), r1    # r1 = p->j
> ```

> [!question]- Read and write assembly code that uses base-plus-offset instructions
> Put the struct's address in a register, then use each member's byte offset. For `p->j = p->i`:
>
> ```
> ld $p, r0
> ld (r0), r0     # r0 = p
> ld (r0), r1     # r1 = p->i
> st r1, 4(r0)    # p->j = r1
> ```
>
> For a struct inside a struct, just add the offsets. Following a pointer member takes another `ld`.

## Unit 1c: Dynamic Allocation

> [!question]- Compare Java dynamic allocation and the C’s explicit-delete approach by identifying relative strengths and weaknesses
> - **Java (garbage collection):** you never free anything, so there are no dangling pointers and almost no leaks, even with reference cycles. The cost is the extra work of tracking and collecting objects.
> - **C (`free`):** cheap, immediate and under your control, but nothing checks you. Freeing too early gives a dangling pointer, and forgetting to free gives a leak.

> [!question]- Identify and correct dangling pointer and memory leak bugs in C caused by improper use of `free()`
> - **Dangling pointer:** points to memory that has already been freed (or to a local of a procedure that has returned). Fix it by freeing only after the last use, and never returning the address of a local.
> - **Memory leak:** allocated memory that nothing points to any more. Fix it by freeing before the last pointer is lost or overwritten.
>
> Every `malloc` needs exactly one `free`.

> [!question]- Write C code that uses techniques that avoid dynamic allocation as a way to minimize memory-allocation bugs
> If a procedure's result only needs to last as long as its caller, let the **caller** own it as a local variable and pass its address. Then there's nothing to free.
>
> ```c
> void receive(struct MBuf *m) { m->x = 1; }
>
> void foo() {
>   struct MBuf m;    // instead of malloc in receive
>   receive(&m);
> }
> ```

> [!question]- Write C code that uses reference counting as a way to minimize memory-allocation bugs
> Each object counts the references to it, and you never call `free` directly.
> - `rc_malloc` starts the count at 1.
> - `rc_keep_ref` adds 1. Call it when you **store** a pointer somewhere that outlasts the call.
> - `rc_free_ref` subtracts 1 when you're done with a pointer. At 0 the object is freed.
>
> Just using a parameter needs no change. If you return a reference, the caller must `rc_free_ref` it later. When replacing a stored pointer, keep the new one and free the old one.

> [!question]- Explain why Java code does not have dangling reference errors but can still have memory leak issues
> **No dangling references:** the garbage collector only frees objects that can't be reached, so a reference you hold always points to a live object.
>
> **Still leaks:** an object you no longer need isn't freed while something still refers to it, such as an old entry left in a list or map.

## Unit 1d: Static Control Flow

> [!question]- Explain the role of the program counter register for normal execution and for branch and jump instructions
> The PC holds the address of the **next** instruction. Fetching an instruction moves it forward by 2 or 6 bytes, so code normally runs in order.
>
> A branch or jump replaces the PC with the target address. A conditional branch does this only if its condition is true.

> [!question]- Compare the relative benefits of pc-relative and absolute addressing
> - **PC-relative** (`br`, `beq`, `bgt`): stores the distance to the target, so it fits in 2 bytes and still works if the code is moved. It only reaches about 250 bytes either way, which is enough for loops and ifs.
> - **Absolute** (`j`): stores the full address, so it can go anywhere but takes 6 bytes.
>
> pp = (target − address of the next instruction) / 2. A `bgt r0` at `0x10` going to `0x20` is (`0x20` − `0x12`) / 2 = 7, so `a007`.

> [!question]- Explain why conditional branch instructions are necessary
> Without them, a program would run the same sequence of instructions every time. Loops that run `n` times and `if` statements need the next instruction to depend on a value that's only known at run time.
>
> SM213 has two: `beq` (register = 0) and `bgt` (register > 0).

> [!question]- Translate a for loop that executes a static number of times into an equivalent, unrolled loop that contains no branch instructions
> Write the body out once per iteration, with the index filled in:
>
> ```c
> for (i = 0; i < 3; i++) s += a[i];
>
> s += a[0];      // unrolled
> s += a[1];
> s += a[2];
> ```
>
> This only works if the number of iterations is known at compile time.

> [!question]- Translate a for loop into equivalent C code that uses only if-then and goto statements for control flow
> Test the **opposite** of the condition at the top to leave the loop, and jump back at the bottom:
>
> ```c
>       i = 0;
> loop: if (i >= n) goto end;
>       s += a[i];
>       i++;
>       goto loop;
> end:  ;
> ```

> [!question]- Translate C code containing for loops into SM213 assembly language
> Branches only compare with 0, so subtract first. For `for (i = 0; i < 10; i++) s += a[i];` with `a` in `r1` and `s` in `r2`:
>
> ```
>       ld $0, r0           # i = 0
>       ld $-10, r4
> loop: mov r0, r5
>       add r4, r5          # r5 = i - 10
>       beq r5, end         # stop when i == 10
>       ld (r1, r0, 4), r3
>       add r3, r2          # s += a[i]
>       inc r0              # i++
>       br loop
> end:
> ```
>
> Keep `i` and `s` in registers during the loop and store them afterwards.

> [!question]- Identify for loops in SM213 assembly language and describe their semantics by writing an equivalent C for loop
> A branch **backward** means a loop. Then find:
> - **init:** what's set just before the loop label
> - **condition:** the test that jumps out (the C condition is its opposite)
> - **step:** the change just before the branch back
>
> Comment each line, name the registers after variables, then write the `for`.

> [!question]- Translate an if-then-else statement into equivalent C code that uses only if-then and goto statements for flow control
> Jump to the "then" part if the condition is true, and otherwise fall into the "else" part. The else part has to jump over the then part:
>
> ```c
>         if (a > b) goto then;
>         max = b;          // else
>         goto end_if;
> then:   max = a;
> end_if: ;
> ```

> [!question]- Translate C code containing if-then-else statements into SM213 assembly language
> Turn the condition into a comparison with 0: `a > b` becomes `a - b > 0`. With `a` in `r0` and `b` in `r1`:
>
> ```
>         mov r1, r2
>         not r2
>         inc r2
>         add r0, r2      # r2 = a - b
>         bgt r2, then
>         mov r1, r3      # else: max = b
>         br end_if
> then:   mov r0, r3      # then: max = a
> end_if:
> ```

> [!question]- Identify if-then-else statements in SM213 assembly language and describe their semantics by writing an equivalent C if-then-else statement
> Look for a conditional branch **forward** over a block that ends in `br`. The block it skips is one case and the block it jumps to is the other, and both meet at the same label.
>
> If the skipped block doesn't end in `br`, it's a plain `if` with no `else`. Check what the branch tests, since the block right after it runs when the test is **false**.

## Unit 1e: Procedures and the Stack

> [!question]- Explain why a procedure’s return address is a dynamic value
> A procedure can be called from many places, and it has to return to whichever call ran it this time. The compiler can't know that, so the caller saves the address in `r6` just before the call.

> [!question]- Translate the control-flow portion of a C static procedure call into SM213 assembly
> ```
> gpc $6, r6      # r6 = address of the instruction after j
> j bar
> ```
>
> The target is static, so `j` can name it. It's `$6` because `j bar` is 6 bytes long.

> [!question]- Translate the control-flow portion of a C return statement into SM213 assembly
> Put the return value in `r0`, then jump to the address in `r6`:
>
> ```
> j (r6)
> ```
>
> If `r6` was saved on the stack, load it back first.

> [!question]- Identify procedure calls and returns in SM213 assembly language and describe their semantics by writing equivalent C procedure call and return statements
> - `gpc $6, r6` then `j foo` is a call: `foo(...)`.
> - `j (r6)` is a `return`, and the value is whatever is in `r0`.
> - Values stored to newly allocated stack space just before the `gpc` are the arguments, with the first at `0(r5)`.
> - If `r0` is used right after the call, that's the return value being used.

> [!question]- Explain when local variables are allocated and freed
> They're allocated when the procedure starts and freed when it returns. Every call gets its own copy, which is what makes recursion work.
>
> So a pointer to a local is dangling once the procedure returns, and a new local starts with whatever was left in that memory.

> [!question]- Distinguish a procedure’s return address from its return value
> - **Return address:** *where* to continue after the procedure ends. It's the address of an instruction, kept in `r6`.
> - **Return value:** the *result* handed back to the caller, kept in `r0`.

> [!question]- Describe why activation frames are allocated on the stack and not on the heap
> Procedures finish in the reverse of the order they started, which is exactly how a stack works. Allocating or freeing a frame is then just subtracting from or adding to `r5`.
>
> The heap would need a `malloc` and `free` for every call, which is slower, for flexibility that frames don't need.

> [!question]- Explain how to use the stack pointer to access local variables and arguments
> `r5` holds the address of the current frame, like a pointer to a struct. Each local and argument is at a fixed offset from it, so `ld 4(r5), r0` reads the variable at offset 4.
>
> `r5` moves when you allocate space for a call's arguments, so until you free them, every offset is bigger by that amount.

> [!question]- Given an arbitrary C procedure, describe the format of its stack activation frame
> From the top of the stack (lowest address) down:
> 1. local variables, in order
> 2. return address, **only if** it calls another procedure
> 3. arguments, in order
>
> For `void foo(int a0, int a1)` with locals `i0` and `i1` that calls `bar()`:
>
> | Offset from `r5` | 0 | 4 | 8 | 12 | 16 |
> |---|---|---|---|---|---|
> | Holds | `i0` | `i1` | return address | `a0` | `a1` |
>
> Real compilers may also save other registers here, but 213 doesn't.

> [!question]- Explain the role of each of the caller and callee prologues and epilogues
> 1. **Caller prologue** (before the call): allocate space for the arguments and store them.
> 2. **Callee prologue** (start of the procedure): allocate space for locals and the return address, and save `r6` if needed.
> 3. **Callee epilogue** (end of the procedure): load `r6` back if it was saved, free that space, then `j (r6)`.
> 4. **Caller epilogue** (after the call): free the arguments.

> [!question]- Explain the tradeoffs involved in deciding whether to pass arguments on the stack or in registers
> - **Registers** are faster, with no memory accesses, but there are only a few. Their values also have to be saved if the procedure calls another one.
> - **The stack** handles any number of arguments and keeps them safe across nested calls, but every argument costs a store and a load.
>
> 213 passes arguments on the stack.

> [!question]- Describe necessary conditions for not saving the return address on the stack and the benefit of not doing so
> You can skip it when the procedure **doesn't call any other procedure**, because then nothing overwrites `r6`.
>
> That saves a store, a load and 4 bytes of stack.

> [!question]- Write assembly for procedure arguments passed on the stack or in registers, with and without a return value
> For `s = sum(1, 2);` with arguments on the stack:
>
> ```
> deca r5
> deca r5
> ld $1, r0
> st r0, (r5)     # first argument
> ld $2, r0
> st r0, 4(r5)    # second argument
> gpc $6, r6
> j sum
> inca r5
> inca r5         # free the arguments
> ld $s, r1
> st r0, (r1)     # s = return value
> ```
>
> In registers, the prologue is just `ld $1, r0` and `ld $2, r1`, and there's nothing to free. With no return value, ignore `r0`.

> [!question]- Write assembly code for a procedure with and without local variables, with arguments passed on the stack or in registers, with and without a return value
> For `int sum(int a, int b) { int t = a + b; return t; }` with arguments on the stack:
>
> ```
> sum: deca r5        # allocate t
>      ld 4(r5), r0   # a
>      ld 8(r5), r1   # b
>      add r1, r0
>      st r0, (r5)    # t = a + b
>      inca r5        # free t
>      j (r6)         # returns r0
> ```
>
> - **No locals:** skip the `deca` and `inca`, so `a` is at `0(r5)`.
> - **Calls something:** allocate 4 more bytes and save `r6` right after the locals (at `4(r5)` here). Every argument offset goes up by 4.
> - **No return value:** nothing needs to go in `r0`.

> [!question]- Write assembly code to access a local scalar, local “static” array, local “dynamic” array, local “static” struct, and local “dynamic” struct
> "Static" means the array or struct itself is in the frame. "Dynamic" means the frame holds only a pointer, so load that first. With `i` in `r1`:
>
> | Local | Offset | Read into `r0` |
> |---|---|---|
> | `int x` | 0 | `ld (r5), r0` |
> | `int a[3]`, `a[i]` | 4 | `ld $4, r0`, `add r5, r0`, `ld (r0, r1, 4), r0` |
> | `int *p`, `p[i]` | 16 | `ld 16(r5), r0`, `ld (r0, r1, 4), r0` |
> | `struct S s`, `s.j` | 20 | `ld 24(r5), r0` |
> | `struct S *q`, `q->j` | 28 | `ld 28(r5), r0`, `ld 4(r0), r0` |

> [!question]- Describe how a buffer-overflow, stack-smash attack occurs
> 1. A procedure copies input into a local array without checking its length.
> 2. Input that's too long keeps writing past the array, toward higher addresses, and overwrites the saved return address.
> 3. The attacker picks that value so it points to machine code they included in the input.
> 4. When the procedure returns, it jumps into the attacker's code.
>
> Repeating the address many times and starting the code with `nop`s means the guess doesn't have to be exact. The real fix is checking the length. Non-executable stacks, stack canaries and random addresses also help.

## Unit 1f: Dynamic Control Flow

> [!question]- Write C programs that use function pointers
> A function pointer stores the address of a function, so you can pass behaviour as an argument.
>
> ```c
> int add(int a, int b) { return a + b; }
>
> int apply(int (*f)(int, int), int x, int y) {
>   return f(x, y);
> }
>
> apply(add, 1, 2);   // 3
> ```
>
> The brackets in `(*f)` matter: `int *f(int, int)` declares a function that returns an `int *`.

> [!question]- Explain how Java implements polymorphism
> Every object has a pointer to its **class object**, which holds a **jump table** of that class's method addresses. Calling `a.ping()` follows the pointer, reads `ping`'s entry and jumps there.
>
> So the object's **actual** type decides which version runs, not the variable's declared type. A subclass's table starts with the same methods in the same order, with overridden ones replaced and new ones added at the end.

> [!question]- Identify memory references on static method and instance method calls in Java
> - **Static method:** the address is known at compile time, so it's a direct jump with **0** memory reads to find the code.
> - **Instance method:** with the object's address in a register, it takes **2** reads: the object's class pointer, then the method's address from the jump table.
>
> Loading the object reference itself from the stack or a global is one more read.

> [!question]- Convert Java instance-method call into equivalent C code that uses function pointers
> `a.pong()` in Java becomes `a->class->pong(a)` in C. The object is passed explicitly, as `this`.
>
> ```c
> struct A_class {
>   void (*ping)(void *);
>   void (*pong)(void *);
> };
> struct A {
>   struct A_class *class;
>   // instance variables
> };
> ```

> [!question]- Convert C programs that use function pointers into assembly code
> Use an indirect jump. It's 2 bytes long, so it's `gpc $2` instead of `$6`.
>
> | Where the function's address is | Jump |
> |---|---|
> | In a register | `j (r1)` |
> | In memory, at a struct member or fixed offset | `j *4(r1)` |
> | In memory, in an array | `j *(r1, r2, 4)` |
>
> For `a->class->pong(a)`, with `a` in `r0` and the argument already on the stack:
>
> ```
> ld (r0), r1     # r1 = a->class
> gpc $2, r6
> j *4(r1)        # pong is at offset 4
> ```

> [!failure]- Explain why switch statements in C (and Java until version 1.7) restrict case labels to cardinal types (i.e, things that map to natural numbers) (not examinable)
> The value is used as an index into a jump table, and an index has to be an integer. A string or a `double` can't be one.

> [!failure]- Convert C switch statement into equivalent C statement using gotos and an array of label pointers (not examinable)
> Make an array of label addresses, check the value is in range, then jump to the entry for it:
>
> ```c
> static void *table[] = { &&L0, &&L1, &&L2 };
> if (x < 0 || x > 2) goto dflt;
> goto *table[x];
> ```
>
> `&&L0` is the address of label `L0`. It's a gcc extension.

> [!failure]- Convert C switch statement into equivalent assembly language that uses a jump table (not examinable)
> Subtract the lowest case value so the table starts at index 0. Branch to the default if the result is below 0 or past the last entry. Then, with the table's address in `r1` and the index in `r0`:
>
> ```
> j *(r1, r0, 4)
> ```
>
> The table is a list of `.long` label addresses. `break` becomes a `br` to the end.

> [!failure]- Determine whether a given switch statement would be better implemented using if statements or a jump table and explain the tradeoffs involved (not examinable)
> - **Jump table:** takes the same time for any case, so it's better with many cases close together. It needs an entry for every value in the range, even unused ones.
> - **`if` statements:** better with only a few cases, or with values that are spread far apart.

## Unit 2a: I/O Devices

> [!question]- Explain what PIO is, why it exists, what processor originates it, and how it is used
> **Programmed I/O:** the **CPU** reads or writes a device's controller using ordinary loads and stores to special addresses (I/O-mapped memory), one word at a time.
>
> It exists so the CPU can talk to controllers. It's used for small messages, such as telling the disk which block to read or asking if a device is ready.

> [!question]- Explain what DMA is, why it exists, what it does, and what processor originates it
> **Direct memory access:** the **I/O controller** moves data straight to or from main memory, without the CPU's help.
>
> It exists because copying a lot of data one word at a time with PIO would waste the CPU's time. The CPU first uses PIO to tell the controller which address and how many bytes.

> [!question]- Explain what an interrupt is, why it exists, what it does, and what processor originates it
> A signal from an **I/O controller** that makes the CPU stop what it's doing and run that device's interrupt service routine (ISR).
>
> It exists because controllers can't start PIO, so they need a way to get the CPU's attention. It transfers **control**, not data.

> [!question]- Compare PIO and DMA by identifying when each can be used and when each should be used
> - **PIO** is started by the CPU. Use it for small things, like commands and status checks.
> - **DMA** is started by the controller, after the CPU sets it up. Use it for large transfers, like disk blocks and network packets.
>
> A disk read uses both: a PIO request, a DMA transfer, then an interrupt to say it's done.

> [!question]- Compare PIO and interrupts by identify when each can be used and when each should be used
> - **PIO:** for when the CPU has something to say, or wants an answer that's ready now, like the time from a clock.
> - **Interrupts:** for when the device has something to say at an unpredictable time, like a key press or a finished disk read.

> [!question]- Explain the relationship between polling, PIO and interrupts
> **Polling** is using PIO over and over to ask a device if it's ready. An interrupt reverses this: the device tells the CPU, which can do other work until then.
>
> The CPU still checks for interrupts on every cycle, but that's just reading a register, so it's very fast. A PIO read is slow.

> [!question]- Explain the conditions that make polling acceptable or not
> Polling is fine if checking is cheap **and** the answer is probably ready.
>
> It's bad when the wait is long or unpredictable, as with a disk or keyboard, because the CPU wastes its time asking.

> [!question]- Explain what happens when an interrupt occurs at the hardware level
> 1. The controller sets `isDeviceInterrupting`, and puts its ID in `interruptControllerID`.
> 2. The CPU checks for this before fetching each instruction.
> 3. It saves the PC and registers on the stack.
> 4. It jumps to the ISR: `PC = interruptVectorBase[interruptControllerID]`.
> 5. The ISR ends with `rti`, which restores the saved state and clears `isDeviceInterrupting`, and the program carries on.

> [!question]- Explain what it means for an operation such as a disk read to be asynchronous and give examples of code that works when an operation is synchronous but does not work with it is asynchronous
> Asynchronous means the call only **starts** the operation and returns right away. The result arrives later.
>
> ```c
> diskRead(buf, blockNum, numBytes);
> for (int i = 0; i < numBytes; i++)
>   xsum ^= buf[i];       // buf may not be filled yet
> ```
>
> This works if `diskRead` waits for the data, but not if it's asynchronous. The loop has to run after the read completes, so it belongs in the completion handler.

> [!question]- Write event-driven programs in C using function pointers
> Pass the function that should run when the event happens. Everything that needs the result goes in that function, or is called by it.
>
> ```c
> void onRead(char *buf, int blockNum, int numBytes) {
>   // use the data here
>   free(buf);
> }
>
> char *buf = malloc(numBytes);
> diskRead(buf, blockNum, numBytes, onRead);  // returns right away
> ```
>
> `buf` is on the heap because a local array could be gone before the handler runs.

> [!question]- Describe why event-driven programs may be harder to write, read, and debug
> - The code doesn't run in the order it's written.
> - The ISR calls the handler, so the handler can't return a value to the code that made the request.
> - A sequence of steps turns into callbacks inside callbacks ("callback hell").
> - Timing changes from run to run, so bugs are hard to reproduce.

## Unit 2b: Virtual Processors

> [!question]- Write C programs using threads
> ```c
> void *work(void *arg) {
>   return arg;                 // the thread ends here
> }
>
> uthread_init(1);              // number of processors
> uthread_t t = uthread_create(work, arg);
> void *result;
> uthread_join(t, &result);     // wait for t to finish
> ```
>
> `uthread_create` takes a function and its one argument. If no thread will join `t`, call `uthread_detach(t)` instead.

> [!question]- Explain the execution of a multi-threaded program given the interleaved output of the threads
> Each thread's own output stays in order, but output from different threads can be mixed in any way. Only two things limit this:
> - nothing in a thread runs before its `uthread_create`
> - nothing after a `uthread_join` runs until that thread has finished
>
> To check an output, see if it breaks any of these rules.

> [!question]- Convert an event-driven C program into procedure-driven using threads
> Put the request and the code that uses the result back in one procedure, running in a thread. After the request, the thread blocks, and the completion ISR unblocks it:
>
> ```c
> void diskRead(char *buf, int size, int blkNo) {
>   waiting = uthread_self();
>   asyncRead(buf, size, blkNo, wake);
>   uthread_block();
> }
> void wake() { uthread_unblock(waiting); }   // run by the ISR
> ```
>
> The code reads top to bottom again and can return values, while other threads use the CPU during the wait.

> [!question]- Identify the state of a thread
> A thread's state is its **registers** (including the PC and stack pointer) and its **stack**.
> - **Running:** the registers are in the CPU.
> - **Stopped:** the registers are saved on the thread's own stack, and its **thread control block (TCB)** holds the saved stack pointer.
>
> The TCB also holds its status, and scheduling details like its priority.

> [!question]- Explain what happens when a thread is stopped and started, to the thread and on the CPU
> - **Stopped:** its registers are saved on its stack, its stack pointer is saved in its TCB, and the TCB goes in the ready queue or a blocked queue. The CPU switches to another thread.
> - **Started:** its stack pointer and registers are put back in the CPU, and it continues where it left off.
>
> The thread itself can't tell that it was paused.

> [!question]- Describe the process of switching from one thread to another at the instruction level
> To switch from thread A to thread B:
> 1. Push all of A's registers onto A's stack.
> 2. Save the stack pointer in A's TCB.
> 3. Load the stack pointer from B's TCB.
> 4. Pop B's registers from B's stack.
>
> A calls `switch`, but it **returns in B**. The PC needs no special step, because each thread's return address is already on its own stack.

> [!question]- Explain the values for thread status and how threads transition from one status to another
> - **Nascent:** created but hasn't run yet
> - **Runnable:** in the ready queue, waiting for a CPU
> - **Running:** on a CPU now
> - **Blocked:** waiting for something, so it can't be scheduled
> - **Dead:** finished, and kept until it's joined or detached
>
> | Change | Cause |
> |---|---|
> | nascent or runnable → running | scheduled |
> | running → runnable | yields or is pre-empted |
> | running → blocked | blocks, or joins an unfinished thread |
> | blocked → runnable | is unblocked |
> | running → dead | its procedure returns |

> [!question]- Identify the execution order of a set of threads of different priority using priority-based, round-robin scheduling
> Always run the highest-priority runnable thread. Among equal priorities, run the one that has waited longest, and a thread that yields goes to the back of its group.
>
> If A and B have priority 2, C has priority 1, and each yields once before finishing, the order is **A B A B C C**. C only runs when A and B can't.

> [!question]- List the benefits and drawbacks of priority-based round-robin scheduling without preemption
> - **Benefits:** it's simple, important threads go first, and equal threads take turns.
> - **Drawbacks:** a thread that never yields or blocks keeps the CPU forever, even if a more important thread becomes runnable. Low-priority threads may never run (starvation).

> [!question]- Explain what preemption is, how it is incorporated into round-robin scheduling, and how it is implemented
> Pre-emption is forcing the running thread to yield. It becomes runnable, not blocked.
> - **Priority-based:** happens when a higher-priority thread becomes runnable.
> - **Quantum-based:** happens when a thread uses up its time slice (its quantum, often about 100 ms). This is what makes round-robin fair.
>
> It's implemented with a **timer interrupt**: the handler regularly compares the thread's running time with its quantum, and switches threads if it has run out.

> [!question]- Compare real-time scheduling to round-robin scheduling to identify cases where each is useful
> - **Round-robin** shares the CPU fairly. It suits general-purpose computers, where no single thread has to finish by an exact time.
> - **Real-time** makes sure work is done by its **deadline**, even if that's unfair to other threads. It suits things like video playback or a car's brakes.
>
> *The slides list this goal but never cover it, so this is general background.*

## Unit 2c: Synchronization

> [!question]- Explain the relationship between concurrency, shared data, critical sections and mutual exclusion
> Concurrent threads can touch the same **shared data**. The code that does so is a **critical section**. If two threads are in it at once, their steps can mix and corrupt the data.
>
> **Mutual exclusion** prevents that by letting only one thread in at a time.

> [!question]- Use locks to guarantee mutual exclusion in C programs
> Lock before the critical section, and unlock after it on every path:
>
> ```c
> uthread_mutex_lock(mx);
> count++;
> uthread_mutex_unlock(mx);
> ```
>
> All code that uses the same data must use the **same** lock. If a thread forgets to unlock, the others wait forever.

> [!question]- Identify race conditions in code
> Look for shared data that two threads use at the same time, where at least one **writes** and they don't hold the same lock.
>
> `n++` is really read, add, write. If two threads both read 5, both write 6 and one increment is lost. Checking a value and then acting on it, like `if (n > 0) n--;`, has the same problem.

> [!question]- Explain how to implement a correct and efficient spinlock
> **Correct:** reading the lock and setting it must be one atomic step, or two threads could both see it free. `xchg` swaps a register with memory atomically.
>
> **Efficient:** `xchg` is slow, so spin with a normal read, and only try `xchg` once the lock looks free.
>
> ```
>       ld $lock, r1
> loop: ld (r1), r0
>       beq r0, try     # looks free
>       br loop
> try:  ld $1, r0
>       xchg (r1), r0   # take it, get the old value
>       beq r0, held    # it was 0, so it's ours
>       br loop
> held:
> ```

> [!question]- Describe the difference between spinlocks (busy waiting) and blocking locks (blocking waiting) and identify conditions where each is favoured over the other
> - **Spinlock:** keeps checking in a loop, which uses the CPU the whole time. Best when the wait is short and few threads want the lock.
> - **Blocking lock:** the waiting thread sleeps and lets others run. Best when the lock is held for a long time or many threads want it, since blocking and switching has a fixed cost.

> [!question]- Describe how blocking locks are implemented and how they use spinlocks
> A blocking lock has a "held" flag and a queue of waiting threads. Those are shared data too, so a **spinlock** protects them.
> - **lock:** take the spinlock. If the lock is held, join the queue, release the spinlock and block, then check again after waking. Otherwise mark it held and release the spinlock.
> - **unlock:** take the spinlock, mark the lock free, unblock the first waiting thread, and release the spinlock.
>
> The spinlock is only held for a few instructions, so spinning is cheap.

> [!question]- Explain the difference between condition variables and monitors
> - **Monitor (mutex):** gives mutual exclusion, so one thread at a time. You wait for the *lock* to be free.
> - **Condition variable:** lets a thread that's inside the monitor wait for something to *happen*. `wait` gives up the mutex and sleeps until another thread calls `signal` (wakes one) or `broadcast` (wakes all).

> [!question]- Describe why condition variables are useful by giving an example of a situation where one would be used
> Say a consumer takes items from a buffer that's currently empty. Holding the mutex while waiting means the producer can never add anything. Unlocking and checking again in a loop wastes the CPU.
>
> With a condition variable, the consumer sleeps without holding the mutex, and the producer signals when there's an item.

> [!question]- Use monitors and condition variables for synchronization in C programs
> ```c
> uthread_mutex_t mx = uthread_mutex_create();
> uthread_cond_t  cv = uthread_cond_create(mx);
>
> // waiting thread
> uthread_mutex_lock(mx);
> while (!ready)
>   uthread_cond_wait(cv);
> uthread_mutex_unlock(mx);
>
> // signalling thread
> uthread_mutex_lock(mx);
> ready = 1;
> uthread_cond_signal(cv);
> uthread_mutex_unlock(mx);
> ```
>
> Use `while`, not `if`: another thread can get the mutex first and change things before the woken thread runs.

> [!question]- Explain why it is necessary to associate a condition variable with a specific monitor
> The condition being checked is shared data, so the mutex protects it. `wait` has to release **that** mutex so another thread can change the condition, and take it back before returning.
>
> Holding the mutex from the check until the wait also stops a signal from arriving in between. A missed signal is lost, and the thread could sleep forever.

> [!question]- Explain how condition variables are implemented
> A condition variable is a pointer to its mutex and a queue of waiting threads.
> - **wait:** join the queue, unlock the mutex, block, then lock the mutex again after waking.
> - **signal:** unblock the first thread in the queue. If the queue is empty, nothing happens.
> - **broadcast:** unblock every thread in the queue.

> [!question]- Describe why reader-writer monitors are useful and explain the constraints involved in their use
> Threads that only read can't hurt each other, so letting them in together allows more to run at once.
>
> The rule is **many readers or one writer**, never both. A thread holding the lock for reading must not write.
>
> There's also a choice about fairness: if new readers can enter while a writer waits, the writer might wait forever. If they can't, fewer threads run at once.

> [!question]- Explain the difference between semaphores and monitors/condition variables
> A semaphore is a counter that never goes below 0: `wait` subtracts 1 (blocking if it's 0) and `signal` adds 1.
> - **It remembers signals.** A signal with nobody waiting still raises the count. With a condition variable, it's lost.
> - **It needs no mutex or `while` loop** of its own, because checking and subtracting is one atomic step.
> - **It has no owner**, so any thread can signal it.

> [!question]- Use semaphores for synchronization in C programs
> Choose the starting value based on what you're counting:
> - **1:** a mutex. `wait` to lock, `signal` to unlock.
> - **N:** N available resources, like free slots in a buffer.
> - **0:** an event that hasn't happened yet. For A before B, A signals when it's done and B waits first.
>
> For two threads to wait for each other, use two semaphores starting at 0. Each thread must **signal its own first, then wait** on the other's. If both wait first, it's a deadlock.

> [!question]- Explain how semaphores are implemented
> A semaphore is a count and a queue of waiting threads, protected by a spinlock.
> - **wait:** take the spinlock. If the count is 0, join the queue, release the spinlock and block. Otherwise subtract 1 and release it.
> - **signal:** take the spinlock. Unblock the first waiting thread if there is one, or else add 1. Then release it.
>
> The course's code subtracts first, so its stored value can go negative. Then it shows how many threads are waiting.

> [!question]- Describe what a deadlock is, how it can be caused, why it is bad, and how it can be avoided
> **What:** threads wait for each other in a circle, so none can continue. In a waiter graph (lock → thread if held, thread → lock if waiting), it's a cycle.
>
> **Cause:** one thread locks `a` then `b`, while another locks `b` then `a`. A thread locking a mutex it already holds also deadlocks, unless the mutex is re-entrant.
>
> **Why it's bad:** those threads never continue, and neither does anything waiting for them.
>
> **Avoid it:** always take locks in the same order, hold only one at a time if you can, and keep critical sections small.

> [!failure]- Give an example of the use of lock-free synchronization for updating a concurrent data structure and explain the benefit of this approach compared to using locks (not in 213)
> To push onto a shared linked-list stack, set `e->next = top`. Then use an atomic instruction that changes `top` to `e` **only if** `top` hasn't changed, and try again if it has.
>
> With no lock, no thread can block another, so there's no deadlock, and it's fast when few threads compete.
