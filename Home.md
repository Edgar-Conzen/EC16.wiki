# EC16 Soft Processor Wiki


![Memory model of an EC16-on-ICY40 example implementation](https://github.com/user-attachments/assets/d751d857-5078-468c-94c6-d685f8f9e3f1)


## What you need to get started (on a Windows system)
* ICY40 board with the example implementation
* Text editor, preferably Notepad++ with EC16ASM syntax highlighting
* Assembler EC16ASM.py
* Python 3.x installed
* Terminal program with delay-per-line feature, e.g. Tera Term (V4.108)

## Part 1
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






