# Frequently Asked Questions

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

#### The sensor I want is in Loom but it doesn't report X piece of data. How do I get that?

#### How do I contribute to Loom?

# Troubleshooting

#### Why is Loom so slow to compile? Is there any way to make it faster?

#### I keep getting duplicate library errors. Help!

#### My loom configuration won't run! What's wrong with it?

#### I'm using an RTC and getting bad readings. What's going wrong?