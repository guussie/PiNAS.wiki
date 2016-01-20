It is advised that you familiarise yourself first with the Raspberry Pi and how to set it up. There are many guides available on the web.

This guide assumes that you have a basic understanding of how to set up your Raspberry Pi and how to operate your Raspberry Pi through an ssh connection with a computer.

In this guide I use an Apple Mac to set up the Raspberry Pi. You can find many instructions how to do the same using a Windows based computer.

### Flash the SD Card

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

	sudo dd bs=1m if=~/Downloads/2015-09-24-raspbian-jessie.img of=/dev/rdisk1

Change the name of the downloaded image file and the disk name as appropriate.

Wait for the SD card to be written. This can take several minutes.

Type the following command:

	sudo diskutil eject /dev/rdisk1

Remove the SD Card


### First start of the Raspberry Pi

Put the SD card in your Raspberry Pi, connect the Raspberry Pi to your network using an ethernet cable and power up  the Raspberry Pi.

Connect to your Raspberry Pi through ssh. Open a Terminal window and type the following command:

	ssh pi@192.168.1.64

(change the IP address for the IP address of your Raspberry Pi)

when asked for the password, type:

	raspberry

### Configure RPi

Type the following command:

	sudo raspi-config

using the menu, set locale to en_GB.UTF-8
set the correct time zone
expand the root partition to fill the drive
set the Raspberry Pi to use the command line including password
set memory share to 0 (no display will be used)
change host name to MyServer (or other)

Save the changes by rebooting the Raspberry Pi.

Once rebooted, log in to the Raspberry Pi again using ssh as described above.


### Preparing the Raspberry Pi for software installation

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

add two new sections [root] and [usb]

	[root]
    		comment = Root
    		path = /
    		writable = yes
    		force user = root
    		force group = root
	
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

when you run Jessie, restart the following services manually:

	sudo service smbd restart
	sudo service nmbd restart

test the settings. Type:

	sudo testparm -s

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


### Install Mimimserver

For a new installation of MinimServer on the Raspberry Pi, do the following:
Download the file MinimServer-0.8.1-linux-armhf.tar.gz from the Downloads page to the /home/pi directory on your Raspberry Pi.

Open a terminal window from the Raspberry Pi desktop or login via SSH as the 'pi' user.
Enter the commands:

	cd /home/pi
 	tar xf MinimServer-0.8.2a-linux-armhf.tar
	minimserver/bin/setup

If you saved your MinimServer configuration file during a previous uninstallation of MinimServer, your saved configuration file will be migrated to the new MinimServer installation.

The setup command will ask whether you want to enable desktop integration for MinimServer. If you want to configure and manage MinimServer from the Pi desktop, your should enable desktop integration. This puts a MinimServer program icon on the desktop and gives you the option to start MinimServer automatically when the desktop is started. If you want to run MinimServer as a daemon background processs on the Pi and install MinimWatch on another computer to configure and manage MinimServer, you should disable desktop integration.

The setup command will also ask whether you want to start MinimServer automatically. If you have enabled desktop integration and you enable automatic startup, MinimServer will be started automatically when the Pi desktop is started. If you have disabled desktop integration and you enable automatic startup, MinimServer will be started automatically when the Pi is rebooted.

### Setting up Minimserver

Reboot with wired ethernet enabled

	sudo reboot

On your PC or Mac, start minimwatch and in Properties, set the path to the music library to:

	/mnt/usb

Then Rescan the library.

### Mount a usb drive

create a directory for mounting the usb drive

	sudo mkdir /mnt/usb

FAT32 Drive

check the correct drive name and formatting type (formatting should be FAT32)

	sudo fdisk -l

Edit the fstab file appropriately

	sudo nano /etc/fstab

add the following line:

	/dev/sda2	/mnt/usb		vfat		rw,defaults	0	0

	sudo reboot

For HFS+ Drive (Mac compatible AND allowing files > 4 GB)

	sudo apt-get install hfsplus hfsutils hfsprogs

	sudo nano /etc/fstab

add the following line (adapt for actual UUID):

	/dev/sda1       /mnt/usb        hfsplus rw,user         0       0

Remove HDD from the file server and connect it to a Mac computer running OSX.

Open Terminal.

	diskutil list

You will obtain an output similar to the following:

/dev/disk0
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *256.1 GB   disk0
   1:                        EFI                         209.7 MB   disk0s1
   2:                  Apple_HFS Macintosh HD            230.0 GB   disk0s2
   3:                 Apple_Boot Recovery HD             650.0 MB   disk0s3
   4:       Microsoft Basic Data                         25.2 GB    disk0s4

Note down the identifier of your OS X partition. It is of type "Apple_HFS" and usually named "Macintosh HD". In our example, it is disk0s2.

To disable journaling, type the following in the terminal:

	sudo diskutil disableJournal volumeName

Where volumeName is the previously discovered identifier for OS X partition (disk0s2 in our example).

for instance:

	sudo diskutil disableJournal /dev/disk2s1


### Install Minidlna

Install:

	sudo apt-get install minidlna

Configure:

	sudo nano /etc/minidlna.conf

Change the media directory to this:

	media_dir=/mnt/usb/Movies

Start at boot:

	sudo update-rc.d minidlna defaults

Just start it:

	sudo service minidlna start

Reload after adding or removing stuff from the hard drive:

	sudo service minidlna force-reload

### Install Logitech Media Server

Source: http://allthingspi.webspace.virginmedia.com/lms.php

Update some stuff and install some libraries. If you are prompted to reboot your Pi after this step, type reboot and hit enter.

	sudo apt-get update && sudo apt-get dist-upgrade 
	sudo apt-get install libjpeg8 libpng12-0 libgif4 libexif12 libswscale2 libavcodec53

Download Logitech Media Server and install.

	wget http://downloads.slimdevices.com/LogitechMediaServer_v7.7.2/logitechmediaserver_7.7.2_all.deb 
	sudo dpkg -i logitechmediaserver_7.7.2_all.deb

Stop the Logitech Media Server service.

	sudo service logitechmediaserver stop

Download and extract some files used for this how-to guide to save you having to build everything yourself.

	wget http://allthingspi.webspace.virginmedia.com/files/lms-rpi-raspbian.tar.gz 
	tar -zxvf lms-rpi-raspbian.tar.gz

Patch the bootstrap perl module.

	sudo patch /usr/share/perl5/Slim/bootstrap.pm lms-rpi-bootstrap.patch

Move some files into place, create symbolic links, refresh dynamic linker bindings.

	sudo mv arm-linux-gnueabihf-thread-multi-64int /usr/share/squeezeboxserver/CPAN/arch/5.14/ 
	sudo mv libmediascan.so.0.0.0 libfaad.so.2.0.0 /usr/local/lib 
	sudo mv /usr/share/squeezeboxserver/Bin/arm-linux/faad /usr/share/squeezeboxserver/Bin/arm-linux/faad.old 
	sudo mv faad /usr/share/squeezeboxserver/Bin/arm-linux 
	sudo ln -s /usr/local/lib/libmediascan.so.0.0.0 /usr/local/lib/libmediascan.so 
	sudo ln -s /usr/local/lib/libmediascan.so.0.0.0 /usr/local/lib/libmediascan.so.0 
	sudo ln -s /usr/local/lib/libfaad.so.2.0.0 /usr/local/lib/libfaad.so 
	sudo ln -s /usr/local/lib/libfaad.so.2.0.0 /usr/local/lib/libfaad.so.2 
	sudo ldconfig

Fix some permissions.

	sudo chown -R squeezeboxserver:nogroup /usr/share/squeezeboxserver/

Start the Logitech Media Server service.

	sudo service logitechmediaserver start

This is what you will now need to do:

On a computer connected to your network, open a Browser and connect to the LMS:

	http://<pi.address.her>:9000

In the lower right corner, click on Settings.

Click the Plugins tab.

In the Active Plugins, deactivate the Spotify plugin in case it is activated.

Scroll all the way down and tick the box for “Show all 3rd party plugins”.

Click Apply at the lower right bottom.

If the page does not autoupdate, update the page manually.

In the 3rd party plugins list, activate the Spotify plugin by Triode.

Click Apply at the lower right corner.

If the page does not autoupdate, update the page manually.

Now find the Triode Spotify plugin and lick on “Settings” (to the right).

Enter your Spotify login and password and click “Apply”. If you don’t have a Spotify Premium user account, you can create one here: www.spotify.com. You can test the service for 30 days.

The page should eventually autoupdate and you should see that you are logged in.

Now you can close the browser window.

Install ickstream

From: http://wiki.ickstream.com/index.php/Open_Beta_Squeezebox_Installation

To be able to install the ickStream plugin for LMS you first need to setup the plugin repository.

Open the LMS web interface and the LMS Settings/Plugins section and at the bottom of the page specify (copy/paste) one of the repository urls listed below depending on which platform you run LMS on

   http://repository.ickstream.com/squeezebox/repository-linuxarmhf.xml

Confirming Terms of Use agreement

After the ickStream plugin has been installed you will need to goto LMS Settings/Advanced/ickStream and confirm the terms of use agreement for the Squeezebox players which are connected to your LMS server.
Login/Register account on ickStream Music Platform

To login/register to ickStream Music Platform you have to goto LMS Settings/Advanced/ickStream and select the Login to ickStream Music Platform link. You will be able to login using your Google, Facebook account, one of your streaming service accounts or by using the ickStream Cloud login mechanism which will let you register on ickStream using an e-mail and password of your choice.

![Ickstream](http://wiki.ickstream.com/images/2/21/IckPluginSettings.png)

Adding services to your ickStream Music Platform account

After you have registered on ickStream Music Platform you will need to add some services to your account, this is done through our account management application which you can reach from the links in LMS Settings/Advanced/ickStream or by going directly to https://cloud.ickstream.com with your web browser.
Login and select the Services section and add the services you want to use.

![Ickstream](http://wiki.ickstream.com/images/thumb/b/b7/IckCloudServicesSection.png/800px-IckCloudServicesSection.png)

Currently you might have to restart LMS for the new services to automatically appear in the My Apps menu on your Squeezebox.

You have now setup your Squeezebox to use ickStream Music Platform and will be able to reach the ickStream provided content through My Apps/ickStream menu on your Squeezebox.

![Ickstream](http://wiki.ickstream.com/images/thumb/a/a0/IckPluginMyApps.png/700px-IckPluginMyApps.png)
![Ickstream](http://wiki.ickstream.com/images/thumb/0/05/IckPluginMyAppsIckStream.png/400px-IckPluginMyAppsIckStream.png)

We appreciate any feedback, both positive and negative, so we want to encourage you to let us know what you think about ickStream Music Platform and if you would like to see some changes. The easiest way to provide us with feedback is to use our discussion forum and its [Squeezebox Open beta section](http://forum.ickstream.com/viewforum.php?f=11).


#Install Plex

Source: [htpcguides](http://www.htpcguides.com/install-plex-media-server-on-raspberry-pi-2/)

Make sure you use a Raspberry Pi Model 2 with at least 8GB hard disk, running Debian Jessie!

Enable https:

	sudo apt-get update && sudo apt-get install apt-transport-https -y --force-yes

Grab uglymaoo's gig key for the repository:

	wget -O - https://dev2day.de/pms/dev2day-pms.gpg.key | sudo apt-key add -

Add uglymaoo's repository:

	https://dev2day.de/pms/ jessie main" | sudo tee /etc/apt/sources.list.d/pms.list

Update the package lists:

	sudo apt-get update

Install Plex Media Server:

	sudo apt-get install plexmediaserver -y

If there is a newer version, you can install it with this command:

	sudo apt-get update && sudo apt-get upgrade -y

You can now access the Plex server through the web interface:

	http://ip.address:32400/web

Set up the Plex server as per the instructions on the Plex web site:

[Plex](http://www.plex.tv)

###Transcoding a stream from MinimServer

Install support for mp3:

    sudo apt-get install libavcodec-extra-56

Install Libav:

    sudo apt-get install libav-tools

In MinimWatch, select Properties, then select the System tab.

In stream.transcode, enter alac:wav (or any other combination as explained on the MinimServer web site)

In stream.converter, enter avconv

Click apply. If you don't get an error message, everything is OK.

Restart MinimServer using MinimWatch.

