### Steps to see NetSpeed Indicator Unity Desktop Ubuntu

Type the below codes in Terminal:
```
sudo apt-add-repository ppa:fixnix/netspeed
sudo apt-get update
sudo apt-get install indicator-netspeed-unity
```
 - Logout of the current session & Login again for the changes to take effect.
 - Net speed indicator app will start automatically on top of the Unity Panel.
 - If you don't like to logout, you can still start Netspeed Indicator Applet on Unity panel.

Open the terminal and type the below code to start the Netspeed indicator app:
```
indicator-netspeed &
```

### Steps to see ping status indicator Unity Desktop Ubuntu

Download and install .deb in the link bellow: 
```
http://salseeg.github.io/ping-indicator/
```

Create file:
```
gedit ~/.config/upstart/pingApplet.conf
```

Copy this to file:
```
description "Open Ping monitor on GUI login"
start on desktop-start
task
script
# Commands
ping-indicator &
end script
```
Logout of the current session & Login again for the changes to take effect.