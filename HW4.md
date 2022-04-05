
Once you have designed and tested a circuit in a breadboard you should transfer it to a permanent, soldered solution to prevent wires from falling out. A PCB, or printed circuit board, is designed in software and ordered from a "board house". Depending on complexity, PCBs can be made for a few tens of dollars and delivered within a week (shipping is most of the cost!). I will order enough of the PCBs that I have designed so that you can use mine, but if you want you can order the PCB that you will design for your own, custom board.  

I will order from [PCBway](https://www.pcbway.com/), other common board houses are [OSHPARK](https://oshpark.com/), [JLCPCB](https://jlcpcb.com/), and [SeeedStudio](https://www.seeedstudio.com/fusion_pcb.html) (I have a sneaking suspicion that all of them are manufactured in the same factory). There are also some manufacturers closer to Chicago, like [Twisted Traces](https://www.twistedtraces.com/) over by O'Hare and [Advanced Circuits](https://www.4pcb.com/) in Colorado, but they tend to be more expensive.  

A PCB is designed in several steps in a 2d CAD software. We will use the [free version](https://www.autodesk.com/products/eagle/free-download) of [Eagle](https://www.autodesk.com/products/eagle/overview). Industry tends to use [Cadence](https://www.cadence.com/en_US/home/tools/pcb-design-and-analysis.html), and the open source [Kicad](https://kicad.org/) is good too.  

The steps are:
1. Collect datasheets for all the components and make a library of parts
2. Draw the circuit diagram (netlist)
3. Draw the layout (the actual wires)
4. Generate the files (Gerber files) and send to the board house

Using Eagle, this means we will make a library (.lbr file), then a schematic (.sch), then the layout (.brd file), and finally the gerbers (7 different file types). We will double check the gerber files by viewing them online, and another good check is to print the design on paper and put the chips on the paper to make sure that they fit. Eagle has good error checking to prevent short circuits, but there is plenty of opportunity for us to introduce design errors by flipping pins or designing parts upside down.  

We haven't covered some of the components that the PCB needs, so you'll have to trust that I have picked the right pins on the PIC to make them work. Here is the list of components that will go on the board:

* PIC32MX170F256B, plugged into a [socket](https://www.digikey.com/en/products/detail/on-shore-technology-inc/ED281DT/4147600)
* Pololu 3.3V regulator
* [Micro USB connector](https://www.digikey.com/en/products/detail/amphenol-icc-fci/10118194-0001LF/2785389)
* [Slide switch](https://cdn-shop.adafruit.com/datasheets/EG1218draw.pdf)
* 3mm LEDs
* 1/4W resistors
* 0.1uF and 10uF capacitors
* Pushbuttons
* Adafruit CP2104 Friend
* STM7789 IPS Display
* [Pololu DRV8835](https://www.pololu.com/product/2135) h-bridge breakout

You can find part numbers and datasheets on the [Parts kit list](google doc)

We will use the slide switch to change between the USB power source and a battery. The h-bridge will connect to 2 brushed DC gearmotors, and the IO expander can be used to add more components like LEDs and buttons. The camera uses a lot of pins, so the PIC will be able to use the display or the UART-USB converted, but not both at the same time. 

The related Eagle files are in [here](https://github.com/ndm736/ME433_2022/tree/main/eagle).

Here is my circuit diagram:
![PIC32MX 2022 circuit diagram](png)

Here is my board layout:
![PIC32MX 2022 board layout](png)

Follow along with the following videos to make your library, schematic, and board layout:

[Make an Eagle library 2022]()  

[Make an Eagle schematic 2022]()  

[Make an Eagle board 2022]() 

[Make an Eagle library 2021](https://youtu.be/yBeBbdB5kKs)  

[Make an Eagle schematic 2021](https://youtu.be/8Z8a0uGpT6w)  

[Make an Eagle board 2021](https://youtu.be/Z0DuaV06cbw)  

**Make a folder called HW4 in your git repo and add your eagle files, including an image of the schematic and an image of the board layout. Submit a link to the folder in Canvas. If you want to order you board, message me so I can do a quick check before you place the order**
