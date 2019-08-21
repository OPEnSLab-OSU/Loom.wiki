## Table of Contents

- [Install the Arduino IDE](#install-the-arduino-ide)
- [Install the Loom Dependencies](install-the-loom-dependencies)
- [Optional Configuration](#optional-configuration)

## Install the Arduino IDE

- Get and install the [Arduino IDE](https://www.arduino.cc/en/Main/Software)
- Follow Adafruit's [instructions](https://learn.adafruit.com/adafruit-feather-m0-basic-proto/overview) on how to:
  - Add the Adafruit boards index (i.e. https://adafruit.github.io/arduino-board-index/package_adafruit_index.json)
  - Install M0 board support
    - Arduino SAMD Boards (32-bits ARM Cortex-M0+)
    - Adafruit SAMD Boards
  - Install drivers if on Windows 7

## **Install the Loom Dependencies**

The Loom dependecies are provided [here](https://github.com/OPEnSLab-OSU/Loom_Auxiliary/tree/master/Dependencies)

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

### Install Loom

Loom can be downloaded [here](https://github.com/OPEnSLab-OSU/Loom). (it is downloaded separately from the other dependencies as it is updated more regularly)

## **Optional Configuration**

#### **Using an External Editor**

The Arduino IDE editor is a bit limited, so if you want to use a different editor to modify your code, open the Arduino IDE preferences and check the 'Use External Editor' checkbox. This puts a blue tint over the code, and prevents it from being edited in the IDE. Instead, open up your preferred editor to modify your code - anytime you save in that editor, the code in the IDE should update.

**Note –** you will probably still need to use the IDE to compile and upload your code to the devices (unless your external editor is an IDE that can do this)