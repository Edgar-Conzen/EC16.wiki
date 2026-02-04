## Synopsis

This is a short overview of the EC16ASMs operating principle and keywords. For in-depth explanations see the tutorial section.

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
* Labels are made up of underscores, letters and numerals. The first character must not be a numeral.
* The EC16 assembler syntax is geared towards avoiding all unnecessary overhead
  * The only valid separators are spaces and tabs. DO NOT use colons or commas
  * Labels MUST NOT be the only element in a line but must be followed by an instruction or an assembler directive
* Numbers must be in the range of 0..65535 and can be expressed as binary, octal, decimal and hexadecimal
* Strings must be surrounded by "double quotes"

## Labels

The term 'label' in the context of the EC16ASM means the textual representation of an UINT16 constant.

Example 1: 
```
reg7  equ  7
```
This directive defines the label 'reg7' to be equal to the constant value 7. Whenever 'reg7' is used, the EC16ASM will replace it with the value 7.

Example 2:
```
loop  jmpd loop
```
The second way to define a label is stating it as the first element in a line of code. The value is then taken from the corresponding EXTMEM or INTMEM counter (see below).

Labels must not and cannot be redefined. 
They must not be the only element in a line but must be followed by an opcode or a directive

## EXTMEM and INTMEM counters

These are two ES16ASM-internal counters that keep track of the current EXTMEM and INTMEM addresses while assembling the code. Their values are also used to define labels and resolve the jump addresses. Some directives (aka pseudo opcodes) can be used to manipulate them.

## Assembler Directives

The directives of the EC16ASM are **equ**, **org_e**, **org_i**, **res_e**, **res_i** and **dw_e**

### equ
With this directive a label can be created and deliberately set to a specific 16-bit value.
Example: 
```
reg7  equ  7
```

### org_e
The EC16ASMs EXTMEM counter keeps track of the used EXTMEM while assembling the code. It is set to zero at startup and can be set forward but never back with an org_e directive.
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
Analogous to org_e but for the EC16ASMs INTMEM counter. See the tutorial section for in-depth explanation.

### res_e
This directive reserves (but does not initialize) a certain amount of EXTMEM, i.e. it simply increases the EC16ASMs internal EXTMEM counter by the given value. It can be used e.g. to reserve space for a buffer and is usually preceded by a label for reference.
Example: 
```
keyb_buf  res_e 10   ; buffer for up to 10 keystrokes
```

### res_i
Analogous to res_e but for the INTMEM.

### dw_e

This directive initializes an EXTMEM section with arbitrary values and reserves the section by advancing the EXTMEM counter. Use cases are string constants and data tables. Usually it is preceded by a label for reference.
Example:
```
Source
org_e 0x8000
msg_hello    dw_e "Hello!" 0
some_numbers dw_e 0b1101 0o11 0x2000 1234                        

Listing
0x8000  0x0048  0x0065  0x006C  0x006C  0x006F  0x0021  0x0000 | msg_hello  dw_e "Hello!" 0
0x8007  0x000D  0x0009  0x2000  0x04D2 | some_numbers dw_e 0b1101 0o11 0x2000 1234
```

### Hint
There are no memory qualifiers like INTMEM or EXTMEM because all instructions are unequivocal regarding the memory space of their arguments.
Example: MOV A. You simply state

```
mov a 0x20     ;correct
mov a 0x0020   ;also correct
mov a 0x1000   ;WRONG since the INTMEM address range is only 0..255

reg7 equ 7     ;use a label as address
mov a reg7     ;correct since reg7 = 7

Also wrong : 
mov a INTMEM 0x20
since there are no such qualifiers
```

It is clear that the MOV A instruction refers to the INTMEM space since there is no corresponding MOV A EXTMEM instruction. 
All opcodes are carefully selected to avoid such ambiguities.







