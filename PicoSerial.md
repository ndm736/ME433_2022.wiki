The RP2040 has two UART peripherals. In CircuitPython, UART is controlled with the [busio module](https://learn.adafruit.com/circuitpython-essentials/circuitpython-uart-serial).

Use the UART pins on GP0 and GP1 to connect to the HC-06, and power the HC-06 with 5V from the VBUS pin on the Pico (too bad the HC-06 can't run on 3.3V!) 

Use the following code to send data back and forth through the HC-06:

```py
import board
import busio # for the uart functions
import digitalio

led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

uart = busio.UART(tx=board.GP0, rx=board.GP1, baudrate=115200,  timeout= 1) # open the uart

i = 0 # a counter 

while True:
    s = "hello " + str(i) + "\r\n" # make a string to print
    i = i + 1
    uart.write(bytearray(s)) # uart prints are of type byte
    data = uart.readline() # read until newline or timeout
    print(data) # print the data received
    
    if data is not None:
        print(str(data,'utf-8')) # print the data as a string
        if str(data,'utf-8').strip() == "on": # strip() removes the hidden \r
            led.value = 1
        else:
            led.value = 0

```

The interesting thing is the timeout parameter when opening the UART. Any read function will return after the timeout period and return the value of None. Also, the data is always send and received as byte arrays, not strings, so there is always some conversion to do, and watch out for hidden characters that can be removed with strip().

Test the code, and practice sending data to the Pico from your keyboard.

For extra practice, have the Pico send the camera data to the computer using the HC-06 instead of the USB cable!