Technology will always have problems that need fixing. Troubleshooting is an essential skill when working with any technology, especially when tinkering with Arduino. Good troubleshooters know how to quickly and efficiently diagnose problems and find solutions. 

Characteristics of effective troubleshooters:
* Knowing how to use search engine, what search terms to use, and efficiently scanning different troubleshooting resources.  
* Testing one thing at a time, and confirming what parts they know work
* An understanding of the different parts of their system: what each part does and how they fit together
* Knowing different troubleshooting techniques and when to use them. e.g. using a multimeter to test if they have a broken wire

# Types of Arduino Errors
It can help to categorize parts of your system to help understand where problems are coming from. It helps to know roughly what is already working, so you can quickly solve the problem. These sections are roughly in order of what you should make sure is already working.

1. If there is an issue with software or drivers, your computer may not be able to properly communicate with your Arduino. 
2. If you don't have the necessary libraries or they aren't installed properly, your code will not upload or work properly.
3. If there are errors in your code, you won't be able to upload or your code won't do what you want it to.
4. If your board is faulty or your USB cord is broken, you might get upload errors or parts of your system won't work.
5. If your circuit isn't wired correctly or your have broken/faulty components, everything else could be working but your system won't work as it should. 

## 1. Software and Drivers
These issues are related to the Arduino installation and the necessary drivers. If there are issues with your installation, your computer may not recognize an Arduino when it's plugged in or you may not be able to upload sketches to the Arduino. 

*Sometimes if you're using a non-UNO Arduino such as a Nano, you'll need to install drivers (you'll need admin privileges).

## 2. Libraries
If libraries are not installed or improperly installed, you'll end up with various errors:

https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use/common-library-problems

More info here: 

https://github.com/Templeton-STEM/Arduino-Resources/wiki/Libraries

## 3. Coding

If you have a syntax error, you will get an error code and your sketch won't compile. You can check the Arduino reference for info:

https://www.arduino.cc/reference/en/

If you don't have a syntax error and things still aren't working, you may have errors in your coding logic or structure. 

#### Diagnosing Coding Issues

* A good way to test that your code is working as it should is to insert various Serial.println() statements at different parts of your code. This way to can test that your code is doing what you intend it to do. 

## 4. Board and Connection

It's common to have a defective USB cord or Arduino board. You can easily test either by substituting it with a cord/board you know works. 

## 5. Circuitry and Components

If you're certain that everything else is working, you may have a faulty circuit or broken components. 

You can use a service such as [Wokwi.ca](https://wokwi.com/) to simulate your code and circuit to know for sure if you have broken components. 

# Common Arduino Error Codes

<table class="tg"><thead>
  <tr>
    <th class="tg-c3ow"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#FFF;background-color:transparent">The Situation/Error</span></th>
    <th class="tg-c3ow"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">What’s likely wrong</span></th>
    <th class="tg-c3ow"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">What to do</span></th>
  </tr></thead>
<tbody>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">The </span><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">onboard green LED goes out</span><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent"> any time you plug in my Arduino</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">You have created a short circuit and the Arduino shut down to avoid destruction.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Disconnect your circuit and check carefully for short circuits/wiring mistakes.</span></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Cannot upload code</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error: “Exit 1”</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error:  “access to //COM7 denied” etc.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">The serial monitor is already open in some window and its use is blocking the upload.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Save and close other sketches you are not using, and close the serial monitor in your current window.</span></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error “no such file or directory”</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error cannot find “pitches.h” etc.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">A library file is missing and needs to be downloaded and installed</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Find and install the needed library using </span><a href="https://docs.arduino.cc/software/ide-v1/tutorials/installing-libraries"><span style="font-weight:400;font-style:normal;text-decoration:underline;color:#15C;background-color:transparent">this</span></a><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent"> tutorial.</span></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Cannot upload code</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error “no board selected”</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">You have not told the IDE what type of Arduino board it is connected to.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Under “Tools” find and select Arduino UNO.</span></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Cannot upload code</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error “no port selected”</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">You have not told the IDE what COM port is being used to talk to the Arduino</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Under “Tools” find and select a port. If several are listed, start at the top and go down from there.</span></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Code uploads and runs but</span><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent"> LEDs not lighting up</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">LED is backward</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Flip the LED so that the longest leg is on the + side, and shortest leg is on the - side.</span></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Code uploads and runs but an</span><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent"> LED is not lighting up</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">LED is burned out</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Test the LED as follows:</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Use a corner of a breadboard to connect it in series with a 330Ω resistor (color code orange, orange, brown) then connect it to 5V and GND.</span></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Code seems to upload fine but circuit not working.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Incomplete circuit–components are mis-aligned on the breadboard</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Check the breadboard wire by wire, component by component for accuracy.</span></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Code seems to upload fine but circuit not working.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">A wire is damaged </span><span style="font-weight:400;font-style:italic;text-decoration:none;color:#000;background-color:transparent">(this is very unusual but not impossible)</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Check the resistance of each wire with a multimeter.</span></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Code seems to upload fine but </span><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">servo/stepper motor/LCD not working</span><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Wires are connected in the wrong order</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Double check the pin connections (5V to VCC, GND to GND etc.)</span></td>
  </tr>
</tbody></table>

# Where to find troubleshooting info and advice

* google.com
* Coding help websites and forums like https://stackoverflow.com/. Commonly, someone else has already had the same problem as you and already asked the internet for help. 
* Arduino Help Center: https://support.arduino.cc/hc/en-us