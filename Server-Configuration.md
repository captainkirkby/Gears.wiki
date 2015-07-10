# Create Live USB

Download the (~500MB) image for Ubuntu Server 14.04 [here](http://releases.ubuntu.com/14.04/ubuntu-14.04-server-amd64.iso).

Following these [directions](https://help.ubuntu.com/community/How%20to%20install%20Ubuntu%20on%20MacBook%20using%20USB%20Stick) make a bootable live USB.

# Install Ubuntu onto server machine

Boot up with the live USB in the server.

_Note: plug the USB directly into the back panel of the server, not into a hub._

1. Select Language (English)
2. Select Region (US)
3. Select Keyboard (US)
4. Select network interface em1 (Wired Ethernet) (Do Not configure network at this time?)
5. Set hostname to 'TickTockServer'
6. Create user (enter user information)
    * Username: 'dylan'
    * Password: 'ticktock'
7. Select do not encrypt home directory.
8. Set timezone (PT).
10. Select Partition 'Guided - use entire disk and set up LVM'
11. Choose the internal 250.1 GB ATA WDC drive to partition
12. Select 'yes' to configure the LVM
13. Specify 'max' size to partition
15. Select 'yes' to write the changes to the disk (~10m wait)
16. Choose no automatic updates (change later?)
17. Select (with the spacebar) and install the following programs (~5m wait)
    * OpenSSH
18. Select 'yes' to install GRUB
19. Select 'yes' to reboot the system. _Note: unplug the live USB to boot into freshly installed system_

_Note: install rt73.bin?_

# Configure Server Software

## Wired

Bring the em1 interface up to enable the ethernet

`sudo ifconfig em1 up`

Add the following lines to /etc/network/interfaces

```auto em1```

```iface em1 inet dhcp```

Reboot with:
`sudo reboot`

## Install Wireless Client

```
sudo apt-get update
sudo apt-get install wicd-curses
sudo reboot
```

## Wireless

Use `sudo wicd-curses` to connect to wireless

* Scan for wireless access points
* Enter WPA password
* Join the wireless network


## Install Required Packages


### NTP

```
sudo apt-get install ntp
sudo service ntp stop
sudo ntpdate pool.ntp.org
sudo service ntp start
```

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
cd Gears
```
_Note: configure usb port so we don't need sudo later_

### Install node dependencies

_Note: delete everything in folder node_modules first, these are not necessarily safe to use_

```
cd node
sudo npm install
cd ..
```

### Install python dependencies

NumPY, SciPy, iminuit, matplotlib, pymongo
```
# numPY, sciPy, matplotlib
sudo apt-get install python-numpy python-scipy python-matplotlib python-dev

# iminuit
wget http://pypi.python.org/packages/source/i/iminuit/iminuit-1.1.1.tar.gz
tar -zxvf iminuit-1.1.1.tar.gz
rm iminuit-1.1.1.tar.gz
cd iminuit-1.1.1
sudo python setup.py install
cd ..
sudo rm -rf iminuit-1.1.1

# pymongo
git clone git://github.com/mongodb/mongo-python-driver.git pymongo
cd pymongo/
sudo python setup.py install
cd ..
sudo rm -r pymongo/
chmod g-wx,o-wx ~/.python-eggs
```

Note: the .python-eggs folder will not be there until you import pymongo the first time

# Use TickTock tools

Run this command so we don't need sudo to access files in /dev

````
sudo adduser dylan dialout
sudo reboot
```

## Circuit Board

Connect the board to the server.

PICTURE HERE

Upload the firmware to the board

```
cd mcu
make
make flash
cd ..
```

## Mongo Daemon

Confirm the mongod service is running

`sudo service mongod start`

## Daemonize node processes

Follow instructions [here](https://github.com/captainkirkby/Gears/wiki/Background-Processes) to daemonize server and logger.

## Connect to fixed IP server for internet access

Using instructions [here](https://github.com/dkirkby/athomehub/wiki/ConfigureServer#tunnel-configuration), connect an always-alive Reverse SSH tunnel to the UCI server.  Use upstart to handle starting and stopping.  See our [documentation]() for details