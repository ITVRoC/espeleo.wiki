## Hardware required

- A EPOS MCD motor *insert image here*
- An RS232 data cable with power connectors (to communicate and configure the motor, CAN is not available for motor setup) *insert image here*
- A USB-SERIAL converter to connect the motor to the computer *insert image here*
- An CAN data cable to send commands and test the robot motor connections and control software *insert image here*
- A CAN-USB connector (for this guide I'm using a black PEAK) *insert image here*
- A programmable DC power supply (12v) *insert image here*

## Software required

### Using a virtual machine
All the configs in this tutorial are performed using a Virtualbox Windows 7 virtual machine, with USB2.0 drivers activated. *No real Windows hardware is needed!*.

### Download the EPOS Graphical User Interface for config (EPOS Studio is larger and not needed for now)
https://www.maxongroup.com/medias/sys_master/root/8834319679518/EPOS-UserInterface-En.zip


## Settings maxon motors with EPOS User Interface

* Select communication settings in communication
![](https://user-images.githubusercontent.com/22629772/51756169-8a188200-20a7-11e9-9505-4f8f6038358b.png)

* Click in the search icon to find the correct node, and then click in ok
![](https://user-images.githubusercontent.com/22629772/51756172-8dac0900-20a7-11e9-8673-91b804ff3da6.png)

* Select the node and click ok
![](https://user-images.githubusercontent.com/22629772/51759104-9b18c180-20ae-11e9-9c03-48020666d2d9.png)

* Click in CANopen wizard and then next
![](https://user-images.githubusercontent.com/22629772/51759145-b4217280-20ae-11e9-9f9f-b189ce675f6c.png)

* Follow the steps
![5](https://user-images.githubusercontent.com/22629772/51759170-c69bac00-20ae-11e9-9e4e-43eeedcb0044.png)
![6](https://user-images.githubusercontent.com/22629772/51759960-948b4980-20b0-11e9-9798-ce54fddfa37d.png)
![7](https://user-images.githubusercontent.com/22629772/51759962-96550d00-20b0-11e9-8d1f-97f142d41f41.png)
![8](https://user-images.githubusercontent.com/22629772/51759965-981ed080-20b0-11e9-9bac-c8ab41db0e74.png)
![9](https://user-images.githubusercontent.com/22629772/51759966-99e89400-20b0-11e9-8721-c73815327135.png)
![10](https://user-images.githubusercontent.com/22629772/51759970-9bb25780-20b0-11e9-8461-19a692e28c11.png)
![11](https://user-images.githubusercontent.com/22629772/51759973-9ce38480-20b0-11e9-9499-a9c488e13ff3.png)
![12](https://user-images.githubusercontent.com/22629772/51759976-9e14b180-20b0-11e9-9f39-634ba35106db.png)
![13](https://user-images.githubusercontent.com/22629772/51759978-9fde7500-20b0-11e9-891d-3072404eb338.png)
![14](https://user-images.githubusercontent.com/22629772/51759985-a240cf00-20b0-11e9-9a2c-05bf80c6cd3b.png)
![15](https://user-images.githubusercontent.com/22629772/51760064-cbf9f600-20b0-11e9-831e-49f53d6267e1.png)
![16](https://user-images.githubusercontent.com/22629772/51760068-cd2b2300-20b0-11e9-8abc-ef7b150d184b.png)
![17](https://user-images.githubusercontent.com/22629772/51760074-cef4e680-20b0-11e9-9cab-b7275fe1f39b.png)
![18](https://user-images.githubusercontent.com/22629772/51760077-d0beaa00-20b0-11e9-92ab-43d00c5f91ce.png)
![19](https://user-images.githubusercontent.com/22629772/51760080-d1efd700-20b0-11e9-923b-7f463337d8a7.png)
![20](https://user-images.githubusercontent.com/22629772/51760083-d3210400-20b0-11e9-87fa-d2c942973ad4.png)
![21](https://user-images.githubusercontent.com/22629772/51760084-d4523100-20b0-11e9-8708-e47ab40ccc56.png)
![22](https://user-images.githubusercontent.com/22629772/51760087-d5835e00-20b0-11e9-8fbf-a1fbab7fc203.png)
![23](https://user-images.githubusercontent.com/22629772/51760092-d6b48b00-20b0-11e9-9282-798b37c7dae8.png)
![24](https://user-images.githubusercontent.com/22629772/51760094-d7e5b800-20b0-11e9-8f75-072da99f6fd8.png)
![25](https://user-images.githubusercontent.com/22629772/51760097-d87e4e80-20b0-11e9-9898-91be407ea73b.png)
![26](https://user-images.githubusercontent.com/2656938/126886524-2fdeb32d-15be-44fa-b18c-9597daf76723.png)
![27](https://user-images.githubusercontent.com/22629772/51760105-dcaa6c00-20b0-11e9-8052-8a8db0303ed2.png)

#### Note: To transform the position unit [qc] to [degree] on the motor shaft:

Before reduction
```
encoder_pulse_number = 1000
quadrature_encoder_factor = 4

counts_per_revolution = encoder_pulse_number * quadrature_encoder_factor = 4000
```
After reduction
```
encoder_pulse_number = 1000
quadrature_encoder_factor = 4
gear_factor = 123

counts_per_revolution = encoder_pulse_number * quadrature_encoder_factor * gear_factor = 492000
```

Conversion equation:
```
qc = (492000 * degree) / 360
```