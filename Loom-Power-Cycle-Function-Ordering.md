# How to Organize Power Up / Down Functions

Loom’s sleep function, LoomManager::sleep(), used to automate the sleeping process where it would automatically power down all of the modules and power them on when waking. The problem with this is it caused modules to fail to initialize (especially with the use of the Hypnos board) when powering back on. This process is not something that can be universal-- meaning that each program will need it’s own process of powering up modules. This document is meant to help users figure out in which order they need to call functions to successfully power up and down the modules in their own project.

## General Sleep Procedure

The previous sleep function for Loom would first power down the modules, go on standby, and then after receiving an interrupt signal, power up all of the modules. We need to manually write this process in our main code because Loom no longer does this automatically. This would mean you need to gracefully power down the modules before the sleep function, and power up modules after the sleep function and ensure that communication is back up between each module.

## Loom.power_up() and Loom.power_down()
Loom has two functions that automatically powers up and down modules. These functions will iterate through a set module (component) list and power up or down any modules that are being used. These functions should be used to safely power up or down your components in your code. 
## Determining Power Cycle Function Order
### Power Down
This branch of code would come before the sleep function. First, be sure to write an interrupt in order to wake the board back up. This needs to come first before anything gets powered down. For an example, go to the [Hypnos example sleep code](https://github.com/OPEnSLab-OSU/Loom/blob/master/examples/Lab%20Examples/Hypnos_SD_Sleep/Hypnos_SD_Sleep.ino) on Loom. 

In short, you need to set an alarm and ensure that after sleep, the same pin is configured so it "listens" for the interrupt signal again. This is how you would do that:

```
Loom.InterruptManager().RTC_alarm_duration(Timespan(0, 0, 0, 10)); // Sets an alarm to wake up 10 seconds into the future
Loom.InterruptManager().reconnect_interrupt(12); // Ensures that pin 12 listens for the interrupt signal after sleep 
```

To power down your modules, use the function Loom.power_down(). This function iterates through a list of modules and powers down depending on what is available. Note, not every sensor / module is supported through the power_down and power_up functions. To check if your sensor is supported, go to the [Doxygen page](https://openslab-osu.github.io/Loom/html/annotated.html) and check to see if the power_up and power_down is under the listed operations. 
![Finding power up / down functions within Doxygen](https://i.postimg.cc/YCYMMh4R/powerup-down.png)

If your sensor does not have these functions listed on the Doxygen, then it is not supported for sleep in Loom. At this point, you would either need to write your own function to power it down, talk to a Loom developer, or submit an issue on Github. 

The next step is dependent on how you are powering your peripherals. The most common ways is through the Hypnos board or through a relay. 

If you are using the Hypnos board, the next step is to power the Hypnos down. You would do this by pasting the following code:

```
digitalWrite(5, HIGH); //< Disabling all pins before going to sleep.
digitalWrite(6, LOW);
pinMode(23, INPUT);
pinMode(24, INPUT);
pinMode(10, INPUT);
```
Refer to the [Hypnos documentation](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos) for further information or the [example Hypnos code in Loom](https://github.com/OPEnSLab-OSU/Loom/tree/master/examples/Lab%20Examples/Hypnos_SD_Sleep).

If you are using a relay, you have to determine what type of relay you are using. Loom supports the Adafruit non-latching relay. To power down the relay through Loom, you need to set the relay through the function: Loom.Relay().set(). Depending on your setup, you would need to put true or false in the parenthesis after set. Look on the [Doxygen](https://openslab-osu.github.io/Loom/html/annotated.html) for further information.

### Power Up
This branch of code would come after the sleep function. The steps for powering up the modules will be the reverse order of the power down steps. 

The first step for powering up is to power the relay or the Hypnos board. If you are using the Hypnos board, you would paste this piece of code:

```
digitalWrite(5, LOW); //< Enabling all pins after wake up has completed.
digitalWrite(6, HIGH);
pinMode(10, OUTPUT);
pinMode(23, OUTPUT);
pinMode(24, OUTPUT);
```

Again, for further information refer to the [Hypnos board documentation](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos) or the [example Hypnos code in Loom](https://github.com/OPEnSLab-OSU/Loom/tree/master/examples/Lab%20Examples/Hypnos_SD_Sleep). 

Just like powering down, there’s also a convenient function made that powers up the modules automatically: Loom.power_up(). Again, check the [Doxygen](https://openslab-osu.github.io/Loom/html/annotated.html) for your sensor to make sure that Loom supports.
