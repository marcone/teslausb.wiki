## Troubleshooting

If installation went well your rpi should boot up and flash the onboard LED, with either a single or a double blink every second. The double-blink flashing mode indicates the rpi is able to reach the archive server (or the internet, in case of rclone), the single blink flashing mode indicates it is not able to reach the archive server. You may also temporarily see a faster blink sequence during bootup, about 5 blinks per seconds, indicating the device is checking the drive for errors and/or performing a backup. After the fast blink it should go into single or double blink mode again, at which point the rpi should act as a USB drive, and if connected to your car, the car should show the dashcam icon.

If this does not happen, something probably went wrong during setup. Before reporting an [issue](https://github.com/marcone/teslausb/issues), please check if any of the following addresses your problem:
* Wait longer. Headless setup can take a bit of time to complete, since setup needs to download and update a number of packages. Depending on your internet connection, this can take 10 minutes or more. You should be able to ssh into the rpi shortly after it starts booting though, and follow along with setup progress by running `tail -f /boot/teslausb-headless-setup.log`
* If you can't ssh into the rpi, check that you specified the SSID of the 2.4 GHz network of your wireless access point, since the Raspberry Pi Zero W only supports 2.4 GHz wifi. Also note that the default host name is "teslausb.local", not "raspberrypi.local" like for a default Raspbian install.
* Plug the rpi into a Windows, Mac or Linux PC and see if the 'CAM' drive shows up, to rule out any issues with the car.
* Try different USB cables, to rule out any cabling issues.
* Be sure to use the correct port on the rpi. If you're using a Raspberry Pi 4, connect its USB-C port to the car. On the Raspberry Pi Zero, the outermost port is for power only:
<p align="center">
<img src="https://user-images.githubusercontent.com/48169102/59162752-5749b600-8aab-11e9-96e9-1b9f9e860bd0.png">
</p>

* if you are using a separate power source (battery, 12V adapter, OBD2 adapter), ensure that the cable connected to the Pi's USB port is a data-only cable, and does *not* provide power.
* Some cars appear to briefly drop power to the USB ports while the Pi is booting, causing a reboot loop. Some people have reported success in getting around that by using a powered or even unpowered hub to connect the Pi to the car.
* If you started with plain Raspbian or other image instead of the [latest teslausb image](https://github.com/marcone/teslausb/releases), please redo setup from scratch by flashing the latest [teslausb image](https://github.com/marcone/teslausb/releases) and see if that solves your problem
* use headless setup instead of manual setup
* ssh into the rpi and look at the file `/boot/teslausb-headless-setup.log`. If that file does not end with `All done.` then something went wrong during the headless setup. Try running `sudo /etc/rc.local`, which will rerun setup and potentially log more useful messages.
* check `/mutable/archiveloop.log` and the output of `dmesg` for errors.

If you see the LED blinking as it should, the car or a PC sees the USB drive, but archiving is not working, then note that:
* I only use and test CIFS (Windows-style network sharing). I can't help with other archive methods, sorry.
* Only saved clips (this includes both manually saved clips and clips saved by Sentry mode) are archived.
* Archiving starts when the rpi goes from disconnected from wifi to connected to wifi. You will see the LED on the rpi flash rapidly while archiving is in progress. Once archiving is complete it will reconnect the USB drive to the car and won't archive again until it exits and then re-enters wifi range.
