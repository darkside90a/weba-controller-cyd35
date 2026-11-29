# weba-controller-cyd35
Webasto Thermo Top V diesel parking heater controller based on a 3.5" Cheap Yellow Display

I have been looking for a simple way to occationally use my car's TT-V as a parking heater.<br>
Normally, is only a CAN-bus controlled auxiliary heater.<br>
A cable from the TT-V's W-bus outlet has been routed to the OBD2 connector's pin 7 (K-line) a long time ago, and I can control it via the Thermo Test sw. That solution is a bit cumbersome.

I found this project interesting after watching the video:<br>
https://www.youtube.com/watch?v=6zZjSFef4yA

My documentation for that project is found here:<br>
https://github.com/darkside90a/weba-controller-arduino
<br><br>
This was a starting point for a more modern variant, based on an ESP32-3248S035R Cheap Yellow Display.
<br>
With a little help from AI, code was ported from Arduino Mega to the CYD.<br>
The wbus.h library is not needed, as values used are implemented in the Weba-ESP32-3248S035R.ino sketch.
I know there are possibilities to expand code with more functions, but that was not my goal.
<br><br>
The case is based on:
<br>
https://www.printables.com/model/1830566-35-cyd-case-for-halehound
<br>
(Thank you Jost !)<br><br>
The Halehound CYD has connectors on different places than an ordinary CYD, so all 3 parts has been modified. Parts printed in PETG, 0.2 layer height, 40% infill.<br><br>
Other design details are found in the schematic (weba-controller-cyd35.pdf)<br><br>
Use at your own risk.<br>
Enjoy!

