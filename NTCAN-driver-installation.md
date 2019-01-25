More informations: https://esd.eu/de/products/can-usb2

#### Install libsocketcan 
```
git clone https://github.com/lalten/libsocketcan.git

sudo apt install autoconf
autoreconf --install
autoconf
./configure
cd src/
make
sudo make install
```

#### Install ntcan
Download CAN-DRV-CD CD-ROM Windows & Linux from https://esd.eu/de/products/can-usb2
```
sudo apt install can-utils
```
- first, load the vcan (virtual CAN) module
```
sudo modprobe vcan
```
- Then, set up your virtual interface
```
sudo ip link add dev vcan0 type vcan
sudo ip link set up vcan0
```
- Once we have set up our virtual CAN connection (vcan0), we can test to see
```
ifconfig
```
Note: to apear can0 we need to connect the device CAN-USB

- Install

Extract the archive and run install script
```
sudo ./install.sh
```

	