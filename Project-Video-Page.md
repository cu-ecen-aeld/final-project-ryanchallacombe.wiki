# Overview
This page provide's an overview of Ryan Challacombe's contribution to the AESD Final Project. Note that this was a single person project.

# Video Outline
Link to final project demonstration video: [demo video](https://drive.google.com/file/d/1i1NCKoHk2Dnc4KO0IOymcpdn3Jqdwu_k/view?usp=sharing)

The video demonstrates:

- Setup of the Pico (server) on the dryer and Raspberry Pi (client)
- Shows SSH into Raspberry Pi and viewing syslog messages from the client application
- Shows receipt of a text when the dryer starts and stops

# Challenges
My most difficult challenge when implementing this project were:

## Challenge 1
The system uses a bash script which sends a request to a Textbelt server. Textbelt is the service that will send the text message. The application code forks + executes this script when appropriate. It was a challenge to figure out where to locate this script on the embedded system while still being able to test on my VM. I used a -D compiler flag in the Makefile which allows me to set the value of a macro in the client application source code. I discovered that Buildroot will overwrite the compiler flags by default. So I ended up using a flag in the Makefile for native compilation, and using the default macro definition in the source code as the file location on the embedded system. 
## Challenge 2
During initial integration testing with the dryer, EMI from dryer stopping caused Pico to disconnect. The solution was to use a short cable with battery power to isolate it from noisy power lines. 
## Challenge 3
I setup NTP on the Raspberry Pi so the timestamp on the text message would be correct. Also, I wanted to set a static IP address for the RPI so that I could easily SSH into it. NTP worked with DHCP network configuration but not with a static IP configuration.  With a static IP config, I discovered that I could ping IP addresses, but not URLs. It turned out that I hadn’t given the system a Domain Name Server in the WPA supplicant file for the static IP coniguration. This was a simple change once this was discovered. 

# Lessons Learned
The most important topics I learned from this project were:

## Lesson 1: Value of early integration testing
I defined a protocol between the server and client, but it wasn’t until I tested the two together with the dryer that I discovered a few gotcha’s: 1) the EMI issue referenced above and 2) the need to handle short duration motions (i.e. opening / closing the dryer door, getting clothes out, etc.) without triggering a notification. #2 was fixed with a simple 'debounce' section in code, i.e. if the pico data indicates a state change, the client doesn't immediately register that as a change. It will check several times and have to get several matching results prior to officially triggering a state change and sending a corresponding text message. 

## Lesson 2: Value of a good system function definition
I wasted some time trying to get a setup where an interrupt on the pico would send an interrupt to the client. This could be implemented, but after laying out the protocol between the server and client, it made more sense to simply have the Raspberry Pi poll the pico for data. 
