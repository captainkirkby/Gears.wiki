# HOWTO

## Connect the USBTiny programmer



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