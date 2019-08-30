## Deprecated since driver PEAK now is in linux kernel
## Install PEAK linux driver to communicate

Required to install peak linux driver
```
sudo apt install build-essential
sudo apt install libstdc++6
sudo apt install libpopt-dev
```
Note: using a raspberry is necessary to install this dependence:
```
sudo apt install raspberrypi-kernel-headers
```

Download peak linux driver 

- https://github.com/ITVRoC/driver-instalation-files/tree/master/usb-can-peak 
- https://www.peak-system.com/fileadmin/media/linux/index.htm

Install peak linux driver version 8.7.0
```
make clean
make
sudo make install 
sudo modprobe pcan
```

Install peak linux driver version 7.15.2
```
make clean
make NET=NO PCI=NO
sudo make install 
sudo modprobe pcan

// the command bellow needs to be run every initial connection
echo "i 0x0014 e" > /dev/pcan32
```

To check the device
```
cat /proc/pcan 
```

## Install basic API linux - PCAN

Download basic API 

- https://github.com/ITVRoC/driver-instalation-files/tree/master/usb-can-peak
- http://www.peak-system.com/quick/BasicLinux

Install basic API
```
make clean
make
sudo make install
```