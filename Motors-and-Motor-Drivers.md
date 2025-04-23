# Types of Motors
https://learn.adafruit.com/adafruit-motor-selection-guide/types-of-motors

For most of our purposes, if you want a motor to move continuously you'll probably be using some kind of DC motor (or continuous servo motor). If you need positional control, you will use either a stepper motor or a servo motor. 

Note: there generally two types of servos: (1) "standard hobby" servos and (2) continuous servos, and they behave very differently. Generally, if you want positional control, use a standard hobby servo that has a limited range of motion (usually between 90 and 180 degrees). Continuous servos don't have positional control and you can only control speed. More info here:
https://www.sparkfun.com/servos

***

# DC Motor Drivers
General Notes: Be careful not to "hot plug" or "hot swap" with your DC motor drivers. Basically, ensure that external power is NOT connected to your circuit while tinkering. Whenever you're using external power, you need to be extra careful as various internal components can easily be destroyed during power surges. Arduinos and some other components may have short circuit protections, but they generally won't hold up to stronger voltages/higher powers. 

## L298N DC Motor Driver
![image](https://github.com/Templeton-STEM/Arduino-Resources/assets/170201299/bfe8b8c7-aba4-4d9a-85ac-b2fb30af2794)

Tutorial: https://lastminuteengineers.com/l298n-dc-stepper-driver-arduino-tutorial/

### Ciruit Diagram: 
![image](https://github.com/Templeton-STEM/Arduino-Resources/assets/170201299/146bea2d-5bd5-46d5-8292-8294b2e5c5f9)
*Note: the source voltage (where the 12V adapter is attached) will accept any voltage between 5 and 12V. 

# Stepper Motor Drivers
## A4988 Stepper Motor Driver
Tutorial: https://lastminuteengineers.com/a4988-stepper-motor-driver-arduino-tutorial/

### Key notes:

* **Power surge damage**: It is really easy to fry these motor drivers, so make sure you are careful and double-checked your circuit before connecting the power!
* **Capacitor**: To prevent damaging voltage spikes, a capacitor is needed across the power supply terminals. You'll need to use a capacitor with at least 47 μF. Be careful if you are using an electrolytic capacitor - they are polar, meaning the positive and negative connections matter. **If it's installed backwards it will explode**. 
* **Current Limiting**: These drivers have a small potentiometer used to set a current limit, so you don't fry your stepper motors. This will need to be set before actually using the stepper motor. There is a guide on how to configure this in the tutorial above. 
![image](https://github.com/Templeton-STEM/Arduino-Resources/assets/170201299/e3d8cd32-90dc-43e9-8156-64671ff60f25)


### Technical Specs:
* Max output voltage: 35 V
* Max current: 2 A

### Circuit Diagrams:

Current limiting circuit (method 1):

![image](https://github.com/Templeton-STEM/Arduino-Resources/assets/170201299/993666fe-6893-4557-8427-dc73b7c9e67b)

Working circuit:

![image](https://github.com/Templeton-STEM/Arduino-Resources/assets/170201299/97401123-29ee-4b9c-8589-1b65f1ac946a)

