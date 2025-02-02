# EC16 Soft Processor Wiki


![Memory model of an EC16-on-ICY40 example implementation](https://github.com/user-attachments/assets/d751d857-5078-468c-94c6-d685f8f9e3f1)

## Quick start guide

**What you need to get started (on a Windows system)**

* ICY40 board with the example implementation
* Text editor, preferably Notepad++ with EC16ASM syntax highlighting
* Assembler EC16ASM.py
* Python 3.x installed
* Terminal program with delay-per-line feature, e.g. Tera Term (V4.108)

***
**Part 1 (Setup communication)**

Connect the ICY40 to your computer and take a look in the Device Manager. Two consecutive COM ports must appear.
* Open Tera Term and go to Setup -> Serial Port
* Port: the **second** COM Port
* Speed: 115200
* Data: 8 bit
* Parity: none
* Stop bits: 1 bit
* Flow control: none
* Transmit delay: 0 msec/char   **1** msce/line
* Press 'New open'

The leftmost pushbutton PB4 is used as processor reset. Push it and the ECMON monitor program will display its welcome message in the terminal window.

```
EC16 CPU on ICE40UP5K @ 20 MHz
16kW RAM 8000-BFFF
>
```

***
**Part 2 (Install the assembler)**

* Download the [EC16ASM assembler)](https://raw.github.com/Edgar-Conzen/EC16/main/Download/ec16asm.py)
* Create a folder like e.g. C:\ec16asm and copy ec16asm.py there
* Open a Windows command prompt, check the python installation and the assembler
```
Microsoft Windows [Version 10.0.22631.4751]
(c) Microsoft Corporation. Alle Rechte vorbehalten.

C:\Users\User>python --version
Python 3.11.4

C:\Users\User>cd c:\ec16asm

c:\ec16asm>python ec16asm.py

EC16ASM  V1.0.0 040125 -  Assembler for the EC16 microprocessor

Error in command line! Usage: ec16asm.py "mainfile.asm"

c:\ec16asm>
```
The error message is fine at this point

***
**Part 3 (Prepare the text editor and write your first program)**

* Get the [EC16ASM syntax highlighting file](https://raw.github.com/Edgar-Conzen/EC16/main/Download/EC16_ASM_Syntax_for_NotepadPP.xml)
* Open Notepad++
* Go to Language -> User Defined Language -> Define your language...
* Choose Import and select the downloaded file 'EC16_ASM_Syntax_for_NotepadPP.xml'
* Save the current empty editor window as C:\ec16asm\test1.asm
* Type the following lines

```
r0 equ 0x00

org_e 0x8000

        load r0 0x2000
loop	movxi a r0
        movxi r0 a
        jmpd loop
```
* You should see the keywords highlighted
* Now **save the file**

***
**Part 4 (Assemble)**

* **DID YOU SAVE THE FILE ?**
* Switch to the command prompt and call the assembler with the name of the program 
```
c:\ec16asm>python ec16asm.py test1.asm

EC16ASM  V1.0.0 040125 -  Assembler for the EC16 microprocessor


 S U C C E S S

Assembly complete without errors
Generated the following files :
 -   test1.lst   (full listing)
 -   test1.bin   (bin data for FPGA memory)
 -   test1.ecm   (hex data for upload with ECMON via terminal)

c:\ec16asm>
```

***
**Part 5 (Send the program to the EC16 and run it)**

* Switch to Tera Term and go to File -> Send file
* Navigate to C:\ec16asm and open test1.ecm
* The following will show up in the terminal windows

```
EC16 CPU on ICE40UP5K @ 20 MHz
16kW RAM 8000-BFFF
>8000=6100 2000 8300 8200 a000 8002
>
```
* Now type **8000r** and **Enter** to run the program

As long as you press the pushbuttons PB0 to PB3 the corresponding LED0 to LED3 will light up.

When you are done testing press PB4 to end the program and return to the monitor.

S U C C E S S










