Sources:

[https://www.raspberrypi.org/forums/viewtopic.php?f=91&t=60437](https://www.raspberrypi.org/forums/viewtopic.php?f=91&t=60437)

[https://jaysonlorenzen.wordpress.com/2010/09/13/linux-unable-to-write-to-non-journaled-hfsplus-drive/](https://jaysonlorenzen.wordpress.com/2010/09/13/linux-unable-to-write-to-non-journaled-hfsplus-drive/)

[https://myles.sh/automating-external-storage-backups-with-udisks-glue/](https://myles.sh/automating-external-storage-backups-with-udisks-glue/)

[http://www.badbox.de/2016/10/mount-hfs-on-raspberry-pi/](http://www.badbox.de/2016/10/mount-hfs-on-raspberry-pi/)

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

    sudo fsck.hfsplus -f /dev/sda2

(replace sda2 with the name of your drive)

Reboot.

Mount the drive:

sudo mount -t hfsplus -o force,rw /dev/sda1 /mnt/usb

Make the mount permanent (on boot):

    sudo nano /etc/fstab

Add the following line at the end of the file:

    /dev/sdXY /mnt/usb hfsplus force,rw,exec,user,auto 0 0

Change X and Y appropriately

# Troubleshooting

If you can't write to the drive, issue the following command:

    sudo fsck.hfsplus /dev/sdb2

Replace sdb2 with the name of your drive.

Reboot, and after reboot write access should be enabled.

# Automounting using udisks-glue

Note: these notes are not working for the moment. Don't use it to set up your system.

    sudo nano /etc/polkit-1/localauthority/50-local.d/10-storage.pkla

Paste the following text:

    [automount]
        Identity=user-group:floppy
        Action=org.freedesktop.udisks.filesystem-mount
        ResultAny=yes

    sudo service dbus restart

Check if it is working:

    dbus-send --system --print-reply --type=method\_call --dest=org.freedesktop.DBus /org/freedestop/DBus org.freedesktop.DBus.ListNames

You should get something like this as a response:

    method return sender=org.freedesktop.DBus -> dest=:1.0 reply_serial=2  
    array [  
        string "org.freedesktop.DBus"
        string ":1.0"  
    ]

Connect the external storage device and identify it:

    sudo blkid

Mount the device

    udisks --mount /dev/disk/by-uuid/$UUID_OF_PARTITION 

(replace $UUID_OF_PARTITION with the UUID number identified in the previous step)

You should now have an accessible mount point here:

    /media/$UUID_OF_PARTITION

Create a config file:

    sudo nano .udisks-glue.conf

Paste the following text:

#
# Filters
#
filter externalStorageDevice  
{
    optical = false
    partition_table = false
    usage = filesystem
    uuid = $UUID_OF_PARTITION
}

    #
    # Rules to apply
    #
    match externalStorageDevice  
    {
        automount = true
        automount_filesystem = vfat
        automount_options = sync
        post_mount_command = "/path/to/an/executable/./script.sh"
        post_unmount_command = "mount-notify unmounted %device\_file %mount\_point"
    }

Also see: man udisks-glue.conf

Autostart udisks-glue at startup using systemd

    cd /etc/systemd/system
    sudo nano udisks-glue.service

Paste the following text:

    [Unit]
    Description = mount disks automatically with standby
    After = remote-fs.target
    
    [Service]
    User = pi
    Group = pi
    Type = simple
    ExecStart = /usr/bin/udisks-glue --foreground
    
    [Install]
    WantedBy = multi-user.target

Execute the following commands

    sudo chmod 646 udisks-glue.service
    sudo systemctl enable udisks-glue.service
    sudo systemtcl start udisks-glue.service
