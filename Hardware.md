# Welder Control:
To control the welder, a central control module will be used. A Sensoray 826 PCI Express I/O Card will be used to control the settings of the welder, which will be determined by the state of the weld. 

To control the current to the weld and the wire speed of the welder, a stepper motor has been fitted to the manual control knob and is connected to a motor driver module. The Sensoray board will be controlling the motor drivers using a sequence of rising and falling edges.

Although the computer running the CNC and the computer with the control hardware and software are completely different machines, they are connected through several IO ports. The CNC machine uses G-code to route the path of the deposition, to determine the speed of the movement, as well as a myriad of other controls. Two of these G-code commands (G0 and G1) are connected to the control board. In G-code, G0 is a movement command which tells the CNC machine that no deposition is taking place, which allows the machine to move more quickly. When the G1 command takes over, the CNC slows down so as to make a more solid and consistent deposition. For more information on G-code, click [here](https://github.com/brandendriver/Capstone2015/raw/master/Documentation/Datasheets%20and%20Manuals/Gcode%20Description.pdf). The CNC sends both the G0 and G1 codes to the control board, which is connected to a relay switch which activates the wire feed on the welder. For the Eagle layout of the relay board, click [here](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/Relay%20Driver/Relay%20Driver.sch). The schematic of the relay board can be seen below.
![](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/Relay%20Driver/Schematic%20Image.png)


The Sensorray 826 I/O card has three 50 pin connectors and a single 26 pin connector. To allow easy access to these pins, breakout boards with screw terminals have been made so that wires can easily be disconnected and switched to allow interconnection between devices. [Here](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/50_pin_breakout/Sensoray_Breakout.sch) is the link to the 50 pin board and [here](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/26_pin_breakout/Sensoray_Breakout_26.sch) is a link to the 26 pin board.
![](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/26_pin_breakout/Board%20Image.png)
![](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/50_pin_breakout/Board%20Image.png)

