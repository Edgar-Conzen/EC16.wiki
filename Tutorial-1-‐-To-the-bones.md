If you want to program a processor in assembler, it is inevitable to understand its architecture. So let's take a quick look at the bare bones of the EC16.

# Design goals for the EC16

* Simple but not oversimplified architecture
* Small footprint
* Acceptable speed
* Must: 16 bit data width. Fast, native 16 bit arithmetic is crucial but often still sufficient today
* Adequate: 16 bit address width. 64k programmed in assembler is a lot

Kindly enough two benefits arise from from matching data- and external address bus widths:
* Simple use of address pointers for the programmer
* Straightforward CPU design

# The two memory spaces

In the picture below on the left you see the processor incorporating a RAM memory of 256 words by 16 bits. It's the INTMEM, an integral and invariable part of the processor. The INTMEM can be used as registers, pointers and stack. On the right you see the EXTMEM space with its 16 bit address and data bus. The EXTMEM can be populated as required with memory blocks and input-output-devices. Program code can exclusively be executed from EXTMEM.

Both memory spaces are completely separate and do not overlap.

![Two memory spaces](https://raw.github.com/Edgar-Conzen/EC16/main/Doc/Barebones1.jpg)

Unaware of the decades-long established concept of load–store architectures I decided to limit the addressing modes of all instructions to register-register resp. register-AKKU. Even the data transfer from and to EXTMEM uses one of the INTMEM registers as address pointer and data is exchanged between the AKKU and the EXTMEM exclusively as illustrated in the picture.

# OPCODES

There is another gain from using the 256 word INTMEM in combination with the 16 bit data width: its 8 bit address fits in the opcodes while leaving another full 8 bit for the instruction encoding. This leads to dense code and fast execution speed since 46 of the 50 instructions are 1-word only.

15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
CYC1 | CYC0 | INST5 | INST4 | INST3 | INST2 | INST1 | INST0 | IA7 | IA6 | IA5 | IA4 | IA3 | IA2 | IA1 | IA0


