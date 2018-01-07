Sources:

[https://www.raspberrypi.org/forums/viewtopic.php?f=91&t=60437](https://www.raspberrypi.org/forums/viewtopic.php?f=91&t=60437)
[https://jaysonlorenzen.wordpress.com/2010/09/13/linux-unable-to-write-to-non-journaled-hfsplus-drive/](https://jaysonlorenzen.wordpress.com/2010/09/13/linux-unable-to-write-to-non-journaled-hfsplus-drive/)

# Disable journaling

Read/write access only works with drives on which journaling is disabled. If your drive has journaling enabled, first connect it to your Mac, open a terminal window and disable journaling:

    sudo diskutil disableJournal /Volumes/TheVolumeName

# Install appropriate tools

Install the following tools:

    sudo apt-get install hfsplus hfsutils hfsprogs

Create a mount point:

    sudo mkdir /mnt/usb

Identify the UUID of your drive:

    sudo blkid

Run the following check:

    sudo fsck.hfsplus /dev/sda2

(replace sda2 with the name of your drive)

Reboot.

Mount the drive:

UUID = xxxxxxxxx      /mnt/usb     hfplus   defaults,uid=1000,rw   0   0

(replace xxxxxxxxx with the UUID you found previously)

# Troubleshooting

If you can't write to the drive, issue the following command:

    sudo fsck.hfsplus /dev/sdb2

Replace sdb2 with the name of your drive.

Reboot, and after reboot write access should be enabled.

