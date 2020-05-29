# Wiki: BLE communication between an Arduino Bluno and a Raspberry Pi

The measurements and time can be sent from the Arduino Bluno through Bluetooth Low Energy and can be received by the Raspberry Pi 3 B+. The first device plays the peripheral role, the second one plays the central role. This part indicates how to make these two devices communicate via BLE.

### Material needed

* Arduino IDE on your computer
* 1 Arduino Bluno (DFRobot Bluno = Uno + BLE integrated module)
* 1 USB-micro USB cable which ALLOWS data transmission
* 1 Raspberry Pi 3B+ (or maybe another model with a BLE integrated/additional module)
* 1 Micro-SD card
* 1 Power supply for the Raspberry Pi (cable, battery, etc.)

> This wiki assumes you have already read the **Measurements with Arduino Bluno** wiki section.

#### Table of contents

- [1. Configure the Arduino Bluno ](#1-prepare-the-arduino-bluno)
- [2. Configure the Raspberry Pi](#2-upload-the-code-through-arduino-ide)
- [3. Transmit data through BLE](#3-calibrating-the-probes)
- [4. Precautions](#4-precautions)

## 1. Configure the Arduino Bluno 

The Arduino Bluno needs to act as a *peripheral* (equivalent to a server) during the BLE transmission. 

0. Open your Arduino IDE application.
1. Open the WaterMonitor.ino file in WaterMonitor folder.
2. Connect the Arduino Bluno Board with the USB-micro USB cable to your computer. On the IDE, select Arduino Uno in Tools > Board. The IDE may set automatically the port in Tools > Port, otherwise select the correct port. When connected, the red LED of the Arduino Bluno should be on (PWR).
3. Open the Serial Monitor (icon in the upper right corner), set the baud rate to 115200, select the "No line ending" option, enter "+++" in the command bar and click on send. A message "You enter AT mode" should appear.

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/bluetooth/AT_mode_enter.png" width="600" height="200"></p>

4. From now and for the next steps, select the "Both NL & CR" option. You are now able to change the main settings of the Arduino Bluno. All commands for AT mode are available at this link https://wiki.dfrobot.com/Bluno_SKU_DFR0267#Bluno_Basic_Demo. As we need the MAC address of this device later, enter the command "AT+MAC=?" in the command bar to directly ask the Arduino. In my case, the MAC address is : C8:DF:84:24:27:F6.

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/bluetooth/MAC_address.png" width="600" height="200"></p>

## 2. Configure the Raspberry Pi
## 3. Transmit data through BLE
## 4. Precautions

