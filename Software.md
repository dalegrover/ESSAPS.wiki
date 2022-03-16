To reduce the cost of the user interface, a WiFi capable microcontroller module is used, a variation of the ESP-32 called the ESP-WROOM-32.  The module serves a web page that can be accessed from any smart phone or a computer.  The ESP-32 can be programmed in several different languages, but the C/C++ Arduino environment was picked as being well-documented and fairly easy for people to replicate on a variety of operating systems.

The main code is in essaps.ino.  The code is not necessarily pretty.  It is written as a state machine; this machine drives the web page served.  In turn, user interactions with the web page and events (such as discharging the CDW cap) drive the state machine.

A single web address is used, the contents varying by state.  A simple auto refresh every 5 seconds updates the page.

# Build / Install

Build the code using the Arduino IDE. Follow the directions to add the ESP32 support to Arduino from, for example, https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html It should then be possible to connect a USB cable to the ESP-32 and program it. Settings:

* Board: "ESP32 Dev Module"
* Upload Speed: "921600"
* CPU Frequency: "240MHz (WiFi/BT)"
* Flash Frequency: "80MHz"
* Flash Mode: "QIO"
* Flash Size: "4MB (32Mb)"
* Partition Scheme: "Default 4MB with spiffs (1.2MB APP/1.5MB SPIFFS)"
* Core Debug Level: "None"
* PSRAM: "Disabled" You may need to select the appropriate USB serial port.

You should be able to download the code like an Arduino board.

# Use

* Disconnect the CDW leads and safely clip them so they won't short.
* Connect the anodizing leads:  +/anode to the workpiece, -/cathode to the cathode.
* Turn on the anodizing power supply.
* Wait a moment for the WiFi to come on line.
* Connect to the WiFi server:  SSID of "Anodize5" (or similar), with a password of "987654321".
* You should see a page like:

![web page](https://github.com/dalegrover/ESSAPS/blob/main/images/webStartPage.jpg)

* Enter the total area (i.e., both sides of a sheet if both sides are exposed to the electrolyte) in square inches.
* Enter the current density.  4.5 ASF is a reasonable starting place.
* Enter the final thickness.  0.7 mils is a good thickness unless you have a different need.
* Enter ramp time in minutes.  3-5 minute ramp seems common.  Ramping only adds 1/2 the ramping time to the anodizing time, so it doesn't hurt anything to include.
* Click on the Calculate Below button to populate the fields below.

However, you can skip the top section and do the calculations yourself and enter the following:
* Current:  This is the actual current to be delivered, and is based on the total area and the requested current density in ASF.
* Ramp time:  Just repeated from above, in case you want to skip that step.
* Est. Total Time:  This is the 720 rule modified to include ramping.
* Est. PAR:  This is the estimated Peak Anodizing Resistance--which is a very rough estimate based on some of Paul Yursis' experiments.  It is based on the current density, but other factors (such as alloy) will play a part and are not included in this version.
* Est. V-peak:  This is the estimated peak voltage.  It is only as accurate as the PAR estimation.
* Enable the box for Delta V and enter a voltage to enable halting anodizing when the voltage has reached a peak and dropped by the entered voltage.  This is the idea of Peak Anodizing Resistance (voltage).
* Enable the box for the piezo to sound at the end of anodizing (either timed or Delta-V)

To start anodizing, click the "Go" button.

A box with a plot of voltage and current will be updated every 5 seconds.

Once the anodizing is complete, there is a button to display the logged voltage and current values in a CSV format that can be copied from the web page and pasted into a spreadsheet, for example, for plotting or other analysis.

See the code for To-Do's.