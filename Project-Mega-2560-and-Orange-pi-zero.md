# The idea
The main idea with this renewal is to learn new things and make the project more stable and easier to maintain and develop further. Even if Omega2 had enough memory for some more functionality, I decided to try with a SBC with more memory. It would also be nice to try some new programming languages...

TODO: update frizing  
![Fritzing picture](https://github.com/jontte75/greenhouse/blob/master/greenhouse_bb.png)

## Hardware used

* Arduino Mega 2560 (clone)
* Orange-pi zero Single Board Computer
  * Allwinner H2+ (1.3 GHz Quad-core Cortex A7)
  * Mali400MP2 GPU @600MHz (Supports OpenGL ES 2.0)
  * 512MB DDR3 SDRAM (Shared with GPU)
  * 802.11 b/g/n (XR819)
  * 10/100M Ethernet
  * 802.11 b/g/n (XR819)
  * GPIO: 26 Pin and 13 Pin (2x USB, IR, AUDIO)
  * extension board: zero interface board with 2 more USB-ports
  
* Different kind of sensors
  * AM2320 humidity and temp sensor (i2c)
    * temperature and humidity inside the greenhouse
  * 2x DS1820 temperature sensors (One Wire)
    * one for outside temp and one to monitor temp inside the gadget
  * LDR
    * is it light or dark (sun is shining or not)
  * moisture probe (two Nails for now)
    * is the soil moist enough?
* servo
  * powerful enough to open the window (which in my case is very light)

## SW and design

* Arduino handles all measurement and controlling window (and later lights, heating, watering etc.)
 * idea is to make arduino part simpler in design, remove the configuration state and do the configuration via orange-pi
* Orange-pi handles the Internet connection
  * sends data to ThingSpeak
  * provides some local web-ui to show status and handle configuration 
  * Serial port is used to communicate with Arduino
  * orange-pi could give the correct configuration in start-up, 

At first the use of NodeRED will be tried

## The "gadget"
TODO