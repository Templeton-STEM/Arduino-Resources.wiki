Technology will always have problems that need fixing. Troubleshooting is an essential skill when working with any technology, especially when tinkering with Arduino. Good troubleshooters know how to quickly and efficiently diagnose problems and find solutions. 

Here are some general tips for effective troubleshooting:
* Make a checklist of things that could possibly be going wrong
* Confirm piece-by-piece what already works, testing 1 thing at a time

It can help to categorize parts of your system:
![image](https://github.com/Templeton-STEM/Arduino-Resources/assets/170201299/79059f9f-f97a-41fb-aec2-7b1c4bf13d57)

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-c3ow{border-color:inherit;text-align:center;vertical-align:top}
.tg .tg-0pky{border-color:inherit;text-align:left;vertical-align:top}
</style>
<table class="tg"><thead>
  <tr>
    <th class="tg-c3ow"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#FFF;background-color:transparent">The Situation/Error</span></th>
    <th class="tg-c3ow"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">What’s likely wrong</span></th>
    <th class="tg-c3ow"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">What to do</span></th>
    <th class="tg-0pky"></th>
    <th class="tg-0pky"></th>
  </tr></thead>
<tbody>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">The </span><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">onboard green LED goes out</span><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent"> any time you plug in my Arduino</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">You have created a short circuit and the Arduino shut down to avoid destruction.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Disconnect your circuit and check carefully for short circuits/wiring mistakes.</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Cannot upload code</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error: “Exit 1”</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error:  “access to //COM7 denied” etc.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">The serial monitor is already open in some window and its use is blocking the upload.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Save and close other sketches you are not using, and close the serial monitor in your current window.</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error “no such file or directory”</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error cannot find “pitches.h” etc.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">A library file is missing and needs to be downloaded and installed</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Find and install the needed library using </span><a href="https://docs.arduino.cc/software/ide-v1/tutorials/installing-libraries"><span style="font-weight:400;font-style:normal;text-decoration:underline;color:#15C;background-color:transparent">this</span></a><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent"> tutorial.</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Cannot upload code</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error “no board selected”</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">You have not told the IDE what type of Arduino board it is connected to.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Under “Tools” find and select Arduino UNO.</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Cannot upload code</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Error “no port selected”</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">You have not told the IDE what COM port is being used to talk to the Arduino</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Under “Tools” find and select a port. If several are listed, start at the top and go down from there.</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Code uploads and runs but</span><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent"> LEDs not lighting up</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">LED is backward</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Flip the LED so that the longest leg is on the + side, and shortest leg is on the - side.</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Code uploads and runs but an</span><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent"> LED is not lighting up</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">LED is burned out</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Test the LED as follows:</span><br><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Use a corner of a breadboard to connect it in series with a 330Ω resistor (color code orange, orange, brown) then connect it to 5V and GND.</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Code seems to upload fine but circuit not working.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Incomplete circuit–components are mis-aligned on the breadboard</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Check the breadboard wire by wire, component by component for accuracy.</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Code seems to upload fine but circuit not working.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">A wire is damaged </span><span style="font-weight:400;font-style:italic;text-decoration:none;color:#000;background-color:transparent">(this is very unusual but not impossible)</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Check the resistance of each wire with a multimeter.</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Code seems to upload fine but </span><span style="font-weight:700;font-style:normal;text-decoration:none;color:#000;background-color:transparent">servo/stepper motor/LCD not working</span><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">.</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Wires are connected in the wrong order</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal;text-decoration:none;color:#000;background-color:transparent">Double check the pin connections (5V to VCC, GND to GND etc.)</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
</tbody></table>