We will use several types of digital communication protocols in this course. The first is UART - universal asynchronous receive and transmit, also called serial communication.  

[UART Video](https://youtu.be/WUkGI11IZyI) 

A microcontroller can communicate with a computer directly over USB if it has the right peripheral (the PIC32MX100 series does not, but the virtually identical PIC32MX200 series does), but the code is quite complicated. A common way to get around this is to use a UART to USB converter chip, available from companies like FTDI and Silicon Labs. The port generated on the computer is the same, so you can test with the external chip and later switch to internal USB and not have to change your computer code. We'll be using the [Adafruit CP2104 Friend USB to UART converter](https://www.adafruit.com/product/3309) (this is the last of the stock of CP2104 due to the global silicon shortage, there are [newer CP chips](https://www.adafruit.com/product/5335) coming out that do the same thing). You may need to install drivers, see the Adafruit page for more details.

For this assignment, program the PIC to send a message to your computer every time the pushbutton is pressed. 

The UART is a peripheral that sends 8 bit characters out of the TX pin of one device and into the RX pin of another. The devices must:
* have common ground
* agree on the period of a bit (called a baud rate)
Between the CP2104 and the PIC, connect the grounds, the CP2104 TXD pin to the PIC RX pin, and the CP2104 RXD pin to the PIC TX pin. If you want, you can connect the CP2104 5V pin to the USB breakout 5V pin, and then not connect a USB cable to the USB breakout and only connect the USB cable to the CP2104 breakout (connecting them both is probably a bad idea if their 5V are shorted together).  

You get to choose the PIC TX and RX pins, but they don't appear on the pinout:
pinout image

This is because the UART pins can be relocated in code, using RPx pin names. In the IO chapter of the family reference manual link, you'll find the following tables for setting a pin as an output:
image
or an input:
image
For example, if you pick pin for the PIC TX and pin for the PIC RX, the code looks like:
'''
code
'''
Take a look at the UART initialization function from the NU32 library, [here](https://github.com/ndm736/ME433_2022/tree/main/uart). Edit this code to initialize your UART at 230400 baud, with 8N1, and without the RTS and CTS pins.  

Also adapt the NU32_readUART3 and NU32_writeUART3 functions for your UART.

**Save your code in a folder called HW3 on your repo, and make a short demonstration video, and submit both on Canvas.**