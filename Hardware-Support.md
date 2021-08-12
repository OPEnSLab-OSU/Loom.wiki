This readme lists the hardware currently supported by Loom, providing a brief description and links to relevant resources for each component

## Table of Contents

- [Processors](#processors)
- [Telecommunication Capabilities](#telecommunication-capabilities)
- [Internet Capabilities](#internet-capabilities)
- [Data Logging](#data-logging)
- [Sensors](#sensors)
- [Actuators](#actuators)
- [Other](#other)

## Processors

### Adafruit Feather M0

**Resources**: [Adafruit M0 Documentation](https://learn.adafruit.com/adafruit-feather-m0-basic-proto/overview) | [ATSAMD21 Datasheet](https://cdn-shop.adafruit.com/product-files/2772/atmel-42181-sam-d21_datasheet.pdf)

## Telecommunication Capabilities 

### LoRa

**Resources:** [Adafruit Feather M0 LoRa Product Page](https://www.adafruit.com/product/3178)

**Dependencies:** [RadioHead](https://github.com/adafruit/RadioHead)

**Features:**

- Send messages up to 2 km line-of-sight.
- LoRa devices can be addressed with any value between 0 and 255.
- Can send messages of length up to 251 bytes.

### nRF

**Resources:**

**Dependencies:** [RF24](https://github.com/nRF24/RF24) | [RF24Network](https://github.com/nRF24/RF24Network)

The libraries for nRF support ([RF24](https://github.com/nRF24/RF24) and [RF24Network](https://github.com/nRF24/RF24Network)) need to be the optimized forks, not the defaults provided the Arduino library manager. 

### Bluetooth

**Resources:** [Adafruit Feather M0 Bluefruit Product Page](https://www.adafruit.com/product/2995)

**Dependencies:** [Adafruit_BluefruitLE_nRF51](https://github.com/adafruit/Adafruit_BluefruitLE_nRF51)
## Internet Capabilities

### WiFi

**Resources:** [Adafruit Feather M0 WiFi Product Page](https://www.adafruit.com/product/3010)

**Dependencies:** [WiFi201](https://github.com/OPEnSLab-OSU/WiFi201)

**Features:**

- Works in Access Point mode as well as WPA-protected client mode

### Ethernet

**Resources:** [Adafruit Ethernet Featherwing Product Page](https://www.adafruit.com/product/3201)

**Dependencies:** [EthernetLarge](https://github.com/OPEnSLab-OSU/EthernetLarge)

### Cellular

**Resources:** [SparkFun LTE CAT Shield - SARA-R4 Product Page](https://www.sparkfun.com/products/14997)

**Dependencies:** [TinyGSM](https://github.com/vshymanskyy/TinyGSM) | [AdruinoHttpClient](https://github.com/arduino-libraries/ArduinoHttpClient)

**Features:**
- The antenna has a gain of 3.8dBi around 1.7GHz to 2.7GHz

**Additional Notes:**
- Requires either to be plugged in with micro-USB or use a 5V power supply
- Requires separate 3.3V connection to communicate with the circuit board
- Uses a UART communication protocol
- To automatically turn on within Loom, Pin 5 on the shield needs to be connected to digital write to drive high and low. Otherwise, the Power Button on the shield needs to be pressed after plugged into the power supply to turn the shield on


## Data Logging

### Hypnos Board

**Resources:** [SD Card](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support#sd-card) | [DS3231 RTC](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support#ds3231-rtc) | [Hypnos GitHub](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos)

**Dependencies:** [SD](https://github.com/arduino-libraries/SD) | [OPEnS_RTC](https://github.com/OPEnSLab-OSU/OPEnS_RTC)

**Technical Details:**

- In-house OPEnS PCB specialized for data logging, time keeping, and power switching
- SD card module for data logging
- DS3231 RTC for time keeping
- Power switching functionality through onboard MOSFETs

### SD Card

**Resources:** [Adafruit Featherwing Product Page](https://www.adafruit.com/product/2922) | [Adafruit Breakout Product Page](https://www.adafruit.com/product/254)

**Dependencies:** [SD](https://github.com/arduino-libraries/SD)

**Note:** There is a pin conflict between the Adafruit SD modules and [Adafruit Ethernet Featherwing](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support#ethernet). Using both at the same time will result in one of the two modules not working

### OLED Display

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/2900) | [Adafruit Breakout Product Page](https://www.adafruit.com/product/931)

**Dependencies:**

### DS3231 RTC

**Resources:** [Adafruit DS3231 Precision RTC FeatherWing Product Page](https://www.adafruit.com/product/3028)

**Dependencies:** [OPEnS_RTC](https://github.com/OPEnSLab-OSU/OPEnS_RTC)

### Adalogger + PCF8523 RTC

**Resources:**  [Adafruit Adalogger Featherwing Product Page](https://www.adafruit.com/product/2922)

**Dependencies:** [OPEnS_RTC](https://github.com/OPEnSLab-OSU/OPEnS_RTC)

**Note:** There is a pin conflict between the Adafruit SD modules and [Adafruit Ethernet Featherwing](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support#ethernet). Using both at the same time will result in one of the two modules not working

### Adafruit Feather M0 Adalogger

**Resources:** [Adafruit Feather M0 Adalogger Product Page](https://www.adafruit.com/product/2796)

**Dependencies:** [SD](https://github.com/arduino-libraries/SD)

**Note:** There is a pin conflict between the Adafruit SD modules and [Adafruit Ethernet Featherwing](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support#ethernet). Using both at the same time will result in one of the two modules not working

## Sensors

### I2C Sensors

**Note: The [DS3231](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support#ds3231-rtc) and [MPU6050 accelerometer](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support#mpu6050-accelerometer--gyroscope) have conflicting I2C addresses as they both share 0x68. The DS3231 address can not be changed, so when using both of these modules together, the DS3231 needs to be set to 0x68 and the MPU6050 should be set to 0x69.**

------

### ADS1115 16-bit ADC

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/1085) | [Adafruit Datasheet](https://cdn-shop.adafruit.com/datasheets/ads1115.pdf)

**Dependencies:** [Adafruit ADS1X15](https://github.com/adafruit/Adafruit_ADS1X15)

**Technical Details**

- 16 bit resolution
- Sample rate of 8 to 860 samples/second
- Power supply: 2.0V to 5.5V
- Low current consumption: 150uA
- 4 pin selectable I2C address
- 4 single ended inputs | 2 differential inputs

### AS7262 Spectral Sensor (visible)

**Resources:** [SparkFun Product Page](https://www.sparkfun.com/products/14347) | [AS7262 Datasheet](https://cdn.sparkfun.com/assets/f/b/c/c/f/AS7262.pdf) |[GitHub](https://github.com/sparkfun/Qwiic_Spectral_Sensor_AS726X)

**Dependencies:** [SparkFun AS726X](https://github.com/sparkfun/Qwiic_Spectral_Sensor_AS726X/tree/master/Libraries/Arduino)

**Technical Details**

- 6 visible channels: 450nm, 500nm, 550nm, 570nm, 600nm and 650nm, each with 40nm FWHM
- Visible filter set realized by silicon interference filters
- 16-bit ADC with digital access
- Programmable LED drivers
- 2.7V to 3.6V with I2C interface
- 2x Qwiic connectors

### AS7263 Spectral Sensor (near infrared)

**Resources:** [SparkFun Product Page](https://www.sparkfun.com/products/14351) | [AS7263 Datasheet](https://cdn.sparkfun.com/assets/1/b/7/3/b/AS7263.pdf) | [GitHub](https://github.com/sparkfun/Qwiic_Spectral_Sensor_AS726X)

**Dependencies:** [SparkFun_AS726X](https://github.com/sparkfun/Qwiic_Spectral_Sensor_AS726X/tree/master/Libraries/Arduino)

**Technical Details**

- 6 near-IR channels: 610nm, 680nm, 730nm, 760nm, 810nm and 860nm, each with 20nm FWHM
- NIR filter set realized by silicon interference filters
- 16-bit ADC with digital access
- Programmable LED drivers
- 2.7V to 3.6V with I2C interface
- 2x Qwiic connectors

### AS7265X Spectral Sensor Triad (visible, near infrared, ultraviolet)

**Resources:** [SparkFun Product Page](https://www.sparkfun.com/products/15050) | [AS7265x Datasheet](https://cdn.sparkfun.com/assets/c/2/9/0/a/AS7265x_Datasheet.pdf)

**Dependencies:** [SparkFun_AS7265x](https://github.com/sparkfun/SparkFun_AS7265x_Arduino_Library)

**Technical Details**

- Selectable interface: I2C or Serial (115200bps)
- 18 frequencies of light sensing from 410nm to 940nm
- 28.6 nW/cm2 per count
- Accuracy of +/-12%
- Integrated 405nm UV, 5700k White, and 875nm IR LEDs
- Software control over each illumination LED as well as current control
- Optional external bulb or illumination control
- Programmed with latest firmware from AMS

### FXAS21002 3-Axis Gyroscope

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/3463) | [FXAS21002 Datasheet](https://cdn-learn.adafruit.com/assets/assets/000/040/671/original/FXAS21002.pdf?1491475056)

**Dependencies:** [Adafruit_FXAS21002C](https://github.com/adafruit/Adafruit_FXAS21002C) | [Adafruit_AHRS](https://github.com/adafruit/Adafruit_AHRS) |  [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor)

**Technical Details**

- 2-3.6V Supply
- ±250/500/1000/2000°/s configurable range
- Output Data Rates (ODR) from 12.5 to 800 Hz
- 16-bit digital output resolution
- 192 bytes FIFO buffer (32 X/Y/Z samples)
- I2C 7-bit address 0x20, 0x21 

**Additional Notes**

- Contained in the same sensor with FXOS8700

### FXOS8700 3-Axis Accelerometer/Magnetometer

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/3463) | [FXOS8700 Datasheet](https://cdn-learn.adafruit.com/assets/assets/000/043/458/original/FXOS8700CQ.pdf?1499125614)

**Dependencies:** [Adafruit_FXOS8700](https://github.com/adafruit/Adafruit_FXOS8700) | [Adafruit_AHRS](https://github.com/adafruit/Adafruit_AHRS) | [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor)

**Technical Details**

- 2-3.6V Supply
- ±2 g/±4 g/±8 g adjustable acceleration range
- ±1200 µT magnetic sensor range
- Output data rates (ODR) from 1.563 Hz to 800 Hz
- 14-bit ADC resolution for acceleration measurements
- 16-bit ADC resolution for magnetic measurements
- I2C 7-bit address 0x1C, 0x1D, 0x1E, 0x1F 

**Additional Notes**

- Contained in the same sensor with FXAS21002

### HX711 Load Cell Amplifier

**Resources:** [SparkFun Product Page](https://www.sparkfun.com/products/13879) | [HX711 Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/ForceFlex/hx711_english.pdf)

**Dependencies:** [HX711](https://github.com/bogde/HX711)

**Technical Details**

- Operation Voltage: 2.7V–5V
- Operation Current: < 1.5mA
- Selectable 10SPS or 80SPS output data rate
- Simultaneous 50 and 60Hz supply rejection

### LIS3DH Accelerometer

**Resources:** [SparkFun Product Page](https://www.sparkfun.com/products/13963) | [LIS3DH Datasheet](https://cdn.sparkfun.com/assets/b/c/1/3/a/CD00274221.pdf) | [GitHub](https://github.com/sparkfun/LIS3DH_Breakout)

**Dependencies:** [SparkFunLIS3DH](https://github.com/sparkfun/SparkFun_LIS3DH_Arduino_Library)

**Technical Details**

- 1.7V–3.6V
- Three Modes:
  - Power-Down
  - Normal
  - Low-Power
- ±2g/±4g/±8g/±16g Dynamically Selectable Fullscale
- 10bit, 32-Level FIFO
- 6D/4D Orientation
- Free-fall Detection
- Motion Detection
- Embedded Temperature Sensor

### MB1232 Sonar

**Resources:** [MaxBoti Product Page](https://www.maxbotix.com/Ultrasonic_Sensors/MB1232.htm) | [MB1232 Datahsheet](https://www.maxbotix.com/documents/I2CXL-MaxSonar-EZ_Datasheet.pdf)

**Dependencies:** None

**Technical Details**

- Operates from 3.0-5.5V
- Range: 0-625cm
- Resolution of 1 cm
- Up to 40Hz reading rate
- 42kHz Ultrasonic sensor measures distance to objects
- I2C 7-bit address 0x70

**Additional Notes**

- Same address as multiplexer (0x70)
- **Multiplexer must use another address if being used with this sensor**

### MMA8451 Triple-Axis Accelerometer

**Resources:** [Adafruit MMA8451 Accelerometer Breakout Product Page](https://www.adafruit.com/product/2019) | [Adafruit Product Page](https://cdn-shop.adafruit.com/datasheets/MMA8451Q-1.pdf)

**Dependencies:** [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor) | [Adafruit_MMA8451_Library](https://github.com/adafruit/Adafruit_MMA8451_Library)

**Technical Details**

- ±2/4/8g
- 14 bit

### MPU6050 Accelerometer / Gyroscope

**Resources:** [Amazon Product Page](https://www.amazon.com/MPU-6050-MPU6050-Accelerometer-Gyroscope-Converter/dp/B008BOPN40/ref=asc_df_B008BOPN40/?tag=hyprod-20&linkCode=df0&hvadid=309773039951&hvpos=1o2&hvnetw=g&hvrand=3728702383655605371&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=1024429&hvtargid=pla-366166873147&psc=1) | [MPU6050 Datasheet](https://store.invensense.com/datasheets/invensense/MPU-6050_DataSheet_V3%204.pdf)

**Dependencies:** [MPU6050](https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050)

**Technical Details**

- Use the chip: MPU-6050
- Power supply :3-5v (internal low dropout regulator)
- Communication modes: standard IIC communications protocol
- Chip built-in 16bit AD converter, 16-bit data output
- Gyroscope range: ± 250 500 1000 2000 ° / s

### MS5803 Atmospheric Pressure / Temperature Sensor 

**Resources:** [Digi-Key Product Page](https://www.digikey.com/product-detail/en/te-connectivity-measurement-specialties/MS580302BA01-00/223-1624-5-ND/5277629) | [MS5803-02BA Datasheet](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=MS5803-02BA&DocType=Data+Sheet&DocLang=English)

**Dependencies:** [MS5803_02](https://github.com/millerlp/MS5803_02)

**Technical Details**

- High resolution module, 20cm 
- Fast conversion down to 1 ms 
- Low power, 1 μA (standby < 0.15 μA) 
- Integrated digital pressure sensor (24 bit ΔΣ ADC) 
- Supply voltage 1.8 to 3.6 V 
- Operating range: 300 to 1100 mbar, -40 to +85 °C 
- Extended Pressure Range: 10 to 2000mbar 
- I2C and SPI interface (Mode 0, 3) 
- No external components (Internal oscillator) 
- Excellent long term stability 
- Hermetically sealable for outdoor devices 

**Additional Notes**

- Does not come with PCB / breakout

### SHT31-D Temperature / Humidity

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/2857) | [SHT3x-DIS Datasheet](https://cdn-shop.adafruit.com/product-files/2857/Sensirion_Humidity_SHT3x_Datasheet_digital-767294.pdf)

**Dependencies:** [Adafruit_SHT31](https://github.com/adafruit/Adafruit_SHT31)

**Technical Details**

- 2.4-5.5V Supply
- Temperature: -10-125 °C ±0.3°C 
- Relative Humidity:0-100% ±2%
- I2C 7-bit address 0x44, 0x45 

**Additional Notes**

- Has a heater function to remove condensation

### STEMMA Soil Sensor

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/4026) | [Adafruit Datasheet](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-stemma-soil-sensor-i2c-capacitive-moisture-sensor.pdf?timestamp=1594150809)

**Dependencies:** [Adafruit Seesaw Library](https://github.com/adafruit/seesaw)

**Technical Details**

- 3V to 5V rating
- 2 I2C addresses: 0x36 and 0x39

### TMP007 Contact-less Infrared Thermopile Sensor 

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/2023)

**Dependencies:** [Adafruit_TMP007_Library](https://github.com/adafruit/Adafruit_TMP007_Library)

### TSL2561 Luminosity Sensor

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/439) | [TSL2561 Datasheet](https://cdn-shop.adafruit.com/datasheets/TSL2561.pdf)

**Dependencies:** [Adafruit_TSL2561_U](https://github.com/adafruit/Adafruit_TSL2561) | [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor)

**Technical Details**

- Approximates Human eye Response 
- Precisely Measures Illuminance in Diverse Lighting Conditions
- Temperature range: -30 to 80 *C
- Dynamic range (Lux): 0.1 to 40,000 Lux
- Voltage range: 2.7-3.6V
- Interface: I2C
- This board/chip uses I2C 7-bit addresses 0x39, 0x29, 0x49, selectable with jumpers

### TSL2591 Light Sensor

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/1980) | [TSL2591 Datasheet](http://www.adafruit.com/datasheets/TSL25911_Datasheet_EN_v1.pdf)

**Dependencies:** [Adafruit_TSL2591](https://github.com/adafruit/Adafruit_TSL2591_Library) | [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor)

**Technical Details**

- Approximates Human eye Response
- Extremely wide dynamic range 1 to 600,000,000 Counts
- Lux Range: 188 uLux sensitivity, up to 88,000 Lux input measurements.
- Temperature range: -30 to 80 C
- Voltage range: 3.3-5V into onboard regulator
- I2C 7-bit address 0x29 

**Additional Notes**

- Settable gain depending on light conditions
- Settable integration time for collecting light 

### ZX Distance and Gesture Sensor

**Resources:** [SparkFun Product Page](https://www.sparkfun.com/products/13162) | [Sparkfun ZX Datasheet](https://cdn.sparkfun.com/assets/learn_tutorials/3/4/5/XYZ_Interactive_Technologies_-_ZX_SparkFun_Sensor_Datasheet.pdf)

**Dependencies:** [ZX_Sensor](https://github.com/sparkfun/SparkFun_ZX_Distance_and_Gesture_Sensor_Arduino_Library/archive/master.zip)

**Technical Details**

- 2-3.6V Supply
- I2C 7-bit address 0x10, 0x11

**Additional Notes**

- Can only use either the gesture function or the read function but can't use both at the same time
- Has UART capabilities

### SPI Sensors

------

### MAX31855 Thermocouple Amplifier

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/269) | [Adafruit Datasheet](https://cdn-shop.adafruit.com/datasheets/MAX31855.pdf)

**Dependencies:** [Adafruit-MAX31855-library](https://github.com/adafruit/Adafruit-MAX31855-library)

- Works with any K type thermocouple
- Will not work with any other kind of thermocouple other than K type
- **-200°C to +1350°C output in 0.25 degree increments** - note that K thermocouples have about ±2°C to ±6°C accuracy
- Internal temperature reading
- 3.3 to 5v power supply and logic level compliant!
- SPI data output requires any 3 digital I/O pins.

### MAX31856 Universal Thermocouple Amplifier

Loom currently supports operation of the Adafruit MAX31856 Universal
Thermocouple Amplifier in both K-type thermocouple operation and generic voltage
operation.  K-type thermocouple operation allows the user to directly measure
temperatures, when the amplifier is used in conjunction with a K-type thermocouple,
and the generic voltage operation allows the user to measure the voltage across any
thermocouple attached to the amplifier.

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/3263) | [Adafruit Datasheet](https://cdn-learn.adafruit.com/assets/assets/000/035/948/original/MAX31856.pdf)

**Dependencies:** [Adafruit MAX31856](https://github.com/adafruit/Adafruit_MAX31856)

**IMPORTANT NOTE:** The Adafruit thermocouple library has been modified to include functionality
to read the thermocouple voltage directly.  The modified library can be found
[here](https://github.com/OPEnSLab-OSU/InternetOfAg/blob/master/Dependencies/Adafruit_MAX31856.zip).

### SDI-12 Sensors

------

The following SDI-12 sensors are currently supported by Loom:

- Decagon GS3
- [Decagon 5TM Datasheet](http://www.ictinternational.com/content/uploads/2014/03/5TM-Integrators-Guide.pdf)

#### SDI-12 Dependencies

- [Enable Interrupt](https://github.com/GreyGnome/EnableInterrupt)
- [SDI-12 Functionality](https://github.com/EnviroDIY/Arduino-SDI-12)

#### Supported SDI-12 Pins

The following pins are available for use with SDI-12 sensors:

- **Feather M0:** 10, 11, A0, A1, A3, A4, A5

Additional pins may be operational, but they have not been verified.

### Serial Sensors

------

### K30 CO2 Sensor

**Resources:** [CO2Meter Product Page](https://www.co2meter.com/products/k-30-co2-sensor-module?variant=8463942) | [CO2 Datasheet](http://co2meters.com/Documentation/Datasheets/DS_SE_0118_CM_0024_Revised9%20(1).pdf)

**Dependencies:** [Wiring_Private](https://github.com/esp8266/Arduino/blob/master/cores/esp8266/wiring_private.h)

**Technical Details**

- Can be customized in many ways to measure CO2
- CO2 range: 0 to 100,000 ppm
- Voltage range: 5.5-14V maximum, but 5 - 9v is preferred range
- Serial Sensor UART 7-bit address 0xFE, 0X44, 0X00, 0X08, 0X02, 0X9F, 0X25

**Additional Notes**

For Hardware setup on MO board, these are the following pins to be connected:

- **Feather MO:** 11 to RxD, 12 to TxD, USB to G+, and GND to G0

The sensor needs to warm up about 6 minutes to get accurate data value. Please let it warm up first.  

## Actuators

The following Actuators are currently supported by Project Loom:

### Servos (8-Channel PWM or Servo FeatherWing)

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/2928) | [PCA9685 Datasheet](https://cdn-shop.adafruit.com/datasheets/PCA9685.pdf)

**Dependencies:** [Adafruit_PWMServorDriver](https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library)

**Technical Details**

- There's an I2C-controlled PWM driver with a built in clock. That means that, unlike the TLC5940 family, you do not need to continuously send it signal tying up your microcontroller, its completely free running!
- It is 5V compliant, which means you can control it from a 3.3V Feather and still safely drive up to 6V outputs (this is good for when you want to control white or blue LEDs with 3.4+ forward voltages)
- 6 address select pins so you can stack up to 62 of these on a single i2c bus, a total of 992 outputs - that's a lot of servos or LEDs
- Adjustable frequency PWM up to about 1.6 KHz
- 12-bit resolution for each output - for servos, that means about 4us resolution at 60Hz update rate
- Configurable push-pull or open-drain output

**Possible Servos**

- [Adafruit micro servo](https://www.adafruit.com/product/169)

### Stepper Motors (DC Motor + Stepper FeatherWing)

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/2927) | [TB6612FNG Datasheet](https://cdn-shop.adafruit.com/datasheets/TB6612FNG_datasheet_en_20121101.pdf)

**Dependencies:** [Adafruit_PWMServorDriver](https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library) | [Adafruit MotorShield](https://github.com/adafruit/Adafruit_Motor_Shield_V2_Library)

**Technical Details**

- 4 full H-Bridges: the TB6612 chipset provides **1.2A per bridge** with thermal shutdown protection, internal kickback protection diodes. Can run motors on 4.5VDC to 13.5VDC.
- **Up to 4 bi-directional DC** motors with individual 12-bit speed selection (so, about 0.02% resolution)
- **Up to 2 stepper motors** (unipolar or bipolar) with single coil, double coil, interleaved or micro-stepping.
- Motors automatically disabled on power-up
- Big 3.5mm terminal block connectors to easily hook up wires (18-26AWG) and power
- Polarity protected 2-pin terminal block and jumper to connect external power, for separate logic/motor supplies
- Completely stackable design: 5 address-select jumper pads means up to 32 stackable wings: that's 64 steppers or 128 DC motors! What on earth could you do with that many steppers? I have no idea but if you come up with something send us a photo because that would be a pretty glorious project.
- Download the easy-to-use Arduino software library, check out the examples and you're ready to go!

**Possible Stepper Motors**

- [Adafruit stepper motor](https://www.adafruit.com/product/324)

### Relay

**Resources:** [Adafruit Product Page](https://www.adafruit.com/product/3191) | [G5LE Datasheet](https://cdn-shop.adafruit.com/product-files/3191/G5LE-14-DC3-Omron-datasheet-10841140.pdf)

**Dependencies:** None

**Technical Details**

- Latching
- Switch up to 10A of resistive-load current at 120VAC, 5A at 240VAC.

### Neopixel

**Resources:** [Adafruit Page](https://www.adafruit.com/category/168)

**Dependencies:** [Adafruit Neopixel](https://github.com/adafruit/Adafruit_NeoPixel)

Tri-color LEDs

## Other

### TCA9548A Multiplexer

**Product Page:** [Adafruit](https://www.adafruit.com/product/2717) | [TCA9548A Datasheet](http://www.adafruit.com/datasheets/tca9548a.pdf)

**Dependencies:** None

**Technical Details**

- 1.8V - 5V Supply
- Use up to 8 multiplexer simultaneously
- Use up to 64 I2C sensors with the same address (8 per multiplexer)
- I2C 7-bit address 0x70, 0x71, 0x72, 0x73, 0x74, 0x75, 0x76, 0x77 

**Additional Notes**

- Address can be changed by using solder bridges on the back of the board
- **Initial Multiplexer address (0x70) conflicts with MB1232**
