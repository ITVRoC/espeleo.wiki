#### Create symbolic link to espeleo program find the joystick

- Local to create file:
  - **/etc/udev/rules.d**

- File name: 
  - **99-persistent-joystick.rules**
- File content: 
  - **KERNEL=="js?", ATTRS{idVendor}=="045e", ATTRS{idProduct}=="0719", ACTION=="add", SYMLINK+="input/espeleo_joy"**
- Restart UDEV daemon (to reload all rules and prevent restarting the computer):
  - `sudo udevadm control --reload-rules && sudo udevadm trigger`

- To check the idVendor and id Product, follow the commands below
```
lsusb

sudo lsusb -v -s [BUS_NUMBER]:[DEVICE_NUMBER]

```