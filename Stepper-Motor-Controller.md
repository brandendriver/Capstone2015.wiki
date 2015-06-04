**Controller:** KL-5056

**Motor:** KL23H2100-35-4B

The stepper motor controller is used to control a motor that adjusts the wire speed knob on the welder. From the Sensoray 826, there are two digital signals that control how much and in which direction the motor turns. To tell the motor two turn, a PWM signal with a 50% duty cycle is used. The frequency determines the speed of rotation. The direction signal is either a high or low 5V signal that will turn the motor clockwise or counterclockwise. The controller also has a programmable step resolution, which is either defined in software, or by using the DIP switched located on the side of the controller. Further documentation on the controller can be found here. 

The motor is coupled to the wire speed adjustment knob via a PVC cylinder, which have elevated surfaces where the limits of the knob are. Shown below, are switches that get triggered if the motor turns too far. The limit switches are connected to the enable pin of the motor controller, so that if the motor accidentally turns too far, it will disable its self and it will not damage the knob on the welder. An additional switch is added to the PVC cylinder, which is used as a reference position 


_Stepper Motor Controller_
![](https://github.com/brandendriver/Capstone2015/blob/master/Pictures/IMG_5518.JPG?raw=true)