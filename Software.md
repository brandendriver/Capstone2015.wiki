# GUI Description

Our software will have a GUI in which the user can see real-time graphed data coming from the current and temperature sensors as well as see the current wire speed. The system should use this feedback to automatically adjust the weld and keep it in a state that can be considered a "good weld". Also included here will be manual overrides for the user to adjust the current and wire speed to their own desired result. Below is an initial GUI layout that we will be aiming for.

![GUI Layout example](https://github.com/brandendriver/Capstone2015/blob/master/Pictures/GUI_Layout.png)


# Control Software Description

The control program used was written in C and the platform used was Microsoft Visual Studio. For all the various programs and projects developed so far, visit [this page](https://github.com/brandendriver/Capstone2015/tree/master/Software/Code%20Projects/Projects). The process used to develop the main control program was to isolate each of the major DLLs provided by Sensoray and learn how to implement them to fit our needs. The main needs of our program were Analog and Digital IOs to connect the welder and CNC machine with the control board, Counters for encoder control, PWM to control the stepper motors, and use of the internal timer. Each of these functions was originally tested by itself before it was added to the main program. 


