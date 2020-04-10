This guide is intended to help users with the typical usage of Loom.

## Table of Contents

- [Setup Arduino](#setup-arduino)
- [Install Loom Library](#install-loom-library)
- [Install the Loom Dependencies](#install-the-loom-dependencies)
- [Run an Example](#run-an-example)
- [Update Feather M0 WiFi Firmware](#update-feather-m0-wifi-irmware)
- [Usage](#usage)

## Setup Arduino

If you haven't already, set up Arduino following our [Arduino IDE Setup Guide](https://github.com/OPEnSLab-OSU/Loom/wiki/Arduino-Setup).

**Warning: Complete this step before proceeding onto the following.**

## Install Loom Library 

Get the Loom code from here on [GitHub](https://github.com/OPEnSLab-OSU/Loom)
- Click the large green button stat says "Clone or Download"
- Select Download Zip if given the option

- (If you intend to contribute to Loom you will probably want to clone the library)

To Install the Library into your Arduino IDE:
- From the Arduino IDE Application, choose: Sketch > Include Library > Add .ZIP Library… to add the downloaded library

<img src="https://i.ibb.co/DwYT939/6.png" alt="6" border="0"></a>

## **Install the Loom Dependencies**
The Loom Library makes use of several other support libraries for functionality. You will need to download this Zip folder and place the unziped library folders into your **Arduino / libraries** folder on your computer.

**Quick Method:**
- Download a zip of the dependencies [here](https://github.com/OPEnSLab-OSU/Loom_Auxiliary/blob/master/Dependencies/All_Dependencies.zip).
- drag all the library folders into the folder: `Documents/Arduino/libraries`
  - Note: copying does not always seem to work while dragging the folders does

<img src="https://i.ibb.co/qF7ZsPW/5.png" alt="5" border="0"></a>

### Restart IDE

Close and reopen Arduino for the libraries to refresh.

**Slower Method:**
- Press the green "Clone or Download" button on the main page of the [Loom_Auxiliary repository](https://github.com/OPEnSLab-OSU/Loom_Auxiliary).
- Select Download Zip if given the option

If you download a zip file of that repository, unzip it and then unzip the files in the dependencies folder. The unzipped folders should be moved to the Arduino libraries folder (follow Arduino's [guide](https://www.arduino.cc/en/guide/libraries) for more details on this process). Alternatively, if you just need the dependencies you can download just a zip of the dependencies [here](https://github.com/OPEnSLab-OSU/Loom_Auxiliary/blob/master/Dependencies/All_Dependencies.zip).

**Mac**

Either: *(assuming Loom_Auxiliary folder was downloaded to the Downloads folder and is unzipped)*

- Find the "extract_libraries.sh" script from the "Arduino_and_Loom_Setup" folder from the "Loom_Auxiliary" download
- Open Terminal
- Drag the script onto the Terminal window
- Press Enter

Or:

- Find the "Dependencies" folder in the downloaded "Loom_Auxiliary" folder
- Select all of the zip folders
- Right-click and "Open With" an installed zip extracting application (like Unarchiver)
- Once all of the zip files have been extracted as folders, drag them all to the folder: `Documents/Arduino/libraries `

**Windows/Linux**

- Find the "Dependencies" folder within the "Loom_Auxiliary" folder
- Unzip the "All_Dependencies.zip" file and go into the "All_Dependencies" folder
- Select all of the zip folders
- Right-click and use 7zip or equivalent to extract the folders (use "extract here")
  - Alternatively, you can highlight the "All_Dependencies" folder and click "Extract all" on the top bar

![Extracting Dependencies](https://i.postimg.cc/fRfD2MMR/extract-dependencies.jpg)

- Once all of the zip files have been extracted as folders, drag them all to the folder: `Documents/Arduino/libraries`
  - Note: copying does not always seem to work while dragging the folders does

<img src="https://i.ibb.co/qF7ZsPW/5.png" alt="5" border="0"></a>

### Restart IDE

Close and reopen Arduino for the libraries to refresh.

### Notes / Troubleshooting

If you are having issues compiling, make sure you extracted the libraries correctly:

- None of the library folders should contain a folder of the same name. If so (which can often be identified when compiling if Arduino reports that the library is missing), move the contents of the nested folder into the outer folder of the same name, and delete the now empty folder. 
- You should not end up with a folder named "All_Dependencies" in the Arduino/libraries folder. You want all of the individual library folders to be present in Arduino/libraries.

If you already had Arduino and some libraries installed, it is possible that you have some of the Loom dependencies already, and if they were named slightly differently (e.g. `<library-name>-master` and `<library_name>` ) the new library will not have replaced the old one. If this happens, delete the older version of the library (unless you were specifically modifying said library, in which case, delete the new copy)

## Run an Example

### Select Board

- Make sure in the Tools > Board menu, that "Adafruit Feather M0" is selected
  - If that board is not present, make sure you followed all the instructions in our [Arduino Setup Guide](https://github.com/OPEnSLab-OSU/Loom/wiki/Arduino-Setup#install-the-arduino-ide)
- Plug in your Feather board and then make sure in the Tools > Port menu that you select the device with "Adafruit Feather M0" in the name

### Compile

- Start by compiling our Basic Loom examples (File > Examples > Loom > **Basic**) to ensure that it compiles. If not, review the previous steps.
  - Once the Basic example is open, click the checkbox icon "Verify" in the top. (This may take several minutes to compile, this is to be expected) 
  - You should get white-color font text readout mentioning a successful compilation and x% memory used.
![Successful compilation message](https://i.ibb.co/kS8jFbj/Arduino.png)
  - *Note: may disregard orange-color warning text regarding nRF*

## Update Feather M0 WiFi Firmware

If you are using an [**Adafruit Feather M0 WiFi**](https://github.com/OPEnSLab-OSU/Loom/wiki/Using-Loom-with-Google-Sheets) board (this step is not relevant to non-WiFi Feathers), you will want to update the firmware to be able to use SSL  (used for Google Sheets and Spool). To do this:

- Open the `WiFiFirmwareUpdater` example from the File > Examples > Loom menu in the Arduino IDE
- Make sure in the Tools > Board menu, that "Adafruit Feather M0" is selected
- Plug in your Feather board and then make sure in the Tools > Port menu that you select the device with "Adafruit Feather M0" in the name
- Upload the sketch to the board, once uploaded proceed to the next step
- From the Tools menu in the Arduino IDE, select "WiFi101 / WiFiNINA Firmware Updater"
- In the window that opens:
  - Section 1: Select your board from the list
  - Section 2: Select the "WINC1501 Model B (19.6.1) (Arduino/Genuino MKR1000)" from the drop-down menu
  - Section: Click the "Update Firmware" button
- Once complete, your WiFi firmware has been updated

## Usage

For details on Loom usage, see our [Quick Start Guide](https://github.com/OPEnSLab-OSU/Loom/wiki/Quick-Start).
