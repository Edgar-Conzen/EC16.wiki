The EC16MON is a minimalistic monitor program written for the EC16-on-ICY40 implementation. 

It can be used to investigate and edit the INTMEM and EXTMEM memory spaces and to start program execution at any EXTMEM address.

**Basic rules**

* All values must be entered in hex, no prefix (0x) but just two or four digits with lowercase letters
  * To read or write the INTMEM, the address must be two digits wide 
  * To read or write the EXTMEM, the address must be four digits wide
* No superfluous spaces are allowed. See examples

**Examples**

* Reading external memory address 0
```
>0000<CR><LF>

 0000: A000
>
```
* Read range of external memory beginning at address 1 including address 11
```
>0001.000b<CR><LF>

0001: a000 0028 0000 0000 0000 0000 0000 0000 8500
000A: 0000 0000
>
```
* Write up to 8 words to external memory beginning at address 4000 (no output, no verify of written value)
```
>4000=1234 5678 9abc<CR><LF>
>
```
* Start execution at external address 4000 by adding 'r'
```
>4000r<CR><LF>
```
* Read internal memory address 0
```
>00<CR><LF>

00: A000
>
```
* Read range of internal memory beginning at address 1 including address 11
```
>01.0b<CR><LF>

01: a000 0028 0000 0000 0000 0000 0000 0000 8500
0A: 0000 0000
>
```
* Write up to 8 words to internal memory beginning at address 40 (no output, no verify of written value)
```
>40=1234 5678 9abc<CR><LF>
>
```

**Upload of user programs**

The EC16ASM assembler emits the code amongst others in the EC16MON format as a file with the extension *.ecm

These files can be uploaded via a terminal program as long as a pause of 1ms is added after each line.

After the upload is finished, the program can be started by giving the start address followed by 'r' (see examples above)
