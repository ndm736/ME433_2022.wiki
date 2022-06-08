

Get the Pico to talk to the HC-06: 

```py
import board
import busio # for the uart functions
import time

uart = busio.UART(tx=board.GP0, rx=board.GP1, baudrate=9600,  timeout= 1) # open the uart

while True:
    s = "AT+VERSION" # make a string to print
    uart.write(bytearray(s)) # uart prints are of type byte
    time.sleep(1)
    data = bytearray()
    while(uart.in_waiting):
        data=data+uart.read(1) # read 1 byte and add to the string
    print(data.decode()) # print the data received
```

Change the name of the bluetooth connection:

```py
import board
import busio # for the uart functions
import time

uart = busio.UART(tx=board.GP0, rx=board.GP1, baudrate=9600,  timeout= 1) # open the uart

while True:
    s = "AT+NAMEnick-robot-camera" # make a string to print
    uart.write(bytearray(s)) # uart prints are of type byte
    time.sleep(1)
    data = bytearray()
    while(uart.in_waiting):
        data=data+uart.read(1) # read 1 byte and add to the string
    print(data.decode()) # print the data received
```

Change the baud to 115200:
```py
import board
import busio # for the uart functions
import time

uart = busio.UART(tx=board.GP0, rx=board.GP1, baudrate=9600,  timeout= 1) # open the uart

while True:
    s = "AT+BAUD8" # make a string to print
    uart.write(bytearray(s)) # uart prints are of type byte
    time.sleep(1)
    data = bytearray()
    while(uart.in_waiting):
        data=data+uart.read(1) # read 1 byte and add to the string
    print(data.decode()) # print the data received
```

Check that the HC-06 is now using 115200:

```py
import board
import busio # for the uart functions
import time

uart = busio.UART(tx=board.GP0, rx=board.GP1, baudrate=115200,  timeout= 1) # open the uart

while True:
    s = "AT+VERSION" # make a string to print
    uart.write(bytearray(s)) # uart prints are of type byte
    time.sleep(1)
    data = bytearray()
    while(uart.in_waiting):
        data=data+uart.read(1) # read 1 byte and add to the string
    print(data.decode()) # print the data received
```

Connect to the bluetooth device on your computer, the passcode is 1234 by default, run the following code and open the bluetooth port in screen or putty:


```py
import board
import busio # for the uart functions
import time

uart = busio.UART(tx=board.GP0, rx=board.GP1, baudrate=115200,  timeout= 1) # open the uart
i = 0

while True:
    mys = "hello " + str(i) + "\r\n" # make a string to print
    i = i + 1
    uart.write(bytearray(mys)) # uart prints are of type byte
    time.sleep(1)
```

Now the Pico can talk to the computer wirelessly!  