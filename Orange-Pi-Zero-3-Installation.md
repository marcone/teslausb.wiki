## Hardware requirements:
- an Orange Pi Zero 3.<br>
  Several variants are available with different memory configurations, but all of them should work with TeslaUSB.
- a micro sd card. 128 GB or larger is recommended
- a USB-A-to-C cable to power the Orange Pi Zero 3 and connect it to the car
- optional: a micro-HDMI cable to connect a display to the Orange Pi Zero 3
- optional: a USB-to-TTL-serial adapter to access the Orange Pi Zero 3 serial console

## Software requirements ##
Latest tested image: Orangepizero3_1.0.2_debian_bullseye_server_linux6.1.31.7z, from the [Orange Pi Zero 3 page on orangepi.org](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-Pi-Zero-3.html)


## Steps to install:
- download the Orange Pi image for the specific variant of Orange Pi Zero 3 that you have. The steps below are for the Orange Pi Debian image with 6.1 kernel.
- since the image file is packaged with "7zip", you will need a program capable of extracting ".7z" files. If you have a linux-like machine, the "7z" command from the "p7zip" package should work.
- flash the extracted Orange Pi image onto an sd card
- insert the sd card into the Orange Pi Zero 3's sd card slot
- power up the Orange Pi Zero 3 by connecting its USB-C port to an appropriate power source such as a computer's USB port, a phone charger, or a portable power bank
- log in to the Orange Pi Zero 3 as "orangepi" using the default password "orangepi".<br>
  It may take a few minutes after first power-on before you can log in to the Orange Pi Zero 3.
  - if you connect the Orange Pi Zero 3 using ethernet, you should be able to log in to it remotely via ssh.
  - if you have a USB to TTL serial adapter ([this one](https://www.amazon.com/gp/product/B014GZTCC6) works), you can connect to the Orange Pi Zero 3's's serial console using e.g. PuTTY. See the Orange Pi Zero 3's user manual for information on how to connect the serial adapter.
  - if you have neither ethernet nor serial available, you must connect a keyboard and display to the Orange Pi Zero 3 and log in via the console. You will need a micro-hdmi cable to connect a display to the Orange Pi Zero 3
- run `sudo -i` to become root
- run `nmtui` to configure wifi
- once wifi is configured, verify that you can ssh into the Orange Pi Zero 3 via ssh
- once logged in to the Orange Pi Zero 3 again, run `sudo -i`, then `curl https://raw.githubusercontent.com/marcone/teslausb/main-dev/setup/generic/install.sh | bash`
- A lot of messages will be printed, and the Orange Pi Zero 3 will reboot.
- If you have a display connected, you will see messages related to file system resizing.
- after a few minutes, both the red and the green LEDs on the Orange Pi Zero 3 should start flashing rapidly
- log in to the Orange Pi Zero 3 again and run `sudo -i` to become root
- edit the TeslaUSB config file: `nano /boot/teslausb_setup_variables.conf`<br>
  You can use any editor you like, but may have to install it first.<br>
  You do not have to fill out the SSID and WIFIPASS values, since you already configured wifi earlier.
- when you've filled out all the required entries in the config file, save and exit, and run `/etc/rc.local`
Setup should now begin, logging progress to the console.
If the device reboots during setup, you can log in again and run `tail -f /boot/teslausb-headless-setup.log` to follow setup progress.
Once setup is complete, it should print "All done" and reboot one final time.
