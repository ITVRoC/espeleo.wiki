## Install peak linux driver

Required to install peak linux driver
```
sudo apt install build-essential
sudo apt install libstdc++6
sudo apt install libpopt-dev
```
Download peak linux driver 

- https://github.com/ITVRoC/driver-instalation-files/tree/master/usb-can-peak 
- https://www.peak-system.com/fileadmin/media/linux/index.htm

Install peak linux driver version 8.6.0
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

echo "i 0x0014 e" > /dev/pcan32 (rodar sempre que for reiniciada a conexão)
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