A relay was used to interface the Sensoray 826 with the welder. A relay provides isolation from any harmful voltage spike that occurs on the welder’s circuit. It also acts as a mechanical switch, which is the same as the trigger on the welder gun itself. It is unknown what type of signal is passed through the welder switch weather its DC, or AC the relay will on act differently, as a transistor might. The interface circuit includes a transistor drive circuit that switches an 8V supply (which comes from a wall wart power supply) across the coil of the relay on and off. This module also includes LEDs to indicate what state the CNC machine is currently in. A schematic and an image of the final module can be seen below. 

There were some issues with the relay module, where were that the Sensoray 826 has internal 10k pull up resistors, and when the machine powers up, the active low DIO pins are initialized to a 0-state, which means that the voltage is high on the pin. When connected to the welder, this meant that when there was not any code being executed the welder would be activated. To remedy this issue, an inverter was placed on the input.


_Relay Module Schematic_
![](https://github.com/brandendriver/Capstone2015/blob/master/Pictures/Relay%20Module%20Schematic.png?raw=true)

_Relay Module Board Layout_
![](https://github.com/brandendriver/Capstone2015/blob/master/Pictures/Relay%20Board%20Layout.png?raw=true)

_Final Relay Module_
![](https://github.com/brandendriver/Capstone2015/blob/master/Pictures/IMG_5511.JPG?raw=true)
