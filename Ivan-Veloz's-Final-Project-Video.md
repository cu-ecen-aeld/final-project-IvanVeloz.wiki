# Overview
This page provide's an overview of Ivan Veloz's contribution to the AESD Final Project.

# Video Outline
[Watch on YouTube (full length)](https://youtu.be/l99r3zwORk8)

[Watch on YouTube (overview and demo only)](https://youtu.be/n60SO7nwQfw)

The video demonstrates:
* Remotely changing air conditioner configuration, via MQTT messages
  - Turning on, waiting for response, then changing the rest of the AC configuration.
  - Simple change of temperature.
  - Simple change of mode.
  - Turning off.
* Physical hardware 
  - Issuing IR commands.
  - Turning on a red LED to tell the user it can't see the panel.
* Desktop remote control
* Logs produced by the project (on laptop screen)
  - Target platform's `syslog` messages (top left).
  - `top` process view on the target platform (top right). 
  - MQTT server topics, `ac-cloudifier-cmd` (mid left) and `ac-cloudifier` (mid right) topics.
  - MQTT server logs (bottom)

# Challenges
The most difficult challenges in this project were:
* Reliably detecting the Aruco markers used for the machine vision algorithm. The original camera was not good enough, as it was lacking resolution and dynamic range.
* Getting a combination of working camera, working camera drivers, working encoding, and working OpenCV backend, and having the same setup for Yocto and Raspberry Pi OS.
  - As of this publication, the Raspberry Pi Foundation is migrating from V4L2 to libcamera. There isn't a long-term supported version of `meta-raspberrypi` which provides libcamera, so the project had to be migrated to the Nanbield version of Yocto. This was in the middle of development and was not simple.
* Lack of a OTA mechanism that is simple to set up. It would have saved a lot of time running back and forth, but the options I researched were too robust and secure, requiring a lot of setup. I could not find something simple to spin up on a development machine.

# Lessons learned
The most important topics I learned from this project were:
* Writing Yocto recipes that...
  - Use external sources, not from git.
  - Are based on Python.
  - Provide Systemd services.
* Writing Yocto `bbappend` files, to overwrite configurations or customize build options.
* Packaging of Python projects for production use.
* Writing Systemd service files.
* Writing advanced embedded software:
  - Threaded applications with network connectivity
  - Applications that can detect failure and recover themselves
* And finally, that it's important to research whether a certain technology is in the middle of a transition, before embarking on a complex software project.
