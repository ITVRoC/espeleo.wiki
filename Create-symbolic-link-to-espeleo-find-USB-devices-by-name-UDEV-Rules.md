### Check the idVendor and idProduct
Check the IDvendor and IDproduct of your device, if the values are different from bellow tutorial remember to update the file content
```
lsusb
sudo lsusb -v
```
### For the joystick

- Create UDEV file:
```
sudo vim /etc/udev/rules.d/99-persistent-joystick.rules
```
- File content:
```
KERNEL=="js?", ATTRS{idVendor}=="045e", ATTRS{idProduct}=="0719", ACTION=="add", SYMLINK+="input/espeleo_joy"
```
- Restart UDEV daemon (to reload all rules and prevent restarting the computer):
```
sudo udevadm control --reload-rules && sudo udevadm trigger
```

### For the arduino

- Create UDEV file:
```
sudo vim /etc/udev/rules.d/99-persistent-arduino.rules
```
- File content:
```
KERNEL=="ttyUSB?", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", ACTION=="add", SYMLINK+="input/espeleo_arduino"
```
- Restart UDEV daemon (to reload all rules and prevent restarting the computer):
```
sudo udevadm control --reload-rules && sudo udevadm trigger
```