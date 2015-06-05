## Control Software Description

The control program used was written in C and the platform used was Microsoft Visual Studio. For all the various programs and projects developed so far, visit our [Projects Page](https://github.com/brandendriver/Capstone2015/tree/master/Software/Code%20Projects/Projects). The process used to develop the main control program was to isolate each of the major DLLs provided by Sensoray and learn how to implement them to fit our needs. The main needs of our program were Analog and Digital IOs to connect the welder and CNC machine with the control board, Counters for encoder control, PWM to control the stepper motors, and use of the internal timer was used to keep track of different loops in the program. Each of these functions was originally tested by itself before it was added to the main program. 

Once we got each function working by itself, we then brought them all together in the main program. This was accomplished by following our flowchart of the main program. As we walked through each step of the flowchart, we looked back at the function being called at that point and rewrote the function to fit the needs of the main program. Many of the programs we wrote to test each function was much longer than the equivalent function in the main program. 


## Software Step-through
The program begins by asking the user to disconnect the grounding cable of the welder and waits for an input from the user confirming this task is complete. Upon receiving that input the machine then calibrates the wire feed speed by running a PWM procedure to turn the stepper motor until the system sees that the homing switch is triggered. The program then turns on the welder's gun to feed wire while measuring the wire speed and sets the average of those wire speeds as the new home offset.

The next step of the program asks the user to input the speed at which the CNC machine will be running, given in inches per second. It uses this value to find a corresponding nominal wire speed in an array of nominal wire speeds found via testing and sets the welder to that wire speed . The program then waits for a signal from the CNC machine confirming that it has switched from relocation mode to deposition mode. Once the system sees that we have reached deposition mode, it stops the CNC movement and makes sure the welder is not triggered, in order to check the temperature of the base plate. If the base plate's temperature is too low, the system will pause and wait for a torch to heat the base plate up to above a given threshold value. 

Upon completion of the torch routine, the system enters the main loop. This begins by reading a timestamp from the 826's onboard timestamp generator, given in microseconds. This value will be used to keep track of how long the machine has been in deposition mode. The system then starts the welder and runs a check for spikes in the current as seen by the Current Sensor. If no spikes are detected, the system will end the program and return an error report. If spikes are detected, the program moves on and continues the CNC's movement and checks to make sure the system is still in deposition mode. If the CNC machine is still in deposition mode at that time, it moves on to take measurements of 1) the number of "peaks" seen by the current sensor, 2) the temperature of the weld's base plate, and  3) the incremental encoder used to measure wire speed.  While taking these measurements, the system also checks and updates the movement mode provided by the CNC in order to avoid issues with the system trying to deposit while in relocation mode.

At the end of checking all sensor measurements, the system begins comparing the observed values with the pre-programmed threshold values. The first check is to make sure that the current plate temperature is at an acceptable value . If the temperature has fallen or risen too far, the whole system stops , and runs the torch routine before starting the system back at the initial timestamp read. If the temperature is at an acceptable value, the average droplet spacing is checked against a nominal value found through testing. If the error between the two values is greater or less than 80%, the system terminates with an error, asking the user to double check that the entire system is working. The last check is to see if the droplet spacing is greater or less than a 10% tolerance, and if so the system makes an appropriate proportional adjustment to the wire speed before continuing on .


## GUI Description

Originally, one of our goals was to have a GUI with a live feed of the status of the weld. A good amount of work was put into this, but as the end of the project neared, we turned our focus to control program itself. It was decided as a group that the program controlling the process was far more important than a GUI to display what the control program was doing. A GUI now falls under that category of possible work to be done in the future. Following is an example of what our GUI layout would have looked like.

![GUI Layout example](https://github.com/brandendriver/Capstone2015/blob/master/Pictures/GUI_Layout.png)




