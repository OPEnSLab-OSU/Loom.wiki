## Table of Contents

- [Install the Arduino IDE](#install-the-arduino-ide)
- [Select Board](#select-board)
- [Optional Configuration](#optional-configuration)
- [Loom Setup](#loom-setup)

## Before You Start
Before you start installing Arduino IDE and Loom, you need the following material to set up completely. 

- Micro USB Cable that is not just for Power up usage
- Adafruit Feather M0 Board
- Solid Internet Connections


## Quick Setup

If you are using a Mac, we have an (in development) install script to speed up this process by installing Loom, Loom's dependencies, Arduino cores, and relevant board profiles. 

You can execute the script by running the following command in Terminal:

```
curl -fsSL https://raw.githubusercontent.com/OPEnSLab-OSU/Loom/master/setup/setup.sh | sh
```

Once it completes, you can install the [Arduino IDE](https://www.arduino.cc/en/main/software).

## Install the Arduino IDE

- Download and install the latest version of the [Arduino IDE](https://www.arduino.cc/en/Main/Software)

- NOTE: If installing on Windows, download the Windows Installer
 
- NOTE: If installing on Linux, see the official [Linux install guide](https://www.arduino.cc/en/Guide/Linux) 

- **Start the IDE and navigate to File->Preferences (Windows/Linux), Arduino->Preferences (MacOS/OSX)**
  - Find "Additional Boards Manager URLs" dialog box and copy/paste the following url: 

    `https://adafruit.github.io/arduino-board-index/package_adafruit_index.json`

<img src="https://i.ibb.co/fFmYt4r/1.png" alt="1" border="0"></a>
  - Click OK, close and reopen the IDE  

- Install M0 board support for Arduino (32-bits ARM Cortex-M0+) SAMD Board and Adafruit SAMD Board:
    
  - Open the Board Manager by navigating to Tools->Board->'Boards Manager' 
  - Install Arduino SAMD Boards Support (version 1.6.11 or later), by typing **Arduino SAMD** in the top search bar. Click install on the entry named "Arduino SAMD Boards (32-bits ARM Cortex-M0+)"

<img src="https://i.ibb.co/qNB36fs/2.png" alt="2" border="0"></a>

  - Install Adafruit SAMD Package to add board file definitions. Type **Adafruit SAMD** or **feather** in the top search bar. Click install on the entry named "Adafruit SAMD Boards". (**IMPORTANT:** Make sure the version is **1.5.7**, otherwise, the files may not initialize correctly) The description of the package should mention support for feather M0

<img src="https://i.ibb.co/6NMg8Qg/3.png" alt="3" border="0"></a>
     
   - Close the board's manager, close and reopen the IDE
     
   - Install drivers if on Windows 7
   - For more detailed instructions, go to [Adafruit's IDE Setup](https://learn.adafruit.com/adafruit-feather-m0-basic-proto/setup) page

## Select Board

### Set your Board Profile to the Feather M0

Navigate to Tools->Board, the Adafruit Feather M0 boards should be listed, select Adafruit Feather M0

### Turn on Verbose output for Upload

**PC**: File > Preferences

**Mac**: Arduino > Preferences

**Show Verbose output during**: [check the upload box only]

![Showing verbose output during upload box checked](https://i.ibb.co/g3vPQCZ/verbose-Output.png)

### Plug in your Feather M0 Board

Connect a USB Micro Cable between your Feather M0 and computer USB port, then select your device via:

**PC**: Select: Tools > Port > **COMx** 

**Mac**: Select: Tools > Port > **Feather M0** 

## Optional Configuration

#### **Using an External Editor**

The Arduino IDE editor is a bit limited, so if you want to use a different editor to modify your code, open the Arduino IDE preferences and check the 'Use External Editor' checkbox. This puts a blue tint over the code and prevents it from being edited in the IDE. Instead, open up your preferred editor to modify your code - anytime you save in that editor, the code in the IDE should update.

**Note –** you will probably still need to use the IDE to compile and upload your code to the devices (unless your external editor is an IDE that can do this)

## Loom Setup

To setup Loom, see our [Loom Installation Guide](https://github.com/OPEnSLab-OSU/Loom/wiki/Loom-Installation).
