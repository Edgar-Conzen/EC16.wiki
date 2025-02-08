To really understand a processor and its specific assembly language it is inevitable to take a look at the bare bones.

# Two separate memory spaces

The EC16 has two separate memory spaces. On the left you see the processor incorporating a RAM memory of 256 words by 16 bits. It's the INTMEM, integral and invariable part of the processor. On the right you see the EXTMEM space with its 16 bit address and data bus. The EXTMEM can be populated as required with memory blocks and input-output-devices. Program code can exclusively be executed from EXTMEM.

![Two memory spaces](https://raw.github.com/Edgar-Conzen/EC16/main/Doc/Barebones1.jpg)

# Why two different memories?

My goals for the Ec16 were:
* simple architecture
* small footprint
* relative fast
* must: 16 bit data width
* sufficient: 16 bit address width

The consideration 
