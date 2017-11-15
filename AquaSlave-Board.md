The AquaSlave is the hardware used for controlling the peltier device, this is a real photo of the board manufactured.
![board image](https://github.com/paulorb/AquaTemp/blob/master/boardv1.jpg)

**Pins Description**

-POWER - 12V expected

-TEMP_SENSOR - Compatible with DS18B20 temperature sensor

-PCFAN - Compatible with Computer PC Fans (3 wires) 1 Wire for RPM

-PELTIER - 12V Peltier (Thermoelectric Device)

-TWI and TWI1 - Used to connect to Arduino or  other AquaSlave (up to 255 devices)

-ICSP - Used to program the microcontroller firmware ATMEGA-8

**Buttons and switches**

-Reset Button - reset the microcontroller

-Switch (Slave Address) SW1 - Select a Slave Address for the AquaSlave (1 to 254) (Binary swich)
