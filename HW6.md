(These videos are not very useful because we are using a different IMU and SPI instead of I2C to talk to it, but I'll link to them anyway:)  
[IMU video from 2020](https://youtu.be/to7Ir_EsIUE)  
[IMU video for 2021](https://youtu.be/5K3-SXBroUw)  

An IMU, or inertial measurement unit, is a sensor that is used to calculate position, velocity, or acceleration. Modern IMUs are [MEMS devices](https://en.wikipedia.org/wiki/Microelectromechanical_systems), with built in analog to digital converters, and their own dedicated microcontroller to control and process the data ([example from Digikey](https://www.digikey.com/en/articles/techzone/2018/jan/apply-sensor-fusion-to-accelerometers-and-gyroscopes?utm_medium=email&utm_source=evn&utm_campaign=30701_EVN1806A&utm_content=LearnMore2_US&utm_cid=5340605&WT.v_sub=1002993&WT.mc_id=em_EVN1806A.US.Send&WT.z_email=30701_EVN1806A0B0US_LearnMore2&mkt_tok=eyJpIjoiTUROaFlqSTFZVGhsWXpjeSIsInQiOiJsMlg3UFZJTjlNd1BiYnZCNkozQjhLckxuZFBBRFZocGI5cUtLUHQ2a0x3clwvTmRLa2xlRmxTV2tKRzRjbVRZSVQ1VmhnTCtMOHJROG9DdnEyODlxUHhvQzVzYWNneXg4Tk5OUTNwNUxBV0wyMWVkd0Mybzl3SFlsRzFkcnFyTDEifQ%3D%3D)).  

IMUs combine accelerometers, gyroscopes, magnetometers, and altimeters. Often they come packaged together in a single chip (although altimeters are still new technology and less common). The sensors typically communicate over I2C or SPI.  

We will use the MPU6050 accelerometer and gyroscope chip made by Invensense ([datasheet](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf) and [register map](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Register-Map1.pdf)), soldered onto a breakout board by [Stemedu](https://www.amazon.com/MPU-6050-Accelerometer-Three-Axis-Arduino-Quadcopter/dp/B07PY38BCB). This is kind of an old chip, but it is available to purchase at the moment.    

This chip measures acceleration (accelerometer) and angular velocity (gyroscopic) data about the X, Y, and Z axes with 16 bit resolution, with a variety of sensitivities. It contains a temperature sensor so that it can self correct for temperature effects, and we can also access the temperature data as a 16 bit number.  

The MPU6050 can communicate over I2C or SPI. We will use SPI to keep the communication as fast as possible and free up our I2C pins to talk to an LCD (next week). (Note this is the opposite of what is typically done - displays take a lot of data so SPI, which is really fast, is usually used, and if you have a lot of sensors then you probably want to minimize the number of pins used, for which I2C is better)  

We will write a custom library to communicate with the MPU6050. The IMU contains many registers that need to be initialized to turn on the sensors and select the desired sensitivities. But first we need to figure out the connections and the low level SPI communication.  

The Stemedu board breaks out the VCC and GND pins, to be connected to 3.3V and ground. The next set of pins, SCL, SDA, XDA, and XCL, are used for communication. The I2C method is preferred, using SCL and SDA, but we will use 



Write to several registers to initialize the chip. Once initialized, you can read from the data registers to figure out the acceleration, angular velocity, and temperature of the chip.  

The first challenge is to figure out which registers to write to to initialize the chip. This chip has many cool features, but we just want the bare bones ability to read the three acceleration, three angular velocity, and temperature data at any time. Out of the dozen registers, we only need to change three.  







Put the code in a folder called HW6 in your repo, and make a short video demonstrating the data output and upload to Canvas.  