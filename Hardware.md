# Welder Control:
To control the welder, a central control module will be used. A Sensorray 826 PCI I/O Card will be used to control the settings of the welder, based on the state of the weld. 

To control the current to the weld and the wire speed of the welder, two stepper motors have been fitted to the the manual control knows, and are connected to a motor driver module. The Sensorray board will be controlling the motor drivers using a sequence of rising and falling edges.

To allow the controller board to control at what time the welder is depositing and when it is not depositing, a relay with a transistor driver will be used. The Eagle schematic for this can be found [here](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/Relay%20Driver/Relay%20Driver.sch).
![](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/Relay%20Driver/Schematic%20Image.png)
The signal to that tells the controller will be coming from the CNC machine's I/O card. It is a switch type signal whicm means that when the signal is sent, an internal switch will be closed, causing what ever is on the input to be shown on the output. The CNC machine uses G-Code, and Linuix CNC allows outputs to be asserted when a particular G-Code instruction is executed. G1 and G0 are going to be used to tell the I/O card to close and open the switch, which will assert 5VDC to the input to the control module. The control module will assert an output high or low which will open or close the welder switch, turning the welder on and off.

The Sensorray 826 I/O card has three 50 pin connectors and a single 26 pin connector. To allow easy access to these pins, a breakout board with screw terminals has been made so that wires can easily be disconnected and switched. [Here](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/50_pin_breakout/Sensoray_Breakout.sch) is the link to the 50 pin board and [here](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/26_pin_breakout/Sensoray_Breakout_26.sch) is the 26 pin board.
![](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/26_pin_breakout/Board%20Image.png)
![](https://github.com/brandendriver/Capstone2015/blob/master/Schematics/50_pin_breakout/Board%20Image.png)

