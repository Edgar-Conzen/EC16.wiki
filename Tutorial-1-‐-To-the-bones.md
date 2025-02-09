If you want to program a processor in assembler, it is inevitable to understand its architecture. So let's take a quick look at the bare bones of the EC16.

## Design goals for the EC16

Many of the EC16s characteristics are the result of these five design goals:

* Simple but not oversimplified architecture
* Small footprint
* Acceptable speed
* Must: 16 bit data width (Fast, native 16 bit arithmetic is crucial but also sufficient in many cases)
* Adequate: 16 bit address width (64k written in assembler is a lot)

Two additional benefits arise on their own from equally sized data- and address busses:
* Simple use of address pointers from the programmers perspective
* Straightforward CPU design

## Two Bones: the two memory spaces

In the picture below on the left you see the processor incorporating a RAM memory of 256 words by 16 bits. It's the INTMEM, an integral and invariable part of the processor. The INTMEM can be used as registers, pointers and stack. On the right you see the EXTMEM space with its 16 bit address and data bus. The EXTMEM can be populated as required with memory blocks and input-output-devices. Program code can exclusively be executed from EXTMEM. Both memory spaces are completely separate and do not overlap.

But what are the benefits of having this small piece of extra RAM? The potential of simple design, faster execution and much denser code!

![Two memory spaces](https://raw.github.com/Edgar-Conzen/EC16/main/Doc/Barebones1.jpg)

**Simple Design**

Unaware of the decades-long established concept of load–store architectures I decided to limit the addressing modes of all instructions to register-register resp. register-ACCU (yes, I like to re-invent the wheel from time to time ;-) ). All computation happens inside the EC16 between registers which reduces the complexity of the CPU logic by a lot! There are only two instructions to transfer data between the CPU and EXTMEM. As illustrated in the picture, they use the INTMEM registers as address pointers and the data is exclusively exchanged between the ACCU and the EXTMEM.

**Dense code and fast execution**

These are the second and third gain from using the 256 word INTMEM in combination with the 16 bit data width: the INTMEMs 8 bit addresses fit into the 16 bit opcodes while leaving another 8 bit for the encoding of the 50 instructions. This leads to dense code and thus fast execution since 46 instructions are 1-word only and need just one clock cycle to be fetched from memory.

## OPCODES - assembled bones

![EC16 Opcode](https://raw.github.com/Edgar-Conzen/EC16/main/Doc/Barebones2.jpg)

Let's take a look at the instruction encoding with a program snippet that consists of three MOV A INTMEM instructions. Notice that the order is Mnemonic, Destination, Source, i.e. the content of the specified INTMEM cell is copied into the ACCU (a special register, more about it later). 

```
mov a 0		; place a copy of the content of INTMEM cell 0 in the accu
mov a 2		; overwrite it with the content of INTMEM cell 2
mov a 255	; overwrite it with the content of INTMEM cell 255
```
The assembler gives the following listing
```
0x0000  0x5000          mov a 0		; place a copy of the content of INTMEM cell 0 in the accu
0x0001  0x5002          mov a 2		; overwrite it with the content of INTMEM cell 2
0x0002  0x50FF          mov a 255	; overwrite it with the content of INTMEM cell 255
```
The first row shows the EXTMEM address, the second row shows the opcode which is places at this address. Separated by a gap follows the source code for reference. 

Now for the opcodes. All three instructions are MOV A INTMEM so the upper 8 bit are 0x50--. The lower 8 bit contain the address of the INTMEM cell: 0x--00, 0x--02 and 0x--ff (255). You see that each line of code assembles into a single word that occupies only a single EXTMEM address.

## Hands on

Btw: You can try it yourself even without an ICY40 board. Just follow [these instructions](https://github.com/Edgar-Conzen/EC16/wiki/Quick-start-guide) and skip Part 1 and 5. I recommend a base folder containing the EC16ASM.py and the subfolders for each example.
```
C:\ec16_tutor
   |- ec16asm.py
   |- <dir> tutor1_1
   |        |- tutor1_1.asm
   |- <dir> tutor1_2
```
Open a CMD window, navigate to the example folder and assemble the tutor1_1.asm file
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
Invoking the assembler from within the tutor1_1 folder assures that the output files are also placed here.

   
 
