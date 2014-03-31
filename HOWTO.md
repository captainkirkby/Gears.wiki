# HOWTO

## Start the server

    # start the db server, telling it where its files live
    mongod --dbpath /Volumes/Data/MongoDB
    # start the node.js server in another terminal
    node server.js

You should now be able to connect to the server at the following URLS:
* http://localhost:3000/about shows how the server was started
* http://localhost:3000/boot shows the 10 most recent boot packets received

## Connect the USBTiny programmer

You can either power the board via the programmer (with no separate USB readout):

![](https://raw.githubusercontent.com/captainkirkby/Gears/master/images/usbtiny-setup.png)

or else power the board via the readout cable (remember to disconnect the jumper!):

![](https://raw.githubusercontent.com/captainkirkby/Gears/master/images/usbtiny-dual.png)

## Install avr toolchain independent of Arduino

Download and run [CrossPack installer](http://www.obdev.at/products/crosspack/download.html). I got version 20131216.

## Update node.js

Following [this blog post](http://davidwalsh.name/upgrade-nodejs), use:

    sudo npm cache clean -f
    sudo npm install -g n
    sudo n stable

I am currently using:

    % node -v
    v0.10.24