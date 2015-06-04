**Part Number:** Mesa THC A-D

The PWM controller is a voltage to frequency converter. It is used to externally start and stop the CNC machine. The voltage input of the PWM controller is connected to a digital output of the Sensoray 826. To stop the CNC Machine, a 5V signal is send and to stop it is 0V. The CNC machine is initialized to use this 5V signal in the .HAL file associated with that machine. In fact the voltage on that pin can be anywhere between 0V and 5V for further external control of the welder, however in the scope of this project, only a high or low signal needs to be sent.

_PWM Control Module_
![](https://github.com/brandendriver/Capstone2015/blob/master/Pictures/IMG_5519.JPG?raw=true)
