# Frequently Asked Questions

## Table of Contents

- [How do I install Loom?](#How-do-I-install-Loom?)
- [I found a bug! What do I do?](#I-found-a-bug!-What-do-I-do?)
- [How do I create a GitHub issue?](#How-do-I-create-a-GitHub-issue?)
- [How do I connect my Loom device to the internet?](#How-do-I-connect-my-Loom-device-to-the-internet?)
- [How do I add a new sensor to Loom?](#How-do-I-add-a-new-sensor-to-Loom?)
- [How do I contribute to Loom?](#How-do-I-contribute-to-Loom?)
- [Why is Loom so slow to compile? Is there any way to make it faster?](#Why-is-Loom-so-slow-to-compile?-Is-there-any-way-to-make-it-faster?)
- [I keep getting duplicate library errors. Help!](#I-keep-getting-duplicate-library-errors.-Help!)
- [My Loom configuration won't run! What's wrong with it?](#My-Loom-configuration-won't-run!-What's-wrong-with-it?)
- [I'm using an RTC and getting bad readings. What's going wrong?](#I'm-using-an-RTC-and-getting-bad-readings.-What's-going-wrong?)
- [The sensor I want is in Loom but is not recording data properly. How do I fix that?](#The-sensor-I-want-is-in-Loom-but-is-not-recording-data-properly.-How-do-I-fix-that?)

## General

#### How do I install Loom?
- If you do not have the program to run (A.K.A. the IDE), check out the [Arduino Setup](https://github.com/OPEnSLab-OSU/Loom/wiki/Arduino-Setup)
- If you have Arduino Setup, check out [Loom Installation Guide](https://github.com/OPEnSLab-OSU/Loom/wiki/Loom-Installation)

#### I found a bug! What do I do?
- You should create a GitHub issue documenting the bug so that we can fix it as quickly as possible!

#### How do I create a GitHub issue?
- First, go to [Issues](https://github.com/OPEnSLab-OSU/Loom/issues)
- Then, click the green box that says New Issue.
- Click on Get Started for the following issue you have or click Open a blank issue below Project Specialization if the given prompts are not you want.  

## Internet

#### How do I connect my Loom device to the internet?

There are currently three internet platforms available in Loom to choose from ([GitHub Location of Internet Plats](https://github.com/OPEnSLab-OSU/Loom/tree/master/src/InternetPlats)). The three options currently include Ethernet, Wifi, and LTE Cellular.

- Ethernet

The hardware support for Ethernet can be found [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support#ethernet). The Ethernet wing should simply stack on top of the Feather M0 you are using, or a custom PCB can be used. Once these two are connected, the last thing to handle is the configuration file. Ethernet will need two parameters, a MAC address, which you should be able to get this from your organization and an IP address, you can use [192,168,0,1] if you don't have reason to change it. [Google Sheets Ethernet](https://github.com/OPEnSLab-OSU/Loom/tree/develop/examples/Publishing%20Platforms/GoogleSheetsEthernet) is a good starting example to understand how the configuration file should be set up for Ethernet.

- Wifi

The hardware support for Wifi can be found [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support#wifi). Since the Wifi is built into the Feather M0, the only thing to handle is the configuration file. Wifi will need two parameters, the Wifi host network name, this should simply be the network you are connected to. If the network you are connected to has a password, that will also need to be provided. If not, simply enter in “” instead to indicate no password is needed. [Google Sheets Wifi](https://github.com/OPEnSLab-OSU/Loom/tree/develop/examples/Publishing%20Platforms/GoogleSheetsWiFi)  is a good starting example to understand how the configuration file should be set up for Wifi.

- LTE

The hardware support for LTE Cellular can be found [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support#cellular). The LTE is the most complicated internet connection Loom offers. A custom PCB and wiring diagram are also in the works right now to simplify things, so check back here to see updates. If using the custom PCB, you will also need to use the Hypnos board, but all the connections will be wired, or a breakout on the PCB can be used.

If you are not using the PCB and wiring things yourself, it requires six connections with the Feather being used (SparkFun LTE Shield->Feather M0): Rx->Tx, Tx->Rx, Vio->3v, GND->GND, either a micro-USB connection for the power supply or 5v->USB and 5->A5 (A5 was chosen for continuity reasons, if A5 is already in use, any of the A1-A5 pins on the feather should suffice, they will need to be noted in the config.h when constructing the LTE Internet Platform).

Once the setup is complete, LTE will need four parameters, the Access Point Name (APN), this should the network you bought your nano sim card from, most likely to be Hologram, so simply put “hologram”. The next is the GPRS username and password, if you have one of these, they will be provided by the provider of your nano sim card, if you don’t have to worry about these, simply enter in “” for both to indicate you don’t have a GPRS username or password. The last is the power pin, this should A5 if following the guidelines above, but if you have to change the pin you are using, make sure you enter that here. Otherwise, simply just enter “A5”. [Google Sheets LTE](https://github.com/OPEnSLab-OSU/Loom/tree/master/examples/Publishing%20Platforms/GoogleSheetsLTE) good starting example to understand how the configuration file should be set up for LTE Cellular.

- After you have set up your hardware, the easiest way to publish your information to the Internet is to use Google Sheets, and a tutorial on how to can be found [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Using-Loom-with-Google-Sheets). Other possible uses currently include Max publishing and NTP synchronization for the RTC, which currently do not include their own tutorials.

## Extending Loom Functionality

#### How do I add a new sensor to Loom?

First, you can check [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support) if Loom is supporting the sensor you want to implement into your project. If your sensor is supporting by Loom, then check out [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Configuration-Setup) to add the sensor into your project by using the configuration file. 

If you are adding a new sensor that is not part of Loom, then you can check out [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Contributing-to-Loom) to find what sensor type you want to add and start writing the code for it. In that link, there is a tutorial on how to start working on the code to integrate the sensor. There are four types of sensors that are supported by Loom: I2C, SPI, SDI-12, and Serial. If you know that the sensor you want to integrate into Loom is one of those types, then follow the link that was provided earlier. At the same time, I would recommend reading “How do I contribute to Loom?” question. However, if the sensor type is not implemented to Loom, then I recommend doing a GitHub Issue for adding a new feature that one of the staff members will be working on it.

#### How do I contribute to Loom?

Loom has a tutorial that provides the detailed steps for contributing to Loom found [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Contributing-to-Loom).  The premise is you should create a branch or fork to allow yourself to work in and follow the templates and functions provided by the Loom team so that whatever you are contributing follows the structure of Loom and will fit in with no issues. If you are not creating a module and are trying to fix any bugs, still please make sure that you create a branch or fork and follow the structure already defined, and once completed make a merge request for the Loom team to look over. Loom is currently going through a refactor, so this may be subject to change so please come back to these pages for updates.

# Troubleshooting

#### Why is Loom so slow to compile? Is there any way to make it faster?

Unfortunately, there are not many things users can do to reduce compile times by a significant amount. Loom is currently going under a refactor and compile times will reduce as a result of it, so please check for updates to Loom to know when compile times have been reduced.

#### I keep getting duplicate library errors. Help!

The easiest way to remove this error is by removing and reinstalling Loom. 

The process of removing the Loom will be the following. 
1. Go to Documents/Arduino/libraries 
1. Remove everything that is inside that folder. 

Then go back to the installation guide for Loom and reinstall it again. 

If you are getting the same issue over and over, then please send a GitHub Issue about your problem and a Loom Staff member will be in touch with you. 

#### My Loom configuration won't run! What's wrong with it?

Loom offers a tutorial on how to understand the configuration file found [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Configuration) and a tutorial on how to set up your configuration file found [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Configuration-Setup). We recommend that you check out both of these links. But if you don’t have any experience with JSON objects, the first tutorial will help you understand better how to format the file. If you are unsure if your configuration file is set up properly with your project, the second tutorial will help you with that.

Converting the configuration file into a normal JSON using online services and then using an online validator to check your formatting may help you debug your configuration file if you have persistent issues. Using this link [here](https://www.freeformatter.com/java-dotnet-escape.html) will remove the backslashes on your file, which then you can paste that output into this link [here](http://www.unit-conversion.info/texttools/replace-text/) to replace the single quotes with double quotes(‘ and “). This output can then be pasted into [this formatting tool](https://jsonformatter.org) to detect any errors.

#### I'm using an RTC and getting bad readings. What's going wrong?

There are many factors that could give false information about RTC, which include both the hardware and software setup that you have. Please send a GitHub Issue about your problem. In that issue, please say what module/RTC you are using(DS3231 or PCF8532), what sensors you are using, what internet connection you are using (Ethernet, Wifi, LTE, or none), and what logging platform you are using(SD or OLED). 

#### The sensor I want is in Loom but is not recording data properly. How do I fix that?

Many factors can contribute to this type of issue including incorrect wiring, software, or a bad sensor. While there are general procedures you can take to find out if any of these issues are causing the problem, it is recommended that you post a GitHub issue about your program. Instructions on posting a GitHub issue can be found [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Frequently-Asked-Questions#how-do-i-create-a-github-issue)