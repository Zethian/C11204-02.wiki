### To use this code a few things are needed.
1. A [Digi-Key Smartfusion2 Maker kit](https://www.digikey.com/en/product-highlight/m/microsemi-soc/smartfusion2-maker-board) with MMUART0 and MMUART1 connected on the fabric.
2. [SoftConsole](https://www.microsemi.com/product-directory/design-tools/4879-softconsole) installed.
3. A terminal such as [Termite](https://www.compuphase.com/software_termite.htm) on a computer with USB output.
4. A board for use with the C11204-01, with a logic level shifter on board (3v3 to 5v).

The High-Voltage Power Supply accepts commands on the format "STX <cmd> ETX <checksum> CR", such as "STXHPOETXECCR", where STX is 0x02, ETX 0x03 and CR 0x0D. All this is documented in the [Command reference sheet](https://confluence.slac.stanford.edu/download/attachments/213887199/K29-B61218Ke_C11204-01Command%20Reference.pdf?api=v2).

# How to program the code on the maker kit:
[Follow this guide to set up the project files](https://github.com/tstana/M2S010-MKR-KIT_FirstProj/wiki#firmware-design-using-softconsole), while using the firmware and main.c code that is posted in this hub.

The program makes use of a lot of memory movements, as that was the way the HVPS properly accepted the STX and ETX messages. If done in another way the message was not accepted with the error that STX was wrong.

# How to connect the boards
Currently an external level-shifter is used. When using this you need to make sure that the cable is connected to the right pin.
On the SmartFusion2 board, the external RX/TX for UART is on the unpopulated ESP8266 connector. The RX-pin is on pin 7, and the TX pin is on pni 2.
In addition to that you have the Vcc on pin 8, and GND on pin 1. These need to be connected to the low-voltage side on the level-shifter (on respective Vcc and GND pins).
![SmartFusion2 Pin Layout](https://github.com/Zethian/C11204-01/blob/master/smartfusion%202.png)

For the HVPC side, RX pin is on the orange listed pin, and TX is on the yellow pin. 
For the high-voltage side for the level-shifter, there is a 5v and GND output on the J3 connector. 
![C11204-01 Layout](https://github.com/Zethian/C11204-01/blob/master/Skiss.png)

# How to use the program
When in the terminal, you need to set up the connection rate as 38400baud, 8 data bits, 1 stop bit and even parity.
When connected, you should be able to write commands such as HON, and get the response with the same command. 
If the command sent is not recognized, the HVPS will respond with hxx instead of the command you sent, together with an error code that can be found in the command reference sheet linked at the beginning of this wiki.

The program automatically writes out the voltage, current and temperature in a certain interval. (This interval can be changed in the "MSS_TIM1_load_immediate()" function which is set up at the start of the program.) 
