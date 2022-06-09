The TT motors draw about 250mA without load, and up to 1A when applying a lot of torque, at 6V. The pin of a microcontroller maxes out at about 10mA at 3.3V, so an amplifier is needed to control the motor. The amplifier is called an H-bridge. We will use the [DRV8835](https://www.pololu.com/product/2135) from Pololu, which is a dual driver, so one chip can drive two motors.

Don't worry about wiring this up, the PCB will do it for you.
