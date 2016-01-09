Use upstart to configure autossh to run on startup.  Put this file in /etc/init/ and name it `ticktockautossh.conf`.

### Important Tip!
AutoSSH sometimes loses sync and hangs when you try and use the connection.  To re-establish connection, `kill` the ssh process from the remote server and wait for a minute or so.

###ticktockautossh.conf
```
# Tick Tock - AutoSSH job file

description "Tick Tock AutoSSH"
author "Dylan Kirkby"

# Stanzas
#
# Stanzas control when and how a process is started and stopped
# See a list of stanzas here: http://upstart.ubuntu.com/wiki/Stanzas#respawn

# When to start the service
start on (local-filesystems and net-device-up IFACE=wlan0) 	# Note: Interface Hardcoded Here!

# When to stop the service
stop on runlevel [016]

# Automatically restart process if crashed less than 5 times in 60 seconds
respawn
respawn limit 5 60

script
	autossh -M 0 -N -R 2022:localhost:22 -o "ServerAliveInterval 60" -o "ServerAliveCountMax 3" \
	-o "StrictHostKeyChecking=no" -o "BatchMode=yes" -i /home/dylan/.ssh/id_rsa dylank@darkmatter.ps.uci.edu
end script
```

Note that there are several things being hardcoded into this script, so when it is ported, this will most likely break.


Use `sudo initctl start ticktockautossh`
