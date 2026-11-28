Welcome to the final-project-ryanchallacombe wiki!

# Overview
The project is motivated by a cheap laundry dryer that I have that doesn't have an alarm to sound when the cycle is complete. I've wanted to add a vibration sensor and notification scheme to this for a while. This project seems like a good opportunity. This system can be thought of in broad terms as a vibration detection and notification system. I will focus first broadly on getting the core functions of the system working. The system will also be integrated with the dryer. 

The project will use a Sensor Subassembly which can be mounted to an item for which the user wishes to sense vibration (e.g. a dryer). The Sensor Subassembly will consist of a Raspberry Pi Pico W (RP2040 microcontroller with Cypress CYW43 WiFi chip) interfaced with a LIS3DH 3-axis accelerometer Adafruit breakout module. The devices interact over I2C. It can have a GPIO interrupt feature for when motion is detected, which may be used. 

The Raspberry Pi 4 (RPI4) will be used as a client for the Pico, and they will interface over WiFi. The RPI4 will run a custom client application to interface with the Pico. The system will make use of the [Textbelt](https://textbelt.com/) API to send text messages over a cellular network to the system owner's mobile device to notify them of an event, e.g. vibration detected, vibration stopped, sensor subassembly status, etc. 

![alt](https://github.com/ryanchallacombe/ecea5307-final-project/blob/main/project_diagram.png)

# Target Build System
The system will be built with Buildroot.

# Hardware Platform
* Raspberry Pi 4B
* Raspberry Pi Pico W

# Open Source Projects Used
## RPI4
* The project will leverage python [TCP application code](https://github.com/raspberrypi/pico-examples/tree/master/pico_w/wifi/python_test_tcp) examples during initial testing, but a custom TCP client application will be written in C for the deployed hardware. 
* [readline.c](https://man7.org/tlpi/code/online/dist/sockets/read_line.c.html) by Michael Kerrisk

## Pico W
The project will leverage example code for the Pico and Pico W:
* [TCP server](https://github.com/raspberrypi/pico-examples/tree/master/pico_w/wifi/tcp_server)
* [LIS3DH driver](https://github.com/raspberrypi/pico-examples/tree/master/i2c/lis3dh_i2c)

# Previously Discussed Content
* The aesdsocket sever code will be referenced heavily as the client code is developed
* Use of execv() and fork()

# New Content
* Building an image for the RPI4
* Development of a client application to run on the RPI4
* Use of the Pico board and I2C sensor. Development of a server application for the Pico

# Shared Material
This project will be done by myself.

# Source Code Organization
Buildroot or Yocto Repository will be hosted [here](https://github.com/cu-ecen-aeld/final-project-ryanchallacombe)

RPI4 and Pico application code will be hosted [here](https://github.com/ryanchallacombe/ecea5307-final-project)

# Group Overview
N/A

## Team project members:
N/A

# Schedule Page
[Schedule Page](https://github.com/cu-ecen-aeld/final-project-ryanchallacombe/wiki/Schedule-Page)

[Link to Project Schedule View](https://github.com/users/ryanchallacombe/projects/1/views/1)

