Technology will always have problems that need fixing. Troubleshooting is an essential skill when working with any technology, especially when tinkering with Arduino. Good troubleshooters know how to quickly and efficiently diagnose problems and find solutions. 

Here are some general tips for effective troubleshooting:
* Make a checklist of things that could possibly be going wrong
* Confirm piece-by-piece what already works, testing 1 thing at a time

It can help to categorize parts of your system:
![image](https://github.com/Templeton-STEM/Arduino-Resources/assets/170201299/79059f9f-f97a-41fb-aec2-7b1c4bf13d57)

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-9e8f9d10-7fff-a6cb-3d85-aa570e4e4382"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:3pt;"><span style="font-size:26pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Common Arduino Errors</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:16pt;"><span style="font-size:15pt;font-family:Arial,sans-serif;color:#666666;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">And how to fix &lsquo;em real quick</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
The Situation/Error | What’s likely wrong | What to do
-- | -- | --
The onboard green LED goes out any time you plug in my Arduino | You have created a short circuit and the Arduino shut down to avoid destruction. | Disconnect your circuit and check carefully for short circuits/wiring mistakes.
Cannot upload codeError: “Exit 1”Error:  “access to //COM7 denied” etc. | The serial monitor is already open in some window and its use is blocking the upload. | Save and close other sketches you are not using, and close the serial monitor in your current window.
Error “no such file or directory”Error cannot find “pitches.h” etc. | A library file is missing and needs to be downloaded and installed | Find and install the needed library using this tutorial.
Cannot upload codeError “no board selected” | You have not told the IDE what type of Arduino board it is connected to. | Under “Tools” find and select Arduino UNO.
Cannot upload codeError “no port selected” | You have not told the IDE what COM port is being used to talk to the Arduino | Under “Tools” find and select a port. If several are listed, start at the top and go down from there.
Code uploads and runs but LEDs not lighting up | LED is backward | Flip the LED so that the longest leg is on the + side, and shortest leg is on the - side.
Code uploads and runs but an LED is not lighting up | LED is burned out | Test the LED as follows:Use a corner of a breadboard to connect it in series with a 330Ω resistor (color code orange, orange, brown) then connect it to 5V and GND.
Code seems to upload fine but circuit not working. | Incomplete circuit–components are mis-aligned on the breadboard | Check the breadboard wire by wire, component by component for accuracy.
Code seems to upload fine but circuit not working. | A wire is damaged (this is very unusual but not impossible) | Check the resistance of each wire with a multimeter.
Code seems to upload fine but servo/stepper motor/LCD not working. | Wires are connected in the wrong order | Double check the pin connections (5V to VCC, GND to GND etc.)

</div><br /></b><!--EndFragment-->
</body>
</html>Common Arduino Errors
And how to fix ‘em real quick
The Situation/Error
What’s likely wrong
What to do
The onboard green LED goes out any time you plug in my Arduino
You have created a short circuit and the Arduino shut down to avoid destruction.
Disconnect your circuit and check carefully for short circuits/wiring mistakes.
Cannot upload code
Error: “Exit 1”
Error:  “access to //COM7 denied” etc.
The serial monitor is already open in some window and its use is blocking the upload.
Save and close other sketches you are not using, and close the serial monitor in your current window.
Error “no such file or directory”
Error cannot find “pitches.h” etc.
A library file is missing and needs to be downloaded and installed
Find and install the needed library using [this](https://docs.arduino.cc/software/ide-v1/tutorials/installing-libraries) tutorial.
Cannot upload code
Error “no board selected”
You have not told the IDE what type of Arduino board it is connected to.
Under “Tools” find and select Arduino UNO.
Cannot upload code
Error “no port selected”
You have not told the IDE what COM port is being used to talk to the Arduino
Under “Tools” find and select a port. If several are listed, start at the top and go down from there.
Code uploads and runs but LEDs not lighting up
LED is backward
Flip the LED so that the longest leg is on the + side, and shortest leg is on the - side.
Code uploads and runs but an LED is not lighting up
LED is burned out
Test the LED as follows:
Use a corner of a breadboard to connect it in series with a 330Ω resistor (color code orange, orange, brown) then connect it to 5V and GND.
Code seems to upload fine but circuit not working.
Incomplete circuit–components are mis-aligned on the breadboard
Check the breadboard wire by wire, component by component for accuracy.
Code seems to upload fine but circuit not working.
A wire is damaged (this is very unusual but not impossible)
Check the resistance of each wire with a multimeter.
Code seems to upload fine but servo/stepper motor/LCD not working.
Wires are connected in the wrong order
Double check the pin connections (5V to VCC, GND to GND etc.)








































