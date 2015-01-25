It is advised that you familiarise yourself first with the Raspberry Pi and how to set it up. There are many guides available on the web.

This guide assumes that you have a basic understanding of how to set up your Raspberry Pi and how to operate your Raspberry Pi through an ssh connection with a computer.

In this guide I use an Apple Mac to set up the Raspberry Pi. You can find many instructions how to do the same using a Windows based computer.

Flash the SD Card

download wheezy-raspbian from here:

http://www.raspberrypi.org/downloads

Plug the SD Card into your computer
Open Disk Utility
Erase full disk
Open Terminal
Check disk name	df -h
Disk name = /dev/disk1s1 (assumed name, check for the actual name and number)
In Disk Utility, Unmount the SD Card, leave SD Drive in the SD card reader slot
Go to Terminal

Type the following command:

	sudo dd bs=1m if=~/Downloads/2014-12-24-wheezy-raspbian.img of=/dev/rdisk1

Change the name of the downloaded image file and the disk name as appropriate.

Wait for the SD card to be written. This can take several minutes.

Type the following command:

	sudo diskutil eject /dev/rdisk1

Remove the SD Card


First start of the Raspberry Pi

Put the SD card in your Raspberry Pi, connect the Raspberry Pi to your network using an ethernet cable, connect the XMOS USB to I2S card to the Raspberry Pi using an appropriate USB cable, connect the DAC to the USB to I2S card and power up both the Raspberry Pi as well as the DAC.

Connect to your Raspberry Pi through ssh. Open a Terminal window and type the following command:

	ssh pi@192.168.1.64

when asked for the password, type:

	raspberry

Configure RPi

Type the following command:

	sudo raspi-config

using the menu, set locale to en_GB.UTF-8
set correct time zone
expand the root partition to fill the drive
update raspi-config
set memory share to 16 (no display will be used)
change host name to Classik (or other)

Save the changes by rebooting the Raspberry Pi.

Once rebooted, log in to the Raspberry Pi again using ssh as described above.


Preparing the Raspberry Pi for software installation

Before we are going to install the necessary software, we need to prepare the Raspberry Pi.

Type the following command:

	sudo apt-get update

wait for the update to finish. Now type:

	sudo apt-get upgrade

wait for the upgrade to finish

Remove the Python games:

	sudo rm -rf python_games

Remove some other stuff we don’t need:

	sudo rm -rf /opt/vc/src/hello_pi/hello_video/

Clean up:

	sudo apt-get autoremove
	sudo apt-get clean

Disable swap:

	sudo swapoff -a
	cd /var
	sudo dd if=/dev/zero of=swap bs=1M count=100

During the software installation we will need to copy some files to the Raspberry Pi. The easiest way to do this is by using a service called Samba. To install Samba, type:

	cd
	sudo apt-get install samba samba-common-bin

wait for samba to install

edit the samba configuration file:

	sudo nano /etc/samba/smb.conf

in the Athentication section make sure:

	security = user 

un-comment all printing
	[homes]
	read only = no	(this way you can copy files to the RPI)
	browsable = yes

add new section [root]
	[root]
    		comment = Root
    		path = /
    		writable = yes
    		force user = root
    		force group = root

ctrl-x and Save.

add new section [usb]
	[usb]
    		comment = Root
    		path = /mnt/usb
    		writable = yes
    		force user = root
    		force group = root

ctrl-x and Save.

allow user pi to be a Samba user. Type:

	sudo smbpasswd -a pi

enter password “raspberry” twice.

restart the Samba service. Type:

	sudo service samba restart

test the settings. Type:

	sudo testparm -s

We need to tell the Raspberry Pi to use the USB audio. Type:

	sudo nano /etc/modprobe.d/alsa-base.conf

Change:

	options snd-usb-audio index=-2

to:

	# options snd-usb-audio index=-2

and add the following line at the end:

options snd-usb-audio nrpacks=1

ctrl-x, y, enter

Next step is to set the Pi’s cpu to work always at its full power. This is due to the fact that mpd for an unknown reason doesn’t trigger the scaling governor to increase computing speed while in use. By enabling the “performance” option, we’ll be sure that mpd has the full power it deserves.

First, we check out which power management profile we have:

	cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
	powersave

Ok, let’s put the Pi in performance mode:

	sudo su
	echo -n performance > /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
	exit

Check again with previous command to see if it is effective.

	cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
