### Install ubuntu by bootable pendrive

https://ubuntu.com/tutorials/create-a-usb-stick-on-ubuntu#1-overview

```
hostname: espeleo-nuc
user: espeleo
password: espeleo
```

### Solve Wifi 6 AX200 not recognized on ubuntu 16.04 kernel

Clone backport iwlwifi
```
git clone https://git.kernel.org/pub/scm/linux/kernel/git/iwlwifi/backport-iwlwifi.git
```

Install the repository with commands bellow
```
cd backport-iwlwifi
sudo make defconfig-iwlwifi-public
sudo make
sudo make install
```

Clone the last kernel and move
```
git clone git://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git
cd linux-firmware/
sudo cp iwlwifi-* /lib/firmware/
sudo reboot
```