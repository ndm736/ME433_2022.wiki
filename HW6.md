(This year we'll use SPI to communicate with the IMU, not I2C like in these videos, so they're probably not very useful this year)  
[IMU video from 2020](https://youtu.be/to7Ir_EsIUE)  
[IMU video for 2021](https://youtu.be/5K3-SXBroUw)  

An IMU, or inertial measurement unit, is a sensor that is used to calculate position, velocity, or acceleration. Modern IMUs are [MEMS devices](https://en.wikipedia.org/wiki/Microelectromechanical_systems), with built in analog to digital converters, and their own dedicated microcontroller to control and process the data ([example from Digikey](https://www.digikey.com/en/articles/techzone/2018/jan/apply-sensor-fusion-to-accelerometers-and-gyroscopes?utm_medium=email&utm_source=evn&utm_campaign=30701_EVN1806A&utm_content=LearnMore2_US&utm_cid=5340605&WT.v_sub=1002993&WT.mc_id=em_EVN1806A.US.Send&WT.z_email=30701_EVN1806A0B0US_LearnMore2&mkt_tok=eyJpIjoiTUROaFlqSTFZVGhsWXpjeSIsInQiOiJsMlg3UFZJTjlNd1BiYnZCNkozQjhLckxuZFBBRFZocGI5cUtLUHQ2a0x3clwvTmRLa2xlRmxTV2tKRzRjbVRZSVQ1VmhnTCtMOHJROG9DdnEyODlxUHhvQzVzYWNneXg4Tk5OUTNwNUxBV0wyMWVkd0Mybzl3SFlsRzFkcnFyTDEifQ%3D%3D)).  

IMUs combine accelerometers, gyroscopes, magnetometers, and altimeters. Often they come packaged together in a single chip (although altimeters are still new and less common). The sensors typically communicate over I2C or SPI.  

We will use the [MPU6050 accelerometer](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf) and gyroscope chip made by Invensense, soldered onto a breakout board by [Stemedu](https://www.amazon.com/MPU-6050-Accelerometer-Three-Axis-Arduino-Quadcopter/dp/B07PY38BCB). This is kind of an old chip, but it is available at the moment.    

This chip measures acceleration (accelerometer) and angular velocity (gyroscopic) data about the X, Y, and Z axes with 16 bit resolution, with a variety of sensitivities. It contains a temperature sensor so that it can self correct for temperature effects, and we can also access the temperature data as a 16 bit number.  

The MPU6050 can communicate over I2C or SPI. We will use SPI to communicate as quickly as possible.  



Write to several registers to initialize the chip. Once initialized, you can read from the data registers to figure out the acceleration, angular velocity, and temperature of the chip.  

The first challenge is to figure out which registers to write to to initialize the chip. This chip has many cool features, but we just want the bare bones ability to read the three acceleration, three angular velocity, and temperature data at any time. Out of the dozen registers, we only need to change three.  



To turn on the accelerometer, write to the CTRL1_XL register. Set the sample rate to 1.66 kHz, with 2g sensitivity, and 100 Hz filter.  

To turn on the gyroscope, write to the CTRL2_G register. Set the sample rate to 1.66 kHz, with 1000 dps sensitivity.  

The last register to change is.

Write a SPI_read_multiple() function. The prototype should look like:  

`void I2C_read_multiple(unsigned char address, unsigned char register, unsigned char * data, int length)`  


Once you have your unsigned char array, reconstruct the signed short value by shifting the high byte and ORing it with the low byte.  

Call the function with the 7 bit write address of the chip (both the write and read address will be used, we'll add the 1 at the end to make the read address from the write address) and the OUT_TEMP_L register. Send the pointer to an array of unsigned chars as data, and the size of the array as length. There are 14 8 bit bytes to read, to recombine into 7 16 bit shorts containing the temperature, three axes of gyroscope data, and three axes of accelerometer data, so make the data array have 14 values, and send 14 as the length.  

Also note, if you wanted to read only the accelerometer data, you could use the same function, sending the address, the OUTX_L_XL register, and an array with a length of 6. 

Many I2C chips allow you to read data out like this, as long as the registers you need are sequential.  

Print the 7 signed short values to your display and double check that they make sense. With a 2g sensitivity and Z facing up, the Z acceleration value should be about -16383, and the X and Y acceleration values should be about 0. When not moving, the X Y and Z gyro values should be about 0. The temperature value should increase if you touch the chip to warm it up, if you want you can do the math to display the temperature in degree C (a value of 0 is 25 deg C, a value of -32767 is -40 deg C, a value of 32767 is 85 deg C). All of the values should fluctuate a little, and have some slight bias. We will investigate these further later on.  



Put the code in a folder called HW6 in your repo, and make a short video demonstrating the data output and upload to Canvas.  