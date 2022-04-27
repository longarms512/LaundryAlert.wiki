# Laundry Machine Notification Device
**Team Members: Vikram Lokasundaram, Rahul Mone, Connor Latimer, Joshua Lisk**
**Georgia Institute of Technology**

Demonstration:

## Table of Contents
***
* Project Idea
* Parts List
* Schematic and Connection Guide
* Source Code
* Future Direction

## Project Idea
***
Washing clothes is a mundane but necessary part of practicing good hygiene. It is often easy to forget that your clothes are in the washer or the dryer, making a crowded situation in a shared laundry room full of machines that are completed, but waiting for the clothes to be removed. 

Our idea aims to solve this problem by making a smart sensor that can be attached to any existing washing machine or dryer and notify the user of the machine when the washer or dryer is complete. The device is primarily controlled by an MBED taking in vibration and motion measurements using an IMU. The device begins on standby mode, waiting to be used. Once the device is "armed" it is constantly checking for motion and if no motion is detected for a certain period of time, it determined that the laundry is done. The MBED then sends a "done" signal to the Raspberry Pi 0 which sends the user an email notifying them their laundry is done. The status of the machine can be seen on the LCD display which shows the current run time, as well as an LED indicator that changes colors based on its current state. 

## Parts List
***
Electronics:
* [Mbed LPC1768](https://www.sparkfun.com/products/9564)
* [Raspberry Pi Zero](https://www.raspberrypi.com/products/raspberry-pi-zero/)
* [LCD Display: uLCD-144G2](https://www.sparkfun.com/products/11377)
* [IMU - 9DoF Sensor Stick](https://www.sparkfun.com/products/13944)
* [RGB LED](https://www.sparkfun.com/products/105)
* [Pushbuttons (2)](https://www.sparkfun.com/products/9190)
* [Resistors 330ohm (3)](https://www.sparkfun.com/products/14490)

Non-Electronics:
* Washing Machine

## Source Code
***
All source code is included in this repository. Run it by importing the repository into the MBed Cloud Compiler. Make sure to include all the libraries.

main.cpp for MBed

`#include "mbed.h`