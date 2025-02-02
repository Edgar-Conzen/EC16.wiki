## Source file management

As a first step the EC16ASM manages the different source files.

The source file management is somewhat unusual but straightforward: only one file is passed as command line parameter (e.g. myprog.asm) while all other files must be referenced via include directives. 

Conflicts like infinite inclusion loops or label redefinitions are prevented by the EC16ASM by keeping record of the already included files and dismissing them if necessary.

The successful fusion of all source files is emitted as listing file (e.g. myprog.lst) while it is simultaneously kept in memory for further processing. All error messages reference the line number of the listing file. So in order to investigate an error the listing file must be opened.

Please keep in mind that the error can only be corrected in the original source file, not in the listing file!

## Output files

On successful assembly the EC16ASM emits three files
* myprog.lst (like above but combined with final hex listing)
* myprog.bin (Block-RAM initialization file for FPGA tool)
* myprog.ecm (File in EC16MON format for upload via terminal program)

## Syntax

* The EC16ASM is not case sensitive and converts all source code to lower case before parsing it (except for strings after a dw_e directive). So when defining e.g. 'r0 equ 10' EC16ASM treats r0 and R0 as the same token. Yet since the listing file is a copy of the source files it retains the case. Nevertheless it is highly recommended to use only lower case letters.
* Text following a semicolon is considered a comment and is ignored by EC16ASM
* Labels are representations of numbers and are made up of underscores, letters and numerals. The first character must not be a numeral.
* The only valid separators are space and tab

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






