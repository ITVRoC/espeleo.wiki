Reference: 
https://blog.ubuntu.com/2018/04/09/ubuntu-bionic-using-chrony-to-configure-ntp


### Installation on the server (gui machine)

Install dependencies:
```
sudo apt install chrony
```

Edit chrony.conf:
```
sudo vim /etc/chrony/chrony.conf

    allow 0/0 (allow access by any IPv4 node)
    allow ::/0 (allow access by any IPv6 node)
```

Restart service:
```
sudo systemctl restart chrony.service
sudo systemctl status chrony.service
```

### Verify the clients connected to the server

Get password:
```
sudo awk '{ print $2 }' /etc/chrony/chrony.keys

sudo chronyc
	> password
	# write password
	> clients
```

### Installation on the robot

Install dependencies:
```
sudo apt install chrony
```

Edit hosts:
```
sudo vim /etc/hosts

    192.168.1.69    espeleo-desktop
```
Check connection:
```
ping espeleo-desktop
```

Edit chrony.conf:
```
sudo vim /etc/chrony/chrony.conf

    server espeleo-desktop
```

Restart service:
```
sudo systemctl restart chrony.service
sudo systemctl status chrony.service
```

Run commands:
```
sudo chronyc -a makestep

sudo timedatectl set-ntp true

chronyc sources -v # to verify if espeleo-desktop is the server
sudo chronyc tracking # to vetify the error between the server and the client
```