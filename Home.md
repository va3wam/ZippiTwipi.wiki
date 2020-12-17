<img src="https://github.com/va3wam/ZippiTwipi/blob/master/img/zippiTwipi.jpg" alt="ZipiTwipi Robot" width="800" height="500"> 
Welcome to the ZippiTwipi wiki. This repository contains the source code for a two wheeled inverted pendulum style robot. This platform will be used to investigate balancing methods for a two wheeled inverted pendulum style of robot using DC motors. It will also be used to refine our understanding and use of the Git and GitHub development tool suite.  

# Goals
The design goals of this robot application will build upon what has been learned during the execution of a parallel project detailed in the [va3wam Twipe robot repository](https://github.com/va3wam/TWIPe). Specific things that we hope to learn/achieve with this project are broken down into four categories. These categories include some high level robot related goals; some specific software objectives; some specific hardware goals and some specific GitHub tool chain related goals. All tasks, issues, goals and milestones are tracked in this repository under the [projects tab](https://github.com/va3wam/ZippiTwipi/projects). 

## Robot Goals
* Test effectiveness of closed loop DC brushed motors vs stepper motors in balancing applications
* Build a chassis capable of standing from rest on its own
* Make the robot capable of automatic PID tuning
* Understand the physics of balancing so we can model future iterations in simulation software

## Software Goals
* Embrace structures
* Embrace pointers 
* Break main code up into function based libraries    

## Hardware Goals
* Assess usefulness of buttons with integrated LEDs  
* Refine the quick release battery mechanism
* Achieve near-neutral weight distribution

## GitHub Goals
* Refine our use of projects
* Refine our use of releases
* Refine our use of branching

# Key Components
The following development boards and sub-boards are used for this rapid prototype:

## Huzzah32
This is the Adafruit development for the Espressif ESP32 SOC that runs the used for core logic of the robot. This board well documented [here](https://github.com/va3wam/va3wam.github.io/wiki/Electronic-Components)

## 4 Channel LM2596 Power Converter
The LM2596 Power Transformer 4 Independent Channel 3.3V/5V/12V/Adjustable Power Supply Converter Module converts the 20VDC battery power to the different voltages required by the robot's circuitry. It can be ordered [here](https://www.amazon.ca/gp/product/B082SN82HV/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)
 
Feature:
1. 3.3v, 5V, 12V fixed voltage output and adjustable voltage output.
2. Adjustable output voltage range 1.2V~37V.
3. Adopts 150KHz internal oscillation frequency, belongs to the second generation of switching voltage regulator, low power consumption, high efficiency.
4. 4-40V input voltage, with over-current fuse protection.
5. Good output linearity and adjustable load.
6. Low power standby mode, IQ typical value 80uA.
7. TTL power outage capability.

Specification:
* Item Type: 4 Channel Power Supply Module
* Input Voltage: 4-40V
* Output Voltage: 3.3v, 5V, 12V, Adjustable 1.2V～37V±4%
* Output Current: Max 3A )

## MD25
The Robot Electronics MD25 - 12v 2.8A dual H-bridge motor driver is used for the robots main drive motor control. We make use of the I2C and not the serial interface. The I2C interface of the MD25 H-bridge has two notable characteristics. First, the line level is 5VDC instead of 3VDC. Second, 100KHz is the upper speed limit for MD25 H-Bridge instead of the 400KHz that the ESP32 is capable of.

The MD25 motor controller and EMG30 DC motors detailed below were scavenged from a balancing robot project that was abandoned a number of years ago. This controller can still be purchased today (bundled with the EMG30 motor) [here](https://robot-electronics.co.uk/md25-12v-2-8a-dual-h-bridge.html).  
   
## EMG30
The main drive motors of the robot are a pair of Robot Electronics EMG30 GearMotors with encoders. The robot
The EMG30 is a 12v motor fully equipped with encoders and a 30:1 reduction gearbox. This motor can still be purchased today (bundled with the MD25 h-bridge driver) [here](https://robot-electronics.co.uk/md25-12v-2-8a-dual-h-bridge.html).

Here are its specs.
* Rated voltage 12v 
* Rated torque 1.5kg/cm 
* Rated speed 170rpm 
* Rated current 530mA 
* No load speed 216 
* No load current 150mA 
* Stall current 2.5A 
* Rated output 4.22W 
* Encoder counts 360 per drive shaft turn

## Logic Level Converter
A KeeYees 4 Channel I2C Logic Level Converter Bi-Directional Module 3.3V to 5V Shifter is used to convert I2C signal levels between the ESP32 SOC (3.3VDC) and the MD25 motor controller (5.0 VDC). You can purchase these boards [here](https://www.amazon.ca/gp/product/B07LG646VS/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)

## MPU6050
This is the development board that houses the gyroscope and accelerometer used to detect the orientation of the robot. 
This board well documented [here](https://github.com/va3wam/va3wam.github.io/wiki/Electronic-Components)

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

## Limit Switches
Twidec/12Pcs 5A 125 250V AC SPDT 1NO Short Metal Hinge Roller Lever Arm Switch Snap Action Button Type 2 Pins Mini Micro Limit Switch KW11-3Z09 are mounted at the front and back  of the robot. They are used to both detect when the robot falls over as well as to hold the robot at an angle which will allow the robot to self balance from rest.

* Model: KW11-3Z-09 Material : Plastic, Metal.Body size ：20mm x 6mm x 10.6mm/0.79"x0.25"x0.4"（L*W*H）
* Rated Current and Voltage:5A 125V 250VAC.
* Contact Type: 1NO ；Switch lifetime:1,000,000 times.
* Purchase [here](https://www.amazon.ca/gp/product/B07PHW3H27/ref=ppx_yo_dt_b_asin_title_o09_s00?ie=UTF8&psc=1)

## Battery
A DEWALT DCB230C 20V Battery Pack including 1 battery and one charger is used to power the robot. You can order this item [here](https://www.amazon.ca/gp/product/B079LDT7ML/ref=ppx_yo_dt_b_asin_title_o09_s01?ie=UTF8&psc=1)

## USB power cable
To power the ESP32 from the battery a zdyCGTime Micro USB Screw Terminal Block Connector Cable Micro USB 2.0 Male Plug to 5 Pin/Way Female Bolt Screw with Shield terminals Pluggable Type Adapter Cable (Male) is used. You can order this item [here](https://www.amazon.ca/gp/product/B07QQLDTQH/ref=ppx_yo_dt_b_asin_title_o07_s00?ie=UTF8&psc=1). Find the wiring details for this cable [here](https://github.com/va3wam/ZippiTwipi/blob/master/doc/microUSB2-to-huzzah32-power-wiring.ods).

## Battery Mounting Port
The quick-change battery feature is possible thanks to the Battery Adapter for DeWALT 20v Max 18v Dock Power which can be purchased [here](https://www.amazon.com/gp/product/B08B1GLBCV/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)

## FeatherWing Tripler Mini Kit 
This is a prototyping board for Adafruit Feather compatible boards. This feather board system provides an easy framework for rapid prototyping circuits based around the Huzzah32 development board. You can purchase this expansion board [here](https://www.adafruit.com/product/3417)

## LCD
See LCD information [here](https://github.com/va3wam/TWIPi/wiki/1.4.5-LCD)