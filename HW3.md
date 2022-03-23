We will use several types of digital communication protocols in this course. The first is UART - universal asynchronous receive and transmit, also called serial communication.  

[UART Video](https://youtu.be/WUkGI11IZyI) 

A microcontroller can communicate with a computer directly over USB if it has the right peripheral (the PIC32MX100 series does not, but the virtually identical PIC32MX200 series does), but the code is quite complicated. A common way to get around this is to use a UART to USB converter chip, available from companies like FTDI and Silicon Labs. The port generated on the computer is the same, so you can test with the external chip and later switch to internal USB and not have to change your computer code. We'll be using the [Adafruit CP2104 Friend USB to UART converter](https://www.adafruit.com/product/3309) (this is the last of the stock of CP2104 due to the global silicon shortage, there are [newer CP chips](https://www.adafruit.com/product/5335) coming out that do the same thing). You may need to install drivers, see the Adafruit page for more details.

For this assignment, follow along with the video and program the PIC to send a message to your computer every time the pushbutton is pressed. The code is adapted from the NU32 UART functions, [here](https://github.com/ndm736/ME433_2022/tree/main/uart).

**Save your code in a folder called HW3 on your repo, and make a short demonstration video, and submit both on Canvas.**