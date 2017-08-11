# Welcome to the greenhouse wiki! :green_salad:
This wiki will describe the greenhouse project, backgrounds and issues encountered during the project.

## Background
I had just become friend of arduino, when I noticed that we had an issue with our small greenhouse. Because we are at work during day, the window was mostly forgotten to be opened. This caused that the temperature sometimes raised too high during the day, causing troubles. The humidity raised also too high, on not so warm days, causing mold issues. I started to think that it would be nice if I could do something useful with my arduinos...the rest is history :smile:  

## Status
After running quite successfully whole summer 2016, it is time again for some renewal :nerd_face: 
The ESP8266 had some issues during the latter part of summer, and lost Wifi connection very often, and required re-boot for data to be updated to Thingspeak.

## Future (and near future)
Since the Arduino Pro Mini has a limited set of headers (and memory), next is to replace it with a mega 2560.
Since there was quite much stability issues with the ESP8266 used (esp-05), will now try with single-board computer(ABC, eg. Raspberry Pi), so that arduino just handles collecting of data and controlling stuff. The SBC will ask data from arduino and send it to thingspeak. This will hopefully also make the arduino code abit clearer.