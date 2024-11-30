## Hardware requirements:
- an Orange Pi Zero 3.<br>
  Several variants are available with different memory configurations, but all of them should work with TeslaUSB.
- a micro sd card. 128 GB or larger is recommended
- a USB-A-to-C cable to power the Orange Pi Zero 3 and connect it to the car
- optional: a micro-HDMI cable to connect a display to the Orange Pi Zero 3
- optional: a USB-to-TTL-serial adapter to access the Orange Pi Zero 3 serial console. <a href="https://www.amazon.com/gp/product/B014GZTCC6">This one</a> works.

## Software requirements ##
You can use either the official image provided by Orange Pi, or a community-supported Armbian image.<p>
#### Orange Pi image
Latest tested: Orangepizero3_1.0.2_debian_bullseye_server_linux6.1.31.7z, from the [Orange Pi Zero 3 page on orangepi.org](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-Pi-Zero-3.html)<br>
The Orange Pi image is hosted on Google Drive and packaged with "7zip". You will need a program capable of extracting ".7z" files. If you have a linux-like machine, the "7z" command from the "p7zip" package should work
#### Armbian image
Latest tested: Armbian_24.2.0-trunk.519_Orangepizero3_trixie_current_6.6.15_minimal.img.xz from the [Armbian os releases Github](https://github.com/armbian/os/releases). The Orange Pi Zero 3 image doesn't get rebuilt for every Armbian release, so you may have to scroll down to older releases, expand the "Assets" section, then search for "zero3".


## Steps to install:
<details>
<summary>Orange Pi image</summary>
<ul>
<li> download the Orange Pi image for the specific variant of Orange Pi Zero 3 that you have. The steps below are for the Orange Pi Debian image with 6.1 kernel.
<li> extract the .7z archive
<li> flash the extracted Orange Pi image onto an sd card
<li> insert the sd card into the Orange Pi Zero 3's sd card slot
<li> power up the Orange Pi Zero 3 by connecting its USB-C port to an appropriate power source such as a computer's USB port, a phone charger, or a portable power bank
<li> log in to the Orange Pi Zero 3 as "orangepi" using the default password "orangepi".<br>
<ul>
  It may take a few minutes after first power-on before you can log in to the Orange Pi Zero 3.
  <ul>
    <li> if you connect the Orange Pi Zero 3 using ethernet, you should be able to log in to it remotely via ssh.
    <li> if you have a USB to TTL serial adapter, you can connect to the Orange Pi Zero 3's serial console using e.g. PuTTY. See the Orange Pi Zero 3's user manual for information on how to connect the serial adapter.
    <li> if you have neither ethernet nor serial available, you must connect a keyboard and display to the Orange Pi Zero 3 and log in via the console. You will need a micro-hdmi cable to connect a display to the Orange Pi Zero 3
  </ul>
</ul>
<li> run <code>sudo -i</code> to become root
<li> run <code>nmtui</code> to configure wifi
<li> once wifi is configured, verify that you can ssh into the Orange Pi Zero 3 via ssh
<li> once logged in to the Orange Pi Zero 3 again, run <code>sudo -i</code>, then <code>curl https://raw.githubusercontent.com/marcone/teslausb/main-dev/setup/generic/install.sh | bash</code>
<li> A lot of messages will be printed, and the Orange Pi Zero 3 will reboot.
<li> If you have a display connected, you will see messages related to file system resizing.
<li> after a few minutes, both the red and the green LEDs on the Orange Pi Zero 3 should start flashing rapidly
<li> log in to the Orange Pi Zero 3 again and run <code>sudo -i</code> to become root
<li> edit the TeslaUSB config file: <code>nano /teslausb/teslausb_setup_variables.conf</code><br>
  You can use any editor you like, but may have to install it first.<br>
  You do not have to fill out the SSID and WIFIPASS values, since you already configured wifi earlier.
<li> when you've filled out all the required entries in the config file, save and exit, and run <code>/etc/rc.local</code>
Setup should now begin, logging progress to the console.
If the device reboots during setup, you can log in again and run <code>tail -f /teslausb/teslausb-headless-setup.log</code> to follow setup progress.
Once setup is complete, it should print "All done" and reboot one final time.
</ul>
</details>

<details>
<summary>Armbian image</summary>
<ul>
<li> download an Armbian image for Orange Pi Zero 3 from the Armbian Gibhub linked above
<li> flash the Armbian image onto an sd card
<li> insert the sd card into Orange Pi Zero 3's sd card slot
<li> power up the Orange Pi Zero 3 by connecting its USB-C port to an appropriate power source such as a computer's USB port, a phone charger, or a portable power bank
<li> log in to the Orange Pi Zero 3 as "root" using the default Armbian root password "1234".<br>
<ul>
  You will be prompted to change the password, and configure a few initial Armbian settings. When prompted to choose the default system command shell, choose "bash"
  <ul>
    <li> if you connect the Orange Pi Zero 3 using ethernet, you should be able to log in to it remotely via ssh.
   <li> if you have a USB to TTL serial adapter, you can connect to the Orange Pi Zero 3's serial console using e.g. PuTTY. See the Orange Pi Zero 3's user manual for information on how to connect the serial adapter.
   <li> if you have neither ethernet nor serial available, you must connect a keyboard and display to the Orange Pi Zero 3 and log in via the console. You will need a micro-hdmi cable to connect a display to the Orange Pi Zero 3
  </ul>
</ul>
<li> once you're past the initial Armbian setup and have a root shell prompt, run <code>nmtui</code> to configure wifi
<li> once wifi is configured, verify that you can ssh into the Orange Pi Zero 3 via ssh, as root, using the password you chose earlier
<li> once logged in to the Orange Pi Zero 3 again, run <code>curl https://raw.githubusercontent.com/marcone/teslausb/main-dev/setup/generic/install.sh | bash</code>
<li> after a few minutes, both the red and green LEDs on the Orange Pi Zero 3 should start flashing rapidly
<li> log in to the Orange Pi Zero 3 again as root
<li> edit the TeslaUSB config file: <code>nano /teslausb/teslausb_setup_variables.conf</code><br>
  You can use any editor you like, but may have to install it first.<br>
  You do not have to fill out the SSID and WIFIPASS values, since you already configured wifi earlier.
<li> when you've filled out all the required entries in the config file, save and exit, and run <code>/etc/rc.local</code>
Setup should now begin, logging progress to the console.
If the device reboots during setup, you can log in again and run <code>tail -f /teslausb/teslausb-headless-setup.log</code> to follow setup progress.
Once setup is complete, it should print "All done" and reboot one final time.
</ul>
</details>
