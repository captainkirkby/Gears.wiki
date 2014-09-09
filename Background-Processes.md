Right now the server and the logger are being run as separate background processes managed by upstart.  These processes are started on boot and they run in the background, putting their log data in a file.

In order to make the upstart jobs, I created two config files in /etc/init/ called ticktockserver.conf and ticktocklogger.conf based on the instructions [here](http://upstart.ubuntu.com/getting-started.html)

###ticktockserver.conf
```
# Tick Tock - Server job file

description "Tick Tock Server"
author "Dylan Kirkby <dylan.kirkby@gmail.com>"

# Stanzas
#
# Stanzas control when and how a process is started and stopped
# See a list of stanzas here: http://upstart.ubuntu.com/wiki/Stanzas#respawn

# When to start the service
start on runlevel [2345]

# When to stop the service
stop on runlevel [016]

# Automatically restart process if crashed
respawn

# Essentially lets upstart know the process will detach itself to the background
expect fork

# Run before process
pre-start script
    [ -d /var/run/ticktockserver ] || mkdir -p /var/run/ticktockserver
end script

# Start the process
script
    chdir /home/dylan/Gears/node/
    node server.js --service --debug
end script
```

###ticktocklogger.conf
```
# Tick Tock - Logger job file

description "Tick Tock Logger"
author "Dylan Kirkby <dylan.kirkby@gmail.com>"

# Stanzas
#
# Stanzas control when and how a process is started and stopped
# See a list of stanzas here: http://upstart.ubuntu.com/wiki/Stanzas#respawn

# When to start the service
start on runlevel [2345]

# When to stop the service
stop on runlevel [016]

# Automatically restart process if crashed
respawn

# Essentially lets upstart know the process will detach itself to the background
expect fork

# Run before process
pre-start script
    [ -d /var/run/ticktocklogger ] || mkdir -p /var/run/ticktocklogger
end script

# Start the process
script
    chdir /home/dylan/Gears/node/
    node logger.js --service --debug
end script
```