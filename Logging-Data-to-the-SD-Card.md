# How to Log Data to the SD Card

This guide is to help you get familiar with the process of logging data from sensors to the SD card. To do this, we will demonstrate this with the Adafruit Feather M0 Adalogger board that has a build in SD card chip reader. We will also be using the DS3231 Precision Real Time Clock (RTC) Featherwing board as well as the Featherwing Tripler Mini Kit. 

**Before you start, make sure you have installed both Arduino and Loom.** 

## Setting Up Your Hardware

The first step you need to do is make sure your hardware is properly setup. If you are not using the same boards, make sure to wire it up correctly and ask for help if you are unsure about anything.

If you are using the same setup, the process is as simple as plugging the Feather M0 and RTC Featherwing board into the Tripler Mini Kit. The positions you plug the boards in does not matter. If you choose to stack the two boards or put them side to side will have the same result. 

## Downloading Your Code

If you followed our Arduino and Loom download guide, you should have all the libraries installed. Open Arduino and open the SD programming file by going to File > Examples > Loom > Logging Platforms > SD.

![SD Pathway in Arduino](https://i.ibb.co/cQmt49D/SDpathway.png)

## Initializing Your Sensors

You will initialize all of your sensors within the config.h file. Assuming you are using the same hardware, you will not need to edit the SD.ino file at all. 

[Picture of initial SD config file]
Your initial SD config file should look like the picture above. What we need to do is initialize all of the sensors we will be using (in our case, it would only be the RTC). 
