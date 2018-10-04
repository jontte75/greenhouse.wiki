# The idea
The main idea with this renewal is to learn new things and make the project more stable.
The Mega 2560 has far more pin's to be used, and having a SBC to handle "internet" things and steering from outside, makes Arduino code hopefully more clear and "simple". I chose to use Omega2 as SBC. Why not Raspberry or Orange Pi? Well I wanted to try something different, and there was a nice project on Kickstarter :smile:
Yes the Omega2 has limited amount of memory and storage, but in this case it should be enough.
  
![Fritzing picture](https://github.com/jontte75/greenhouse/blob/master/greenhouse_bb.png)

## Hardware used

* Arduino Mega 2560 (clone)
* Onion Omega2 Single Board Computer
  * 580MHz MIPS CPU
  * 64MB Memory
  * 16MB Storage
  * 15 GPIOs
  * 1 I2C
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
* Omega2 handles the Internet connection (for now sends data to ThingSpeak)
  * I2C is used to get data from Arduino to Omega2
* Omega2 could be enhanced to control Arduino; e.g. force watering, control lights etc.  

I2C between Arduino and Omega2 was first tested with simple Arduino code and python script running in Omega2. The actual process handling I2C communication and sending data to ThingSpeak is written with C++.

## The "gadget"
Here is the servo, opening the window:'

![The window opener](https://raw.githubusercontent.com/wiki/jontte75/greenhouse/IMG_20160602_152226.jpg)

Here is the PCB with Omega2 and LM317 providing 3.3v:

![The omega and lm317](https://raw.githubusercontent.com/wiki/jontte75/greenhouse/IMG_20170110_195517.jpg)

The gadget inside it's box (I used what I found at home, has worked fine for many summers now):

![The gadget](https://raw.githubusercontent.com/wiki/jontte75/greenhouse/IMG_20170811_204444.jpg)

## And the project continues

During summer 2017 this setup has proven to be more stable than the previous one. There are some issues with Wifi and Internet connection, mainly because the signal is not strong enough inside the greenhouse (next summer probably a repeater will be installed). There has not been any direct issues with Omega2, it has been stable. But some weird issues with i2c connection, could be wiring or some component in logic level shifter is messing around. Also some weird issues with the AM2320 (it just freaks out and stops giving real values). 
The project continues and evolves, and there are alot of things Omega2 can do more...or perhaps again a different approach :-)