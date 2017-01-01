Welcome to the PiNAS wiki!

This Wiki explains how to build a NAS based on a Raspberry Pi

Features:

* uPnP music server using www.minimserver.com
* Video server using Plex Media Server
* DLNA video server using ReadyMedia (formerly known as miniDLNA) http://sourceforge.net/projects/minidlna/
* streaming services server using Logitech Media Server (LMS)

Install Debian lite.

Run raspi-config

    sudo raspi-config

Create some folders:

    sudo mkdir /mnt/usb
    sudo mkdir /mnt/usb/music
    sudo mkdir /mnt/usb/movies
    sudo mkdir /mnt/usb/tvshows

Install samba.

    cd
    sudo apt-get install samba samba-common-bin
    sudo nano /etc/samba/smb.conf
    
in the Athentication section make sure:

    [homes]
    read only = no  (this way you can copy files to the RPI)
    browsable = yes

add new section [usb] at the end of the file:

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

allow user pi to be a Samba user. Type:

    sudo smbpasswd -a pi

enter password “yourpassword” twice.

restart the Samba service. Type:

    sudo service smbd restart
    sudo service nmbd restart

Test the settings. Type:

    sudo testparm -s

Install minimserver:

Source: [MinimSever](http://www.minimserver.com)

First install java:

    sudo apt-get install oracle-java7-jdk

Download the appropriate minimsedver version from the minimsedver web site and copy it to the home directory (using Samba):

    cd /home/pi 
    tar xf MinimServer-0.8.4-linux-armhf.tar.gz

Now setup MinimServer:

    minimserver/bin/setup

Now start minmserver:

    minimserver/bin/startc

Minimserver will start automatically after you reboot your Raspberry Pi.

Install Plex. Source: [https://www.element14.com/community/community/raspberry-pi/raspberrypi_projects/blog/2016/03/11/a-more-powerful-plex-media-server-using-raspberry-pi-3](https://www.element14.com/community/community/raspberry-pi/raspberrypi_projects/blog/2016/03/11/a-more-powerful-plex-media-server-using-raspberry-pi-3)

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

Change the server address appropriately.
