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

## Install Required Packages

### OpenSSH

```
sudo apt-get install openssh-server
sudo /etc/init.d/ssh restart
```

Instructions [here](https://help.ubuntu.com/10.04/serverguide/openssh-server.html).

### Node.JS

```
sudo apt-get install python-software-properties
sudo apt-add-repository ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs
```

Instructions [here](https://rtcamp.com/tutorials/nodejs/node-js-npm-install-ubuntu/).

### MongoDB

```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
sudo apt-get update
sudo apt-get install mongodb-org
```

Instructions [here](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/).

### AVR Development Tools

Install tools for interfacing with the microcontroller

```
sudo apt-get update
sudo apt-get install gcc build-essential
sudo apt-get install gcc-avr gdb-avr binutils-avr avr-libc avrdude
```

Instructions [here](http://stringofthoughts.wordpress.com/2009/11/06/setting-up-avr-development-environment-in-ubuntu/).

### Git

Install git software for downloading, building, and updating the metrology software

```
sudo apt-get install git-core
git config --global user.name "Dylan Kirkby"
git config --global user.email dylan.kirkby@gmail.com
```

Instructions [here](https://www.digitalocean.com/community/articles/how-to-install-git-on-ubuntu-12-04).

### Gears

Clone Gears software onto TickTockServer

```
git clone https://github.com/captainkirkby/Gears
```
_Note: configure usb port so we don't need sudo later_

### Install node dependencies

_Note: delete everything in folder node_modules first, these are not necessarily safe to use_

```
cd node
npm install
cd ..
```

### Install python dependencies

NumPY, iminuit, matplotlib
```
sudo apt-get install python-numpy python-matplotlib python-dev
wget http://pypi.python.org/packages/source/i/iminuit/iminuit-1.1.1.tar.gz
tar -zxvf iminuit-1.1.1.tar.gz
rm iminuit-1.1.1.tar.gz
cd iminuit-1.1.1
sudo python setup.py install
cd ..
```

# Use TickTock tools

## Circuit Board

Connect the board to the server.

PICTURE HERE

Upload the firmware to the board

```
cd Gears
cd mcu
make
sudo make flash
cd ..
```

## Mongo Daemon

Confirm the mongod service is running

`sudo service start mongod`

## Node Server

```
cd node
node server.js
```

The webpage should now be accessible on port 3000 of the server.

## Accessing webpage

Accessing over Wi-Fi is slow.  To connect via ethernet, connect the server a computer with internet sharing enabled and reboot the system.