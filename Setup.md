## Materials
- Raspberry Pi 4 (3 may work if you're willing to take a performance hit, not tested)
- Raspberry Pi 4 power supply, 5V 3.5A USB-C
- Micro SD card, at least 8 GB
- a USB webcam
- a computer with an Ethernet port or a robot network set up
- USB to SD or Micro SD adapter (not necessary if your computer has one of these ports)
- an Ethernet cable
- a display to connect the Pi to

## Setup
- Download balenaEtcher to flash the image to your card: https://www.balena.io/etcher/
- Download the FRC Vision Raspberry Pi Image: https://github.com/wpilibsuite/FRCVision-pi-gen/releases
- Install balenaEtcher and use it to flash the image to the SD card
- Insert the SD card into the Pi and connect it to the monitor
- Power up the Pi and log in for the first time (user should be pi and password should be raspberry)
- From the terminal type `sudo raspi-config` and press enter
- Select interfacing options and make sure that SSH is enabled
- Hit finish and power off the Pi