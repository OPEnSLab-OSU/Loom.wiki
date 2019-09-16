This guide is intended to help users with the typical usage of Loom.

## Table of Contents

- [Setup Arduino](#setup-arduino)
- [Install Loom Library](#install-loom-library)
- [Install the Loom Dependencies](install-the-loom-dependencies)
- [Run an Example](#run-an-example)
- [Update Feather M0 WiFi Firmware](#update-feather-m0-wifi-irmware)
- [Usage](#usage)

## Setup Arduino

If you haven't already, set up Arduino following our [Arduino IDE Setup Guide](https://github.com/OPEnSLab-OSU/Loom/wiki/Arduino-Setup).

## Install Loom Library 

Get the Loom code from here on [GitHub](https://github.com/OPEnSLab-OSU/Loom) (the large green button)

- If you intend to contribute to Loom you will probably want to clone the library
- Otherwises you can just download the zip folder
  - Use the Arduino IDE > Sketch > Include Library > Add .ZIP Library… to add the downloaded library

## **Install the Loom Dependencies**

The Loom dependecies are provided [here](https://github.com/OPEnSLab-OSU/Loom_Auxiliary/tree/master/Dependencies). You may want to download all of the auxiliary files, in which case you can press the green 'Download' on the main page of the [Loom_Auxiliary repository](https://github.com/OPEnSLab-OSU/Loom_Auxiliary).

If you download a zip file of that repository, unzip it and then unzip the files in the dependencies folder. The unzipped folders should be moved to the Arduino libraries folder (follow Arduino's [guide](https://www.arduino.cc/en/guide/libraries) for more details on this process). Alternatively, if you just need the dependencies you can download just a zip of the dependencies [here](https://github.com/OPEnSLab-OSU/Loom_Auxiliary/blob/master/Dependencies/All_Dependencies.zip)

**Mac/Linux**

Either: *(assuming Loom_Auxiliary folder was downloaded to Downloads folder and is unzipped)*

- Find the 'extract_libraries.sh' script from the 'Arduino_and_Loom_Setup' folder from the 'Loom_Auxiliary' download
- Open Terminal
- Drag the script onto the Terminal window
- Press Enter

Or:

- Find the 'Dependencies' folder in the downloaded 'Loom_Auxiliary' folder
- Select all of the zip folders
- Right-click and 'Open With' an installed zip extracting application (like Unarchiver)
- Once all of the zip files have been extracted as folders, drag them all to the folder: `Documents/Arduino/libraries `

**Windows**

- Find the 'Dependencies' folder within the 'Loom_Auxiliary' folder
- Select all of the zip folders
- Right-click and use 7zip or equivalent to extract the folders (use "extract here")
- Once all of the zip files have been extracted as folders, drag them all to the folder: `Documents/Arduino/libraries`

### Restart IDE

Restart Arduino for the libraries to refresh.

### Set your Board Profile to the Feather M0

Select: Tools > Board > **Adafruit Feather M0**

### Turn on Verbose output for Upload

PC:
File > Preferences

MAC:
Arduino > Preferences

**Show Verbose output during**: [check the upload box only]

### Plug in your Feather M0 Board

Connect a USB Micro Cable between your Feather M0 and Computer USB port
PC: 
Select: Tools > Port > **COMx** 
Mac: 
Select: Tools > Port > **Feather M0** 
 
## Run an Example

### Select Board

- Make sure in the Tools > Board menu, that "Adafruit Feather M0" is selected
  - If that board is not present, make sure you followed all the instructions in our [Arduino Setup Guide](https://github.com/OPEnSLab-OSU/Loom/wiki/Arduino-Setup#install-the-arduino-ide)
- Plug in your Feather board and then make sure in the Tools > Port menu that you select the device with "Adafruit Feather M0" in the name

### Compile

Start by compiling on of the Loom examples (File > Examples > Loom >) to ensure that it compiles. If not, review the previous steps.
Start by compiling our Basic Loom examples (File > Examples > Loom > **Basic**) to ensure that it compiles. If not, review the previous steps.
Once the Basic example is open, click checkbox icon "Verify" in top.
It will take several minuets to compile. 
You should get white-color font text readout mentioning a successful compilation and x% memory used.
You may disregard orange-color warning text regarding nRF

## Update Feather M0 WiFi Firmware

If you are using an Adafruit Feather M0 WiFi board, you will want to update the firmware to be able to use SSL  (used for Google Sheets and Spool). To do this:

- Open the `WiFiFirmwareUpdater` example from the File > Examples > Loom menu in the Arduino IDE
- Make sure in the Tools > Board menu, that "Adafruit Feather M0" is selected
- Plug in your Feather board and then make sure in the Tools > Port menu that you select the device with "Adafruit Feather M0" in the name
- Upload the sketch to the board, once uploaded proceed to the next step
- From the Tools menu in the Arduino IDE, select "WiFi101 / WiFiNINA Firmware Updater"
- In the window that opens:
  - Section 1: Select your board from the list
  - Section 2: Select the "WINC1501 Model B (19.6.1) (Arduino/Genuino MKR1000)" from the drop down menu
  - Section: Click the "Update Firmware" button
- Once complete, your WiFi firmware has been updated

## Usage

For details on Loom usage, see our [Quick Start Guide](https://github.com/OPEnSLab-OSU/Loom/wiki#quick-start).
