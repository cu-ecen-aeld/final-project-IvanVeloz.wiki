# Overview
The Aircon Cloudifier converts a regular window air conditioning unit into a smart air conditioner with remote control via MQTT messages. This can be later integrated into a smart home hub such as Home Assistant.

Such a device of this type does not exist for window air conditioners (ACs), however some exist in the market for mini-split air conditioner systems. These devices work by simulating the remote control of the AC unit. The author believes the reason why it is limited to mini-split ACs is implementation complexity and market size.

## Motivation
The motivation for the author is primarily personal, and is about reducing e-waste. These window units have very low resale value in developed economies and are usually thrown away, sometimes in a functional state. The author does not want to contribute to this problem. 

However, there is possibly a niche market for a commercial product with this functionality. The author has noticed that, on older American cities such as New York and Philadelphia, older luxury residential, office and institutional buildings are often not retrofitted with central AC. The tenants install window ACs instead. 

On these mid- and high-rise buildings, the AC units are installed on the top part of the window as to not block the view. They need custom brackets to be fitted to the window by a professional installer. The author believes the installation in these cases is often more expensive than the AC unit being installed. Thus, there exists a strong economic incentive to keep the existing AC units.

## Hardware overview
### Reasoning
To understand the reasons behind the hardware, some context is needed on how the remote control works on window units versus mini-split units. On a mini-split system, the remote control typically has an LCD screen and an microcontroller unit (MCU). The MCU is responsible for storing the configuration of the system (i.e. temperature set point, fan speed, etc.). When the user pushes a button, the MCU inside the remote updates the state and sends the entire state to the AC unit. This makes mini-splits very easy to control, as there is no need to know the current state of the AC unit to control it. One can simply overwrite it

On the other hand, window units have simple remotes with no LCD screen. When a button is pressed, the remote sends that event to the AC unit. The AC unit's MCU keeps the state, not the remote's MCU. It is impossible for the remote to know the state of the air conditioner. The only way to know the state of the air conditioner is visual, by looking at its control panel. This makes it more complicated to automate.

For the window AC unit used in this project, the control panel looks like the image below. 

![Photo of the window AC unit's control panel. At the top, a two digit 7-segment display with green digits on a black background. Below it, three buttons, labeled "FAN", "MODE", and "DELAY". Below them, three columns of LEDs corresponding to the buttons. The column for fan is labeled "AUTO", "HIGH", "MED", "LOW". The column for mode is labeled "COOL", "FAN", "ECO". The column for delay is labeled "ON", "OFF". Below them, a row of buttons, labeled "-", "FILTER", "+". Below them, an LED. Below it, a power button.](https://github.com/cu-ecen-aeld/final-project-IvanVeloz/blob/main/docs/AC-control-panel.jpeg?raw=true)


### Diagram
![Block diagram of the system. Shows a Raspberry Pi Zero 2 W at the center. To the right, an infrared LED is attached to the Pi. To the right of the LED, an air conditioner unit is shown. Connected to the Pi at the left are an infrared camera module and a humidity and temperature sensor. The sensor is a stretch goal. A cloud at the top is captioned "MQTT broker", and is connected with arrows to the Pi.](https://github.com/cu-ecen-aeld/final-project-IvanVeloz/blob/main/docs/System-block-diagram.png?raw=true)

### Description
A Raspberry Pi Zero 2 W is at the center of the project. This single board computer is the target device for the project. The main input to this computer is a camera module.

To obtain the state of the window AC unit, we opted for a camera module and machine vision. The camera module is pointed at the AC unit's control panel. Image correction is performed, and then optical character recognition is performed on the AC's temperature display. The brightness is checked on the LEDs to determine if they are on or not. This information is then stored in the device.

The single board computer controls the infrared LED with its GPIO. It was determined that the original remote uses NEC encoding modulated over a 36 or 38kHz carrier (the exact value could not be determined due to lacking the appropriate equipment, but either were found to work). The carrier modulation is being performed by the Raspberry Pi itself. A MOSFET was required to drive the amount of current needed for the LED.

As a stretch goal, adding a DH11 temperature and relative humidity sensor is desired.

# Target Build System
Yocto was selected for its better handling of dependencies and for its `meta-raspberrypi` layer which can be configured to include the drivers that will be required.

# Hardware Platform
The hardware platform to be used is a Raspberry Pi Zero 2 W. For Yocto, this means adding the following layers
* `meta-raspberrypi`
* `meta-openembedded`

At a minimum, it will require the following drivers:
* `lirc`, part of the [LIRC project](https://lirc.org) (Linux Infrared Remote Control).
* `pi-gpio`, part of the [Raspberry Pi board support package](https://github.com/agherzan/meta-raspberrypi).
* `libcamera`, part of the [Raspberry Pi board support package](https://github.com/agherzan/meta-raspberrypi).

The hardware was sourced by myself. Care was taken to make sure most of it was available locally or with fast delivery, and that is the author's recommendation for academic projects.

# Open Source Projects Used
We will use open source libraries to shorten development time, namely:
* `lirc-client` library, part of the [LIRC project](https://lirc.org), for infrared communication in C.
* `opencv2`, part of the [OpenCV project](https://docs.opencv.org/4.x/d1/dfb/intro.html), for machine vision C and/or C++.
* `mosquitto` of [Mosquitto](https://mosquitto.org), by the Eclipse Foundation, for MQTT communication in C.
* `pigpiod` of [pigpio](https://abyz.me.uk/rpi/pigpio/), for GPIO control in C, rootless, through a daemon.
* "[Raspberry Pi Zero W Case w/Camera](https://www.thingiverse.com/thing:2300226)", by Steve Thone, for the project's enclosure.
* "[Raspberry Pi Zero W Case w/Camera rear panel with header cutout](https://www.thingiverse.com/thing:3349432)", by Alex Baruth, for the enclosure's backplate, providing access for the project's prototype circuit board.
* [Libcamera-OpenCV-RPi-Bullseye-64OS](https://github.com/Qengineering/Libcamera-OpenCV-RPi-Bullseye-64OS), By Qengineering, for a GStreamer code snippet during Raspberry Pi OS testing.

# Previously Discussed Content
We previously discussed how to set up a Yocto layer, installing Yocto packages, using `menuconfig`, Linux and POSIX APIs such as `pthread` and file handling.

# New Content
New content includes the use of the external libraries for this project (LIRC, OpenCV and pigpio), and the customization of in-tree kernel drivers.

# Shared Material
The author will leverage their previous semester coursework, specifically the Yocto assignments.
The following resources were used as a reference for this project:
* [Reading an IR Remote on a Raspberry Pi with LIRC](https://shallowsky.com/blog/hardware/raspberry-pi-ir-remote.html), by ShallowSky.
* [How to Control the GPIO on a Raspberry Pi with an IR Remote](https://ozzmaker.com/how-to-control-the-gpio-on-a-raspberry-pi-with-an-ir-remote/)
* [`pigpio_git.bb`](https://gist.github.com/dir-ableton/7ad9045e242165a9e4707c84e6df754b)
*[How to work with Python applications and modules in Yocto Project](https://hub.mender.io/t/how-to-work-with-python-applications-and-modules-in-yocto-project/1135)

# Source Code Organization

Yocto Repository will be hosted at [ac-cloudifier-yocto](https://github.com/IvanVeloz/ac-cloudifier-yocto).
Application code will be hosted in a repository at [ac-cloudifier](https://github.com/IvanVeloz/ac-cloudifier).
Proof of concept code (to be run in Raspbian) will be hosted in a repository at [ac-cloudifier-demos](https://github.com/IvanVeloz/ac-cloudifier-demos).

The function of the gadget is going to be divided between three programs, all hosted on the [ac-cloudifier](https://github.com/IvanVeloz/ac-cloudifier) repo:
`acc-control` does the communication and logic for the gadget, including taking to the MQTT server, indicating status to the user via the LEDs, and transmitting infrared commands.
`acc-machvis` will be exclusively dedicated to getting the air conditioner status from the camera image.
`acc-vid` records video from the camera. It is a very basic wrapper around Raspberry Pi Foundation's `libcamera-apps`.
These `acc-control` and `acc-machvis` programs communicate via an UDP socket on port 64000. `acc-vid.sh` streams a raw H.264 stream on an UDP socket as well. Both use the a loopback address. 

This modularity and IP communication has been invaluable in development and troubleshooting, because an application can be debugged on the development machine while the rest runs on the target hardware.


An exhaustive list of the repositories is shown below:
* [cu-ecen-aeld/final-project-IvanVeloz](https://github.com/cu-ecen-aeld/final-project-IvanVeloz) contains the Wiki.
* [IvanVeloz/ac-cloudifier-prj](https://github.com/IvanVeloz/ac-cloudifier-prj) contains the project board.
* [IvanVeloz/ac-cloudifier](https://github.com/IvanVeloz/ac-cloudifier) contains the application code. It targets Raspbian and/or the project's Yocto build.
* [IvanVeloz/ac-cloudifier-yocto](https://github.com/IvanVeloz/ac-cloudifier-yocto) contains the Yocto build.
* [IvanVeloz/ac-cloudifier-demo](https://github.com/IvanVeloz/ac-cloudifier-demo) contains code snippets to demonstrate the drivers and hardware work. It targets Raspbian and/or the project's Yocto build.

# Team Members
This is a one person project.

# Schedule Page
See the schedule page [here](https://github.com/users/IvanVeloz/projects/1/views/1).
