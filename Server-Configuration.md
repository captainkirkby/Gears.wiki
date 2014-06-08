# Create Live USB

Download the (~700MB) image for Ubuntu Server 12.04 [here](http://releases.ubuntu.com/12.04/ubuntu-12.04.4-server-i386.iso).

Following these [directions](https://help.ubuntu.com/community/How%20to%20install%20Ubuntu%20on%20MacBook%20using%20USB%20Stick) make a bootable live USB.

# Install Ubuntu onto server machine

Boot up with the live USB in the server.

_Note: plug the USB directly into the back panel of the server, not into a hub._

1. Select Language (English)
2. Select Region (US) & Select Keyboard (US)
3. Answer 'no' to a prompt about missing firmware file 'rt73.bin'
4. Select network interface eth0 (Wired Ethernet)
5. Set hostname to 'TickTockServer'
6. Create user (enter user information)
    * Username: 'dylan'
    * Password: 'ticktock'
7. Select do not encrypt home directory.
8. Set timezone (PST).
9. Continue past prompt 'Your installation medium is ...'
10. Select Partition 'Guided - use entire disk and set up LVM'
11. Choose the internal 8.3 GB ATA InnoDisk Corp. drive to partition
12. Select 'yes' to configure the LVM
13. Specify 'max' size to partition
14. Continue past prompt 'Your installation medium is ...' again
15. Select 'yes' to write the changes to the disk (~10m wait)
16. Choose no automatic updates (change later?)
17. Select and install the following programs (~5m wait)
    * OpenSSH
18. Select 'yes' to install GRUB
19. Select 'yes' to reboot the system. _Note: unplug the live USB to boot into freshly installed system_

_Note: install rt73.bin?_

# Configure Server Software

## Wired

Bring the eth0 interface up to enable the ethernet

`sudo ifconfig eth0 up`

Add the following lines to /etc/network/interfaces

`auto eth0
iface eth0 inet dhcp`

## Wireless

Install rt73.bin from USB drive