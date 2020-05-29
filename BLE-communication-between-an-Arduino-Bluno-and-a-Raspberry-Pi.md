# Wiki: BLE communication between an Arduino Bluno and a Raspberry Pi

The measurements and time can be sent from the Arduino Bluno through Bluetooth Low Energy and can be received by the Raspberry Pi 3 B+. The first device plays the peripheral role, the second one plays the central role. This part indicates how to make these two devices communicate via BLE.

### Material needed

* Computer with Linux OS
* Arduino IDE on your computer
* 1 Arduino Bluno (DFRobot Bluno = Uno + BLE integrated module)
* 1 USB-micro USB cable which ALLOWS data transmission
* 1 Raspberry Pi 3B+ (or maybe another model with a BLE integrated/additional module), working on a Linux Kernel* 1 Micro-SD card for the Raspberry Pi
* 1 Power supply for the Raspberry Pi (cable, battery, etc.)

> This wiki assumes you have already read the **Measurements with Arduino Bluno** wiki section.

#### Table of contents

- [1. Configure the Arduino Bluno ](#1-prepare-the-arduino-bluno)
- [2. Configure the Raspberry Pi](#2-upload-the-code-through-arduino-ide)
- [3. Transmit data through BLE](#3-calibrating-the-probes)
- [4. Precautions](#4-precautions)

## 1. Configure the Arduino Bluno 

Some settings need to be made on the Arduino Bluno, to make it act as a *peripheral* (equivalent to a server) during the BLE transmission. 

0. Open your Arduino IDE application.
1. Open the *WaterMonitor.ino* file in *WaterMonitor* folder. Copy and paste the *bluetooth sending debugging* code among those proposed at the end of the WaterMonitor.ino file into the main loop. Be sure to paste it inside the *if(millis()-updateTime > XXXX)* condition.
2. Connect the Arduino Bluno Board with the USB-micro USB cable to your computer. On the IDE, select Arduino Uno in Tools > Board. The IDE may set automatically the port in Tools > Port, otherwise select the correct port. When connected, the red LED of the Arduino Bluno should be on (PWR).
3. Click on the *Verify* button, and if successful on the *Upload* button (icons just below File/Edit/Sketch in the upper left corner). 
4. Open the *Serial Monitor* (icon in the upper right corner), set the baud rate to 115200, select the "*No line ending*" option, enter "+++" in the command bar and click on send. A "*You enter AT mode*" message should appear.

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/bluetooth/AT_mode_enter.png" width="500" height="200"></p>

5. From now and for the next steps, select the "Both NL & CR" option. You are now able to change the main settings of the Arduino Bluno. All commands for AT mode are available at this link https://wiki.dfrobot.com/Bluno_SKU_DFR0267#Bluno_Basic_Demo. To know the MAC address of your device, since it is essential for BLE transmission, enter the command "AT+MAC=?" in the command bar to directly ask it to the Arduino. In my case, the MAC address is C8:DF:84:24:27:F6.

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/bluetooth/MAC_address.png" width="500" height="200"></p>

6. Enter the following commands in the command bar to set up correctly the Arduino as a BLE *peripheral*:
* AT+FSM=FSM_TRANS_USB_COM_BLE (to set a BLE transparent transmission)
* AT+ROLE=ROLE_PERIPHERAL (to set the Arduino as a BLE peripheral device)
* AT+MIN_INTERVAL=10 (to change the minimum connection interval, here adapted for PC and Android)
* AT+MAX_INTERVAL=10 (to change the maximum connection interval, here adapted for PC and Android)
* AT+UART=115200 (to set the baud rate of UART, 115200 is recommended for BLE transmissions)
* AT+SETTING=DEFPERIPHERAL (to set the last settings)   

It is preferable to check if each order has been correctly processed with the commands (to enter separately): AT+FSM=?, AT+ROLE=?, AT+MIN_INTERVAL=?, AT+MAX_INTERVAL=?, AT+UART=?, AT+SETTING=?.   
    
7. Exit AT mode with the "AT+EXIT" command.   
8. Check if your Arduino Bluno is recognized by other devices. By enabling the Bluetooth on a phone or a computer, the Arduino Bluno should be detected with its MAC address or its identifier *Bluno*. The Arduino is now ready to send data through BLE.   

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/bluetooth/bluetooth_manager.png" width="300" height="220"></p>
 

## 2. Configure the Raspberry Pi

The Raspberry Pi must be configurated to allow BLE connections. Normally, like computers, it automatically acts as a *central* device.

### Install BlueZ and bluepy libraries

The ***adafruit*** website already offers a very clear tutorial on how to install the Linux library BlueZ at this link:   https://learn.adafruit.com/install-bluez-on-the-raspberry-pi/installation. To summarize it :  
1. Download source
2. Install dependencies
```
$ sudo apt-get update
$ sudo apt-get install -y libusb-dev libdbus-1-dev libglib2.0-devlibudev-dev libical-dev libreadline-dev
```
3. Compile and install BlueZ
4. Set up BlueZ service
```
$ sudo systemctl start bluetooth
$ systemctl status bluetooth
$ sudo systemctl stop bluetooth
```
5. Enable Bluetooth Low Energy features
  * Edit /lib/systemd/system/bluetooth.service to enable experimental features
  * Restart BlueZ service
6. If the Raspberry is correctly configured, the command *systemctl status bluetooth* should give:

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/bluetooth/raspberry_bluetoth_status.png" width="600" height="200"></p>

> In addition, installing *blueman* application may help for quick checks in graphical mode. 

To install and check the bluepy library on the Raspberry Pi:

1. Install dependencies : 
```
$ sudo apt-get install python-pip libglib2.0-dev        //python2.7
 or 
$ sudo apt-get install python-pip3 libglib2.0-dev       //python3.6
```
2. Install bluepy from the package : 
```
$ sudo pip install bluepy                               //python2.7
or 
$ sudo pip3 install bluepy                              //python3.6
```

### MAC address and the first use of bluepy

If the MAC address of the Arduino Bluno is unknown, try to detect it with *hcitool* command: 
```
$ sudo hcitool lescan
```
Once the MAC address is known, switch to "/usr/local/lib/python2.7/dist-packages/bluepy" "/usr/local/lib/python3.6/dist-packages/bluepy" (or at least the directory where your python packages are stored), and enter : 
```
$ python btle.py <MAC-address>                          //python2.7
or 
$ python3 btle.py <MAC-address>                         //python3.6
```

The output should be : 
<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/bluetooth/bluno_ble_architecture.png" width="700" height="500"></p>

The below picture is the BLE architecture of the Arduino Bluno! The Raspberry Pi is now ready for the BLE transmission, and we have all the information to make the two devices communicate.  

## 3. Transmit data through BLE
## 4. Precautions