## Input source files

The source file management of the EC16ASM is somewhat unusual but straightforward: only one file is passed as command line parameter (e.g. myprog.asm) while all other files must be referenced via include directives. 

In a first step the EC16ASM pulls together all source files and combines them into a single listing file (e.g. myprog.lst). Conflicts like infinite inclusion loops or label redefinitions are prevented by keeping track of the already included files and dismissing them.

All following error messages reference the line number of the listing file. So in order to investigate an error the listing file must be opened.

Please keep in mind that the error can only be corrected in the original source file, not in the listing file!

## Output files

On successful assembly the EC16ASM emits three files
* myprog.lst (like above but combined with final hex listing)
* myprog.bin (Block-RAM initialization file for FPGA tool)
* myprog.ecm (File in EC16MON format for upload via terminal program)

## Syntax

* The EC16ASM is case-insensitive. Nevertheless it is highly recommended to use only lower case letters.
* Text following a semicolon is considered a comment and is ignored by EC16ASM
* Labels (see below) are made up of underscores, letters and numerals. The first character must not be a numeral.
* The only valid separators are spaces and tabs

## Labels



## Assembler Directives

The directives of the EC16ASM are 'org_e', 'org_i', 'equ', 'res_e', 'res_i' and 'dw_e'

### org_e
The EC16ASM has a counter to keep track of the used EXTMEM while assembling the code. This counter is set to zero at the beginning and can be set forward but never back with an org_e directive.

### org_i
Like org_e but for the INTMEM

### equ
With this directive a label can be created and set to a specific 16-bit value

### res_e
This directive reserves a certain amount of EXTMEM for use as e.g buffer. It must be preceded by a label as reference to this buffer. The EXTMEM counter (see org_e) is advanced by the buffer size






