To reduce the cost of the user interface, a WiFi capable microcontroller module is used, a variation of the ESP-32 called the ESP-WROOM-32.  It can be programmed in several different languages, but the C/C++ Arduino environment was picked as being well-documented and fairly easy for people to replicate on a variety of operating systems.

The main code is in essaps.ino.  It is not necessarily pretty.  It is written as a state machine; this machine drives the web page served.  In turn, user interaction with the web page drives the state machine.

A single web address is used, the contents varying by state.  A simple auto refresh every 5 seconds updates the page.

# Use

Disconnect the CDW leads and safely clip them so they won't short.
Connect the anodizing leads:  +/anode to the workpiece, -/cathode to the cathode.
Turn on the anodizing power supply.
Wait a moment for the WiFi to come on line.
Connect to the WiFi server:  SSID of "Anodize5" (or similar), with a password of "987654321".
You should see a page like:
![web page](https://github.com/dalegrover/ESSAPS/blob/main/images/webFirstPage.jpg)
