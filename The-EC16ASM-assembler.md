## Source file management

In a first step the assembler manages the different source files.

The EC16ASMs source file management is somewhat unusual but straightforward: only one file is passed as command line parameter (e.g. myprog.asm) while all other files must be referenced via include directives. 

Conflicts like infinite inclusion loops or label redefinitions are prevented by keeping record of already included files and dismissing them.

The successful fusion of all source files is emitted as listing file (e.g. myprog.lst) and simultaneously kept in memory for further processing. All error messages reference the line number of the listing file. So in order to investigate an error the listing file must be opened.

Please keep in mind that the error can only be corrected in the original source file, not in the listing file!

## Output files

On successful assembly the EC16ASM emits three files
* myprog.lst (like above but combined with final hex listing)
* myprog.bin (Block-RAM initialization file for FPGA tool)
* myprog.ecm (File in EC16MON format for upload via terminal program)




