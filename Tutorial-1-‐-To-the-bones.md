# Bare Bones and Bare Metal Programming

[Bare metal programming](https://www.designnews.com/embedded-systems/is-bare-metal-programming-dead-) is not dead, as this article points out. It generally means writing programs without the foundation of a (Real Time) Operating System and even without a Hardware Abstraction Layer. You must understand the systems topology and learn how to correctly set the registers of each peripheral that you want to use. Programming in assembler instead of C or C++ is a similar challenge: you have to know the processor architecture and each instruction, its bare bones so to speak. 

But don't worry, even in comparison to todays usual 50 cent microcontroller, the EC16 and its EC16-on-ICY40 implementation are a breeze. 

So let's take a look at the bones of the EC16. 

## Design goals

One side note in advance. The EC16s architecture is mainly the result of these five design goals:

* Simple but not oversimplified architecture
* Small logic footprint
* Acceptable speed
* Must: 16 bit data width (Fast, native 16 bit arithmetic is crucial but also sufficient in many cases)
* Adequate: 16 bit address width (64k written in assembler is a lot)

Two additional benefits arise on their own from choosing equally sized data- and address busses:

* Simple use of address pointers from the programmers perspective
* Straightforward CPU design

## The full picture

The following picture for the impatient reader shows the main components and the data flow inside the EC16 CPU. 

The components in blue are those you interact with when you write assembler programs and you will get to know them one by one in the following text. All grey components are transparent to the user. The trapezoids are multiplexers that have multiple inputs on the left side, a single output on the right and a little stub on top or bottom that controls, which of the inputs is connected to the output. The block OPCC keeps a copy of the opcode which is necessary for two-word instructions. 

All control inputs of all components are driven by the so called microcode sequencer. 

<img title="" src="file:///C:/GoogleDrive/EC16_SOC/_Doc/EC16_Wiki/Pics/EC16_Data_flow_schematic2.jpg" alt="Data flow model" data-align="inline">

# Two Bones: the two memory spaces

The picture below shows a complete microprocessor system. On the left you see an even more condensed depiction of the EC16, on the right you see the EXTMEM space with its 16 bit address and data bus. The EC16 incorporates a RAM memory of 256 words by 16 bits. It's the INTMEM, an integral and invariable part of the processor. The INTMEM can be used as registers, pointers and stack.  The EXTMEM can be populated as required with memory blocks and input-output-devices. Program code can exclusively be executed from EXTMEM. Both memory spaces are completely separate and do not overlap.  

<img title="" src="https://raw.github.com/Edgar-Conzen/EC16/main/Doc/Barebones1.jpg" alt="Two memory spaces" data-align="center">

But what are the benefits of having such a small piece of extra RAM? The potential of simple design, faster execution and much denser code!

**Simple Design**

Unaware of the decades-long established concept of load–store architectures, I pondered a lot and finally decided to limit the addressing modes of almost all instructions to register-register. (Yes, I like to re-invent the wheel from time to time ;-) ). All computations happen inside the EC16 between registers which reduces the complexity of the CPU logic by a lot!

There are only two instructions to move data between the CPU and EXTMEM. As illustrated in the picture, they use the INTMEM registers as address pointers and the data is exclusively exchanged between the ACCU and the EXTMEM. 

Well to be honest there are four instructions, but it's a bit complicated so let's talk about it later.

**Dense code and fast execution**

There are two further benefits from using the 256 word INTMEM in combination with the 16 bit data width: the INTMEMs 8 bit addresses fit into the 16 bit opcodes while leaving another 8 bit for the encoding of the 50 instructions. This leads to dense code and thus fast execution since 46 instructions are 1-word only and need just one clock cycle to be fetched from memory.

# OPCODES - assembled bones

<img title="" src="file:///C:/GoogleDrive/EC16_SOC/_Doc/EC16_Wiki/Pics/Barebones2.jpg" alt="EC16 Opcode" data-align="center">

Let's take a look at the instruction encoding with a program snippet that consists of three MOV A INTMEM instructions. Notice that the order is Command, Destination, Source, i.e. the content of the specified INTMEM cell is copied into the ACCU (a special register we will talk about soon). 

Program tutor1_1.asm

```
mov a 0        ; place a copy of the content of INTMEM cell 0 in the accu
mov a 2        ; overwrite it with the content of INTMEM cell 2
mov a 255      ; overwrite it with the content of INTMEM cell 255
```

The assembler gives the following listing tutor1_1.lst

```
0x0000  0x5000          mov a 0        ; place a copy of the content of INTMEM cell 0 in the accu
0x0001  0x5002          mov a 2        ; overwrite it with the content of INTMEM cell 2
0x0002  0x50FF          mov a 255      ; overwrite it with the content of INTMEM cell 255
```

The first row shows the EXTMEM address, the second row shows the opcode which is placed at this address. After a gap follows the source code for reference. 

Now for the opcodes. All three instructions are MOV A INTMEM so the upper 8 bit are 0x50--. The lower 8 bit contain the respective address of the INTMEM cell: 0x--00, 0x--02 and 0x--ff (255). You see that each line of code assembles into a single word that occupies only a single EXTMEM address.

### Hands on

Btw: You can experiment yourself even without an ICY40 board. Just follow [these instructions](https://github.com/Edgar-Conzen/EC16/wiki/Quick-start-guide) and skip Part 1 and 5. 

I recommend a base folder containing the EC16ASM.py and several subfolders, one for each example. Invoking the assembler from within the tutorx_y folder assures that the output files are also placed here.

```
C:\ec16_tutor
   |- ec16asm.py
   |- <dir> tutor1_1
   |        |- tutor1_1.asm
   |- <dir> tutor1_2
   |        |- tutor1_2.asm
   |- <dir> tutor2_1
```

Create the tutor1_1.asm file and save it. Open a CMD window, navigate to the example folder and assemble the file

```
C:\Users\User>cd c:\ec16_tutor\tutor1_1

c:\ec16_tutor\tutor1_1>python ..\ec16asm.py tutor1_1.asm

EC16ASM  V1.0.1 08-Feb-2025 -  Assembler for the EC16 microprocessor


 S U C C E S S

Assembly complete without errors
Generated the following files :
 -   tutor1_1.lst   (full listing)
 -   tutor1_1.bin   (bin data for FPGA memory)
 -   tutor1_1.ecm   (hex data for upload with ECMON via terminal)
```

Voila.

### EQU - A remedy for confusion

Hand on heart, you were a bit confused when you saw this code, right?

```
mov a 0        ; place a copy of the content of INTMEM cell 0 in the accu
```

If it wasn't for the detailed comment you would rather assume that the **value 0** was going into the ACCU instead of the **value contained in INTMEM 0**. The EC16 doesn't assume. It gets the opcode 0x5000 and knows exactly what the low byte means. But you ought not to write your program as a bunch of hexadecimal numbers like people had to do in the pioneering days. 

While understanding the buildup of opcodes is expedient, assembler is the lowest-level programming language suitable for human use. But don't worry about the few ambiguities. They are unavoidable and tackled differently by each assembler dialect. For example by varying the mnemonic or by putting hashes before immediate constants. The EC16 indeed uses a different mnemonic for loading immediate constants into registers (load, as you might guess).  But how can we further clarify to the reader that the number in `mov a 0` is an INTMEM address and not an immediate constant? By the use of labels!

Program tutor1_2.asm

```
reg0 equ 0   ; for clarity define a label 'reg0' and equate it to 0

mov a reg0   ; place a copy of the content of INTMEM cell 0 in the accu
```

This looks pretty clear imho. The label reg0 implies that we use a register, not a constant. 

Labels are pairs of strings and constant values in the range from 0..65535. The EC16ASM builds a list of the labels and replaces the strings with their corresponding value in the last phase of the assembly.

You can choose any label name you like except for reserved words (mnemonics like 'mov' and directives like 'equ'). The important thing is that it reflects the function (like being a register, start of a buffer or some other special function).

# The ALU and the ACCU

## The ALU

Moving data around is not the only job of a microprocessor.  It also can process the data, which means performing arithmetic and logic operations. CPUs have a special circuit for this, the Arithmetic Logic Unit or **ALU** for short.  

EC16s ALU can perform 16 different computations on a single or a pair of operands.

* add and subtract ACCU and INTMEM, with or without carry

* compare ACCU to INTMEM

* increment and decrement INTMEM

* AND, OR, XOR ACCU with INTMEM, NOT ACCU

* shift ACCU left and right, rotate ACCU left and right through CARRY

* swap upper and lower byte of ACCU  

The operation is selected via a 4 bit value at input **Fn** (**F**unctio**n**). This value BTW is encoded in bit 11..8 of the opcode.

The other input and outputs of the ALU are discussed below.

<img title="" src="file:///C:/GoogleDrive/EC16_SOC/_Doc/EC16_Wiki/Pics/ALU1.jpg" alt="ALU" data-align="center">

Now imagine you want to add two values, one being in INTMEM 0, the other in INTMEM 1. 

## The ACCU

Input B of the ALU is permanently connected to the output of INTMEM. But what about the other operand? How do we apply it to input A simultaneously? INTMEM can hold only one value at a time at its output, not two in parallel, so we obviously need some sort of buffer register. Well here it is, the next bone we heard so much about: the ACCUmulator or **ACCU** for short, a simple 16 bit register whose output is permanently connected to the ALUs input A.

As our hardware is complete now, let's take a look at the three instructions we need to complete our addition example.

Program tutor1_3.asm

```
reg0 equ 0
reg1 equ 1

mov a reg0
add a reg1
mov reg0 a
```

**Step 1:** Move the first operand from INTMEM 0 into the ACCU  (`mov a reg0`)

<img title="" src="file:///C:/GoogleDrive/EC16_SOC/_Doc/EC16_Wiki/Pics/MOV_A_INTMEM.jpg" alt="MOV_A_INTMEM" data-align="center">

 **Step 2:**  Add the second operand INTMEM 1  (`add a reg1`) 

<img title="" src="file:///C:/GoogleDrive/EC16_SOC/_Doc/EC16_Wiki/Pics/ALU2.jpg" alt="ALU2" data-align="center">

As you can see in the picture above, the ACCU does not only provide one of the operands but also serves as the temporary destination of the result. Temporary since the ACCU is used in many other operations and cannot serve as a permanent storage. To free it up, you must move its content somewhere else, e.g. with

**Step 3:**  Save the result  `mov reg0 a`

<img title="" src="file:///C:/GoogleDrive/EC16_SOC/_Doc/EC16_Wiki/Pics/MOV_INTMEM_A.jpg" alt="MOV_INTMEM_A" data-align="center">

One important point: since subtraction is not commutative, the ALU calculates A-B thus ACCU <= ACCU - INTMEM.

# Flags

Let's take a closer look at the remaining input and outputs of the ALU. 

<img title="" src="file:///C:/GoogleDrive/EC16_SOC/_Doc/EC16_Wiki/Pics/Flags.jpg" alt="Flags1.jpg" data-align="center">

Each ALU operation does not only produce a result that is stored back into the ACCU, but also additional status information that is stored in the lower four bits of the so called flag register, or Flags for short.

- `I (IE)`    The highest bit, the Interrupt Enable Flag, is <u>not</u> involved in ALU operations. More on this later.

- `Z (ZERO)`    Zero flag. Set whenever the result is zero, otherwise cleared

- `N (NEG)`    Negative flag. Set whenever Bit 15 of the result is '1', otherwise cleared

- `O (OVER)`    Overflow flag. Only in add(c) and sub(b), set if there is an overflow, otherwise cleared. More on this later.

- `C (CARRY)`    Carry flag. Set when a carry/borrow happens in additions/subtractions. Also used as 17th Bit in shift /rotate

CARRY is also fed back to the Ci-Input of the ALU. It is used in rotate operations and in ADDC and SUBB operations for arithmetic with more than 16 Bit.

### ... for bigger numbers

Program tutor1_4.asm

```
; 32 bit addition

addend_1_lo    equ 0    ; INTMEM 0 holds the lower 16 bit of the first 32 bit operand
addend_1_hi    equ 1    ; INTMEM 1 holds the higher 16 bit of the first 32 bit operand...
addend_2_lo    equ 2
addend_2_hi    equ 3
sum_lo         equ 4
sum_hi         equ 5


mov a addend_1_lo
add a addend_2_lo     ; the lower 16 bit are added, ignoring the state of Ci
mov sum_lo a          ; store the result. If it is greater than 16 bit, CARRY is now set  

mov a addend_1_hi
addc a addend_2_hi    ; the higher 16 bit are added together with CARRY from the previous addition
mov sum_hi a          ; sum_hi/sum_lo contains the 32 bit result
```

### ... for jumping around conditionally

Each of the four flag bits can be used to determine the flow of your program. There are 8 instructions, checking for 0 or 1

- brcc - branch if CARRY clear (branch to given address if CARRY=0, else continue with next instruction)

- brcs - branch if CARRY set

- broc - branch if OVER clear

- bros - branch if OVER set

- brnc - branch if NEG clear

- brns - branch if NEG set

- brzc - branch if ZERO clear (result not 0)

- brzs - branch if ZERO set (result is 0)

To demonstrate the use of branch instructions we write a countdown program. Although this program is tiny, it contains a lot of new topics. Lets examine them one by one.

Program tutor1_5.asm

```
; let's count down

counter  equ 0
startval equ 10

       load counter startval

loop   dec counter
       brzc loop

stay   jmpd stay
```

 First we define two labels

```
counter  equ 0
startval equ 10
```

**Friendly reminder**: labels are just strings representing a 16 bit constant value. They have no hidden, magic functionality. You can choose an arbitrary name or you can do without them entirely. They just serve to make your code more comprehensible.

As in the next, new instruction:

```
load counter startval
```

The load instruction is defined in the EC16 manual as LOAD INTMEM U16. So *counter* specifies INTMEM cell 0 while *startval* is the value that is loaded into. You could as well write `load 0 10` but using labels is much more telling.

Two remarks: 

- The first argument must be 0..255 (range of INTMEM addresses), the second 0..65535

- To load a value into ACCU use the separate instruction LOAD A U16

The next two lines are the major part of the program and they contain a new feature besides two new instructions. 

```
loop   dec counter
       brzc loop
```

As you might have guessed the new instructions are *dec* (decrement, DEC INTMEM) and *brzc* (branch on Zero clear). But what about the term *loop* which occurs twice? 

Well, it's just another label, a 16 bit constant, but it is defined in a different way. Not explicitly by using the *equ* directive but implicitly by simply stating it as the first element in a line of code. Its value is not assigned 'by hand' but automatically by the assembler and it is the EXTMEM address of the subsequent instruction `dec counter`. 

We will elaborate this feature and the implications in greater detail but for now just acknowledge that *loop* is the address where *brzc* will branch to as long as `dec counter` results in a non-zero value.

When *counter* finally reaches zero, the branch to *loop* is omitted and the program continues with the next instruction...

```
stay   jmpd stay
```

... which is a sibling of the branch instructions. However, jumps in contrast to branches are <u>un</u>conditional and are thus always taken. They can also reach the full 16 bit address space in contrast to the branches that reach only +/-127 addresses. 

In the special case of `label jmpd label` and (possibly) `label brxx label` the processor gets trapped in an infinite loop.

Btw: the *D* in JMPD U16 stands for *direct*, meaning that the argument *(stay)* is interpreted as a 16 bit EXTMEM address. There is a second sibling, which is not included in this example program: JMPI INTMEM. The *I* stands for *indirect* which means that the argument points to an INTMEM cell that contains the target EXTMEM address. 

The benefit of indirect addressing may not be obvious at first sight but it will soon.

### ... for manipulating data on bit level

The Carry flag does not only signal the status of the last ALU operation like NEG, ZERO and OVER do. It is also fed back into the ALU to be used in different kinds of operations, extended arithmetic with more than 16 bit being one of them. 

The other operations are ROL A, ROR A, SHL A and SHR A.

<img title="" src="file:///C:/GoogleDrive/EC16_SOC/_Doc/EC16_Wiki/Pics/Rotate_and_Shift.jpg" alt="Rotate_and_Shift" data-align="center">

There are many use cases for these instructions like multiply by 2 (SHL A), divide by 2 (SHR A), testing bits by shifting them into the CARRY and then branching accordingly. With the help of two additional instructions, SET C and CLR C, you can do serial to parallel conversion etc.

### ... for enabling interrupts

Do you remember the fifth flag, named IE (interrupt enable) that is not involved in any ALU actions? It has also two dedicated instructions, SET IE and CLR IE, and it is used to control the EC16s interrupt system globally. Globally means that all interrupt sources are affected equally and simultaneously.

As soon as IE is cleared to zero, no new interrupts will be taken. Nevertheless, interrupts already in progress are handled as usual, registered interrupts stay pending and rising edges at the interrupt inputs are also registered. As soon as IE is set to 1, pending interrupts are taken according to their priority (provided their related IMASKn bit is also set).

Interrupts are handled in depth in a separate chapter but since IE is part of the flag register, it has to be dealt with here, in the description of the next two instructions: MOV FLAGS A and MOV A STATUS.

### ... and how to keep them safe

You can already guess what MOV FLAGS A does. You can load the ACCU with a value and write the lowest five bit into the flag register. But why should you do this? Firstly you could initialize the flags ZERO, OVER and NEG, that have no dedicated SET and CLR instructions, to a value of your liking  (although there is hardly a reason to do so). 

But the main use is to restore the flags when exiting an interrupt routine. Background: Interrupts can occur at any time, for example immediately before a branch instruction or in the mid of a multi-staged addition. If the interrupt routine alters the flags and does not restore them when exiting, the wrong branch is taken or the wrong sum is calculated, wrecking your program.

To save and restore the flags, the first and last instructions in your interrupt service routine should be 

```
; your interrupt service routine

; first save the current flags
mov a status
push a

; the actual ISR code

; restore the flags before returning from interrupt 
pop a
mov flags a
reti
; end of ISR
```

Again a lot of new commands. Let me explain.

```
MOV A STATUS 
```

This instruction transfers the following data mix to the ACCU

![MOV_A_STATUS](C:\GoogleDrive\EC16_SOC\_Doc\EC16_Wiki\Pics\MOV_A_STATUS.jpg)

The lower five bits contain a copy of the flags. That's what we are looking for. Additionally there are d5..d7 which are always zero and the uppermost 8 bit contain a copy of the so called stackpointer SP which is (almost) the last of the EC16s bones.

The actual value of the stackpointer is irrelevant in this context, even though we are going to use the stack right now.

```
push a
...
pop a
```

PUSH A and POP A are complimentary instructions that make use of the stack, which is physically just a part of the INTMEM.

The instructions act like MOV INTMEM A resp. MOV A INTMEM, but they have no address argument because they use the value inside stackpointer SP as address.

At reset SP is set to 0xFF. When PUSH A is executed, ACCU is copied into the INTMEM cell pointed to by SP (0xFF in this example). Then SP is automatically decremented to point to 0xFE, the next free INTMEM cell.

When POP A is executed, the SP is first incremented by one to point to the previously utilized INTMEM cell 0xFF again. Then the value is copied into the ACCU from where we can transfer it back to the flag register.

```
mov flags a
```

The flag register only receives the lowest five bits of the ACCU, while the other bits are discarded. 

Just a side note regarding the IE flag: for an interrupt to be taken, the IE flag must be set. So in contrast to the other flags it can only be 1 when entering the ISR.

PUSH and POP are not the only instructions using the stack. There are a four (five) more: CALLD U16, CALLI INTMEM, RETS, RETI and the implicit call of an interrupt service routine (which under the hood is also a CALLD). 

CALLx instructions act similar to JMPx instructions: they also change the linear program flow, but with the intention to resume it later on. Therefore they push the address of the next consecutive instruction onto the stack before jumping.  When the excursion is done, a RETx instruction is used to retrieve this address and jump back.

So CALLx and INT do an implicit push while RETx does an implicit pop of the code address.

# Program Counter

Talking about the address of the current instruction: how does the EC16 keep track of it? 

Let's have another look at the data flow schematic from above. By now you should be familiar with most of the blue boxes: ACCU, ALU, FLAGS, INTMEM and stackpointer. We even touched the INT logic. Now there is only one bone left: the program counter or PC. 

Just some clarifications of the picture: All components have their inputs on the left and the outputs on the right side. The thick lines represent 16-bit busses while the thinner lines are marked with their actual bit size. The Microcode Sequencers output is even bigger with about 31 signals controlling each of the blocks. Now take a look at the ALU for an example: its inputs are connected to the ACCU (red line) and the INTMEM (green line). Its output (dark violet) is connected back to the ACCU and to the INTMEM data input, the latter for the INC and DEC INTMEM instructions. You get the concept.

The program counter consists of a loadable 16-bit register with increment and add functionality. This register can

- be incremented by one for linear program flow

- calculate the destination address of a branch instruction

- be loaded
  
  - from EXTMEM via Din for JMPD and CALLD instructions
  - from INT logic with an interrupt vector
  - from INTMEM with a return address for RETx instructions

The PCs current value can be stored in INTMEM as return address for CALLx instructions and interrupts. And of course it drives the EC16s EXTMEM address bus to fetch the next opcode and immediate arguments. 

As you can see, the PCs output is multiplexed with INTMEMs output. This is for the indirect addressing, where INTMEM delivers the target address.

![DataFlowSchematic](C:\GoogleDrive\EC16_SOC\_Doc\EC16_Wiki\Pics\EC16_Data_flow_schematic2.jpg)

Well, this was quite a mouthful, wasn't it? But don't worry, you will get familiar with the details fast and learn programming the EC16 in assembler by doing.
