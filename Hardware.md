# Welder Control:
To control the welder, a central control module will be used. A Sensorray 826 PCI I/O Card will be used to control the settings of the welder, based on the state of the weld. 

To control the current to the weld and the wire speed of the welder, two stepper motors have been fitted to the the manual control knows, and are connected to a motor driver module. The Sensorray board will be controlling the motor drivers using a sequence of rising and falling edges.

To allow the controller board to control at what time the welder is depositing and when it is not depositing, a relay with a transistor driver will be used. The Eagle schematic for this can be found [here](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/Relay%20Driver/Relay%20Driver.sch).
![](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/Relay%20Driver/Schematic%20Image.png)

