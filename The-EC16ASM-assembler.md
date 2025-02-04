## Input source files

The source file management of the EC16ASM is somewhat unusual but straightforward: only one file is passed as command line parameter (e.g. myprog.asm) while all other files must be referenced via include directives. 

In a first step the EC16ASM scans all source files and combines them into a single listing file (e.g. myprog.lst). Conflicts like infinite inclusion loops or label re-definitions are prevented by dismissing the already included files.

All subsequent error messages reference the line number of this listing file. So in order to investigate an error, the listing file must be opened. However please keep in mind that the error can only be corrected in the original source file, not in the listing file!

## Output files

On successful assembly the EC16ASM emits three files
* myprog.lst (like above but combined with final hex listing)
* myprog.bin (Block-RAM initialization file for FPGA tool)
* myprog.ecm (File in EC16MON format for upload via terminal program)

## Syntax

* The EC16ASM is case-insensitive. Nevertheless it is highly recommended to use only lower case letters.
* Text following a semicolon is considered a comment and is ignored by EC16ASM
* The only valid separators are spaces and tabs
* Labels (see below) are made up of underscores, letters and numerals. The first character must not be a numeral.

## Labels



## Assembler Directives

The directives of the EC16ASM are 'org_e', 'org_i', 'equ', 'res_e', 'res_i' and 'dw_e'

### org_e
The EC16ASM has a counter to keep track of the used EXTMEM while assembling the code. This counter is set to zero at startup and can be set forward but never back with an org_e directive.
```
;Example list file of a program that shall run in the user RAM at 0x8000
                        r0 equ 0x00
                     
                        org_e 0x8000
                        
0x8000  0x6100  0x2000          load r0 0x2000
0x8002  0x8300          loop	movxi a r0
0x8003  0x8200                  movxi r0 a
0x8004  0xA000  0x8002          jmpd loop
		

List of labels

Line 1  r0 0 | 0x0000
Line 6  loop 32770 | 0x8002
```

### org_i
Like org_e but for the INTMEM

### equ
With this directive a label can be created and set to a specific 16-bit value

### res_e
This directive reserves a certain amount of EXTMEM for use as e.g buffer. It must be preceded by a label as reference to this buffer. The EXTMEM counter (see org_e) is advanced by the buffer size






