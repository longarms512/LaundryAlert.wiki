# Laundry Alert Device

**Team Members: Vikram Lokasundaram, Rahul Mone, Connor Latimer, Joshua Lisk**

**Georgia Institute of Technology**

Demonstration: [Demo Link](https://youtube.com/shorts/2j2RQrYYSiw?feature=share)

![IMG_4625](https://user-images.githubusercontent.com/64879103/166083486-8a84205c-ef73-404c-aa7b-879957695e34.jpg)


## Table of Contents

* [Project Idea](https://github.com/longarms512/LaundryMachineSensor/wiki#project-idea)
* [Parts List](https://github.com/longarms512/LaundryMachineSensor/wiki#parts-list)
* [Schematic and Connection Guide](https://github.com/longarms512/LaundryMachineSensor/wiki#schematic-and-connection-guide)
* [Source Code](https://github.com/longarms512/LaundryMachineSensor/wiki#source-code)
* [Future Direction](https://github.com/longarms512/LaundryMachineSensor/wiki#future-direction)

## Project Idea

Washing clothes is a mundane but necessary part of practicing good hygiene. It is often easy to forget that your clothes are in the washer or the dryer, making a crowded situation in a shared laundry room full of machines that are completed, but waiting for the clothes to be removed. 

Our idea aims to solve this problem by making a smart sensor that can be attached to any existing washing machine or dryer and notify the user of the machine when the washer or dryer is complete. The device is primarily controlled by an MBED taking in vibration and motion measurements using an IMU. The device begins on standby mode, waiting to be used. Once the device is "armed" it is constantly checking for motion and if no motion is detected for a certain period of time, it determined that the laundry is done. The MBED then sends a "done" signal to the Raspberry Pi 0 which sends the user an email notifying them their laundry is done. The status of the machine can be seen on the LCD display which shows the current run time, as well as an LED indicator that changes colors based on its current state. 

![FlowDiagram](https://user-images.githubusercontent.com/64879103/166083244-a21d401e-4df5-4ff1-a811-70563065e367.jpg)

Block Diagram

## Parts List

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

## Schematic and Connection Guide

Photo of our device wired together
![IMG_4615](https://user-images.githubusercontent.com/64879103/165650223-caf4adab-e898-465c-8bbe-3a66cc6f1e17.jpg)

The MBed LPC1768 is used to control all the components on the device. Two pushbuttons are used to arm and reset the device when it is ready to use and done respectively. The MBed processes the data from the IMU and outputs the current run time on the LCD and state information to the LCD and LED. Once the MBed has sensed a stop in motion from the IMU, it will send a signal to the Pi Zero signifying it to send a notification to the user via Node-Red. 

**Schematic**
![Wiring Schematic](https://user-images.githubusercontent.com/64879103/166122457-0b85d0f6-26a8-4bf1-a46f-da008e2f88ed.jpg)


| Mbed | Pi Zero | LSM9DS1 | LCD Display | RGB LED | PushButtons |
| :---:| :---:   |  :---:  |    :---:    | :---:   |     :---:   | 
| 5V   |         |         |     VDD     |         |             |
| 3.3v  |        | VDD     |             |         |             |
| GND  |         |  GND    |     GND     |   GND   |             |
| P7  |          |         |             |         |     pb1     |
| P8  |          |         |             |         |      pb2    |
| p9  |          | SDA     |             |         |             |
| p10  |         | SCL     |             |         |             |
| p13  |         |         |       RX    |         |             |
| p14  |         |         |        TX   |         |             |
| p15  |         |         |       Reset |         |             |
| p20  |  P17    |         |             |         |             |
| p21  |         |         |             |   red   |             |
| p22  |         |         |             |   green |             |
| p23  |         |         |             |  blue   |             |

Note: Two exterior 9V power sources were used to power the Mbed and the Rasperry Pi Zero. 


## Source Code

All source code is included in this repository. Run it by importing the repository into the MBed Cloud Compiler. Make sure to include all the libraries.

main.cpp for MBed

`	

    #include "LSM9DS1.h"
	#include "PinDetect.h"
	#include "mbed.h"
	#include "rtos.h"
	#include "uLCD_4DGL.h"

	DigitalOut led1(LED1);
	DigitalOut led2(LED2);
	DigitalOut led3(LED3);
	Serial pc(USBTX, USBRX);
	PinDetect pb1(p7);
	PinDetect pb2(p8);
	LSM9DS1 lol(p9, p10, 0xD6, 0x3C);
	uLCD_4DGL uLCD(p13, p14, p15);
	Thread thread1;
	Thread thread2;
	Thread led_thread;
	PwmOut red(p21); // led out on pin 21 - blue
	PwmOut green(p22); // led out on pin 22 - green
	PwmOut blue(p23); // led out on pin 23 - red

	DigitalOut Email(p20);

	bool still = false;
	bool armed = false;
	int counter = 0;

	int running = 0;
	int fresh = 1;
	time_t rawtime;
	struct tm* timeinfo;
	char buffer[80];
	Mutex lcdmut;


	Mutex led_mutex;

	int state = 0;
	/*
	state 0 = ready to use (no clothes inside)
	state 1 = user input (setting up notification system)
	state 2 = in progress (washing machine running)
	state 3 = clothes done (waiting for user to return)
	*/
	float red_v = 0.0f;
	float green_v = 1.0f;
	float blue_v = 0.0f;

	void pb1_hit_callback(void) {
		armed = true;
		led1 = 1;
		running = 1;
		set_time(0);

		lcdmut.lock();
		red_v = 1.0f;
		green_v = 0.0f;
		blue_v = 0.0f;
		lcdmut.unlock();
	}

	void pb2_hit_callback(void) {
		armed = false;
		still = false;
		led1 = 0;
		led2 = 0;
		counter = 0;
		Email = 0;

		lcdmut.lock();
		running = 0;
		fresh = 0;
		red_v = 0.0f;
		green_v = 1.0f;
		blue_v = 0.0f;
		lcdmut.unlock();
	}

	void checkFinished() {
		while (1) {
			if (armed == true) {
				counter = 0;
				Thread::wait(1000);
				lol.readGyro();
				//pc.printf("X: %d Y:%d\n\r", lol.gx, lol.gy);
				int x = abs(lol.gx);
				int y = abs(lol.gy);
				pc.printf("X: %d Y:%d\n\r", x, y);

				if (x <= 50 && armed == true) { //&& y <= 50
					while (counter < 15) {
						if (x <= 50) {
							pc.printf("still \n\r");
							Thread::wait(1000);
							//still = true;
							counter++;
							pc.printf("Counter: %d \n\r", counter);

							lol.readGyro();
							x = abs(lol.gx);
						}
						if (counter == 15) {
							still = true;
							counter = 16;
						}
						if (x > 50) {
							counter = 16;
							pc.printf("Counter: %d \n\r", counter);
						}
					}
				}

				//lol.readGyro();
	//            x = abs(lol.gx);
	//            y = abs(lol.gy);
	//            pc.printf("X: %d Y:%d\n\r", x, y);

				if (still == true) { //&& x <= 50 ){ //&& y <=50
					led2 = 1;
					still = false;
					armed = false;
					Email = 1;
					pc.printf("email sent \n\r");
					Thread::wait(500);
					Email = 0;
					lcdmut.lock();
					running = 0;
					fresh = 0;
					//set_led_color(1);
					//change_state(1);
					red_v = 0.0f;
					green_v = 0.0f;
					blue_v = 1.0f;
					lcdmut.unlock();


				}
			}
		}
	}
	void lcdupdate() {
		while (1) {
			if (running == 0) {
				lcdmut.lock();
				uLCD.text_string("Waiting    ", 9, 2, FONT_7X8, WHITE);
				uLCD.text_string("              ", 2, 5, FONT_7X8, WHITE);
				uLCD.text_string("                ", 2, 7, FONT_7X8, WHITE);
				if (fresh == 0) {
					uLCD.text_string("Last Wash Took:", 2, 10, FONT_7X8, WHITE);
					uLCD.text_string(buffer, 5, 12, FONT_7X8, WHITE);
				}
				lcdmut.unlock();
				Thread::wait(500);
			}
			else {
				lcdmut.lock();
				uLCD.text_string("Running  ", 9, 2, FONT_7X8, GREEN);
				uLCD.text_string("Washing...", 4, 5, FONT_7X8, BLUE);
				time(&rawtime);
				timeinfo = localtime(&rawtime);
				strftime(buffer, 80, "%H:%M:%S", timeinfo);
				uLCD.text_string(buffer, 5, 7, FONT_7X8, WHITE);
				lcdmut.unlock();
				Thread::wait(200);
			}
		}
	}




	void led_thread_func(void) {

		while (1) {

			//lcdmut.lock();
			red = red_v;
			green = green_v;
			blue = blue_v;
			//lcdmut.lock();

			Thread::wait(1000);

			red = 0;
			green = 0;
			blue = 0;

			Thread::wait(1000);

		}
	}

	int main() {

		lol.begin();
		if (!lol.begin()) {
			pc.printf("Failed to communicate with LSM9DS1.\n");
		}
		lol.calibrate();

		Email = 0;

		pb1.mode(PullUp);
		pb2.mode(PullUp);
		wait(.001);

		pb1.attach_deasserted(&pb1_hit_callback);
		pb2.attach_deasserted(&pb2_hit_callback);

		pb1.setSampleFrequency();
		pb2.setSampleFrequency();
		wait(.001);

		uLCD.text_height(1);
		uLCD.text_width(1);
		wait(0.01);

		uLCD.text_string("Status:", 2, 2, FONT_7X8, WHITE);

		thread1.start(checkFinished);
		thread2.start(lcdupdate);
		led_thread.start(led_thread_func);


	}
`

# Future Direction
The next steps we would take on this project would be to make it more compact and aesthetically pleasing. We would look to put all the components on a single PCB and make an enclosure for the device making it smaller and easier to attach to any machine. We would also look to make one power source for the device rather than the current setup which requires two separate 9V power sources. The final addition we would make to the device would be to make a companion app where you would be able to enter your email for NodeRed, add and manage multiple LaundryAlert devices, and snooze notifications similar to an alarm clock. This would add a mobile user interface, thus simplifying and enhancing the user experience. 

