Welcome to the PiNAS wiki!

This Wiki explains how to build a NAS based on a Raspberry Pi

Features:

* uPnP music server using www.minimserver.com
* Video server using Plex Media Server
* streaming services server using Logitech Media Server LMS. See this page for instructions: [https://github.com/guussie/PiDS/wiki/06.-Building-the-software](https://github.com/guussie/PiDS/wiki/06.-Building-the-software) 

Sources:

[https://www.makeuseof.com/tag/turn-your-raspberry-pi-into-a-nas-box/](https://www.makeuseof.com/tag/turn-your-raspberry-pi-into-a-nas-box/)

### Install Debian lite.

Run raspi-config

    sudo raspi-config

### Set up the usb disk:

Source: [http://www.techjawab.com/2013/06/how-to-setup-mount-auto-mount-usb-hard.html](http://www.techjawab.com/2013/06/how-to-setup-mount-auto-mount-usb-hard.html):

Install the ntfs software that allows read and write access:

    sudo apt-get install ntfs-3g
    ls -l /dev/disk/by-uuid/

You will see something like the following:

    lrwxrwxrwx 1 root root 10 Jan  1  1970 0AC4D607C4D5F543 -> ../../sda1

Note down the value of the UUID --> 0AC4D607C4D5F543

Create a location for mount point:

    sudo mkdir /media/usb

Give proper permission:

    sudo chmod 770 /media/usb

Get the uid, gid for pi user and group with id command (usually 1000)

    id

Mount the USB Drive and then check if it is accessible at /media/usb

    sudo mount -t ntfs-3g -o uid=1000,gid=1000,umask=007 /dev/sda1 /media/usb

Make sure you don't just copy the above line but check the name of your drive (sda1, sda2...).

Use:

ntfs-3g for NTFS Drives
vfat for FAT32 Drives
ext4 for ext4 Drives

Now, configure RasPi to do this after every reboot:

    sudo cp /etc/fstab /etc/fstab.backup
    sudo nano /etc/fstab

Add the mount information in the fstab file (replace UUID with your own):

    UUID=0AC4D607C4D5F543 /media/usb ntfs-3g uid=1000,gid=1000,umask=007 0 0

Reboot

    sudo reboot

Create some subfolders:

    sudo mkdir /mnt/usb/music
    sudo mkdir /mnt/usb/movies
    sudo mkdir /mnt/usb/tvshows

### Install samba:

    cd
    sudo apt-get install samba samba-common-bin
    sudo nano /etc/samba/smb.conf
    
In the Athentication section make sure:

    [homes]
    read only = no  (this way you can copy files to the RPI)
    browsable = yes

Add new section [usb] at the end of the file:

    [usb]
        comment = USB
        path = /mnt/usb
        writable = yes
        valid users = @users
        force group = users
        create mask = 660
        directory mask = 0771
        read only = no
        guest ok = yes

ctrl-x and Save.

Allow user pi to be a Samba user. Type:

    sudo smbpasswd -a pi

enter password “yourpassword” twice.

Restart the Samba service:

    sudo service smbd restart
    sudo service nmbd restart

Test the settings:

    sudo testparm -s

### Install MinimServer:

Source: [MinimServer](http://www.minimserver.com)

First install java:

    sudo apt-get install oracle-java8-jdk

Download the appropriate minimserver version from the minimsedver web site and copy it to the home directory (using Samba):

    cd /home/pi
    tar xf MinimServer-0.8.4-linux-armhf.tar.gz

In the download and copy process, the first extraction may already happen. In that case:

    tar xf MinimServer-0.8.4-linux-armhf.tar
 
Setup MinimServer:

    minimserver/bin/setup

Point MinimServer to:

    /mnt/usb/music

Start MinimServer:

    minimserver/bin/startc

MinimServer will start automatically after you reboot your Raspberry Pi.

MinimServer features an option to transcode your files before streaming. In case you use a powerful Raspberry Pi (like version 2 or 3) you can try this. Everything is explained in detail on the MinimServer web site, but below you find the instructions how to transcode from ALAC to wav.

The first thing you need to do is to active MinimStreamer. You do this by first installing MinimWatch on any of your machines, then find your MinimServer installation, click on Properties, then click on the Packages tab. Here you and the option to install MinimStreamer.

Once MinimStreamer has been installed, you need to install some additional tools on the Raspberry Pi:

    sudo apt-get install libav-tools

Now go back to MinimWatch. Click Properties, then click System. In the stream.converter property, enter

    avconv

In the stream.transcode property, enter

    alac:wav24

or, for instance

    alac:wav24, aac:wav24, mp3:wav24

There are many other options and you can find all possibilities [here](http://minimstreamer.com/userguide.html#Stream%20converter%20program).

**In case you plan to use MinimServer regularly, consider donating an amount to the author of MinimServer.**

### Install Plex.

Sources:

[https://www.element14.com/community/community/raspberry-pi/raspberrypi_projects/blog/2016/03/11/a-more-powerful-plex-media-server-using-raspberry-pi-3](https://www.element14.com/community/community/raspberry-pi/raspberrypi_projects/blog/2016/03/11/a-more-powerful-plex-media-server-using-raspberry-pi-3)

[http://askubuntu.com/questions/293704/how-to-make-folders-seen-by-plex](http://askubuntu.com/questions/293704/how-to-make-folders-seen-by-plex)

    sudo apt-get update && sudo apt-get upgrade -y
    sudo apt-get update && sudo apt-get dist-upgrade
    sudo apt-get install apt-transport-https -y --force-yes
    wget -O - https://dev2day.de/pms/dev2day-pms.gpg.key  | sudo apt-key add -
    echo "deb https://dev2day.de/pms/ jessie main" | sudo tee /etc/apt/sources.list.d/pms.list
    sudo apt-get update
    sudo apt-get install -t jessie plexmediaserver -y
    sudo reboot

Run Plex once (in a browser):

    http://<192.168.0.5>:32400/web/index.html#!/dashboard

Change the server address appropriately and remove "<"and ">".

Fix permissions by making sure Plex is running as the correct user:

    sudo service plexmediaserver stop
    sudo nano /etc/default/plexmediaserver

Change the user name to your user name (for instance "pi").

    sudo addgroup plex youruser
    sudo service plexmediaserver start

Now set up Plex using the web interface (in a browser):

    http://<192.168.0.5>:32400/web/index.html#!/dashboard

(Change the server address appropriately)

### Access rights

If you have problems with access right, you can change the rights and ownership of a whole directory/folder structure as follows:

Change ownership:

    sudo chown pi * -R

(change pi for the owner you want to designate)

Change group ownership:

    sudo chgrp pi * -R

Change file permissions to everything:

    sudo chmod 777 * - R

### Adding RPI-Monitor

Instructions for installation can be found here:

[RPi-Monitor installation](https://rpi-experiences.blogspot.com/p/rpi-monitor-installation.html)

Initial access through:

    yourrpi.local:8888

To edit the web UI:

    sudo nano /etc/rpimonitor/data.conf

To edit web pages, go here:

    cd /usr/share/rpimonitor/web/addons


