Welcome to the ZippiTwipi wiki! This robot is an experimental platform used to experiment with balancing methods for a two wheeled inverted pendulum style of robot using DC motors.  

# Goals
The design goals of this iteration of robot build builds upon what has been learned during the parallel project building the Twipe robot. Specific things we hope to learn/achieve with this project are broken down into Robot related goals and GitHub related goals and are listed below:

## Robot Goals
* Test out the performance of DC motors vs stepper motor
* Build chassis capable of standing from rest on its own
* Make the robot capable of automatic PID tuning
* Refine the quick release battery mechanism
* Understand the physics of balancing so we can model future iterations in software

## GitHub Goals
* Refine our use of projects
* Refine our use of releases
* Refine our use of branching

# Key Components
The following development boards and sub-boards are used for this rapid prototype:

* The Adafruit Huzzah32 development board is used for core logic
* A Robot Electronics MD25 - 12v 2.8A dual H-bridge motor driver (using the I2C interface) is used for motor control
* A pair of Robot Electronics EMG30 - GearMotors with encoders drive the wheels of the robot
* A KeeYees 4 Channel I2C Logic Level Converter Bi-Directional Module 3.3V to 5V Shifter for Arduino. THis is used to convert I2C signal levels between the ESP32 (3.3VDC) and the MD25 (5.0 VDC)

## MD25
The I2C interface of the MD25 H-bridge has two notable characteristics. First, the line level is 5VDC instead of 3VDC. Second, 100KHz is the upper speed limit for MD25 H-Bridge instead of the 400KHz that the ESP32 is capable of. 
   
## EMG30
The EMG30 is a 12v motor fully equipped with encoders and a 30:1 reduction gearbox. Here are its specs.
* Rated voltage 12v 
* Rated torque 1.5kg/cm 
* Rated speed 170rpm 
* Rated current 530mA 
* No load speed 216 
* No load current 150mA 
* Stall current 2.5A 
* Rated output 4.22W 
* Encoder counts 360 per drive shaft turn

## On/Off Switch
* Purpose: Turn main power on and off 
* On/off switch with blue LED - the long one
* Rugged Metal On/Off Switch with Blue LED Ring - 16mm Blue On/Off
* Product Link: [Rugged Metal On/Off Switch with Blue LED Ring - 16mm Blue](https://www.adafruit.com/product/915#technical-details)
* Positive and negative posts on the outside are for the LED
* C1 - To the thing being powered
* NO1 - When button is down - from battery positive?
* NC1 - When button is up - from nothing?
* LED off = power off
* LED flashing = booting up
* LED solid on = Powered up and ready

## Reset Switch
* Purpose: Reset Huzzah
* Momentary push button - the short one 
* Button behaviour - Normally Open
* Product Link: [Rugged Metal Pushbutton - 16mm 6V RGB Momentary](https://www.adafruit.com/product/3350) 
* Technical Specs: [Datasheet](https://cdn-shop.adafruit.com/product-files/3350/C5279+datasheet+PM161F-10E-RGB-12V-S-IP67.pdf)
* Copper left - Connect to Huzzah reset button
* Copper right - Connect to GND
* C+ -  This is the anode. Connect to 3-6VDC or use 1K ohm resistor in series with the LED cathodes to keep the LED current at around 20mA.
* R - Huzzah GPIO. Pull to ground to light up. Use PWM to mix colours with other LEDs 
* G - Huzzah GPIO. Pull to ground to light up. Use PWM to mix colours with other LEDs
* B - Huzzah GPIO. Pull to ground to light up. Use PWM to mix colours with other LEDs
* Decide what LED colours mean later


