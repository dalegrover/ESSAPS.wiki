# An Experimental Small-Scale Anodizing Power Supply
![Anodizing Power Supply Front view](https://github.com/dalegrover/ESSAPS/blob/main/images/AnodizeFront.jpg)
## Overview
The goal of this project is to create an automated power supply to support small-scale anodizing. By “small-scale”, the output is in the range of 10-15A; this is sufficient for anodizing surfaces of around 1 ft^2 at 12 ASF (amp per sq. ft), or up to around 3 ft^2 at “low current density” (LCD) rates of about 4.5 ASF. The user interface is via a web page served over WiFi. The pages are simple HTML--no Javascript, etc.

The power supply is automated and performs the following:

* Given ASF, surface area, ramp time, and target thickness, calculates current, total time, estimated peak voltage, and estimated peak resistance.
* Ramps up the constant current to the target current.
* Stops the current and signals the operator if the time is up or (if enabled) a decrease in resistance is detected (i.e., peak anodizing resistance or PAR). The latter has been claimed by some to provide a much more reliable method of maximizing layer thickness independent of electrolyte condition, temperature, etc.
* Generates plots in real time of the voltage and current.
* Generates numeric data points for voltage and current (can be copied to a spreadsheet for analysis or plotting).
* By adding a large-valued capacitor and a few low-cost components, the power supply can act as a wire-bonder for bonding aluminum wire to objects to be anodized (i.e., Capacitor-Discharge Welding or CDW, also known in some circles as "sput welding").

This device doesn't do anything that a constant-current power supply plus an attentive person with a calculator can't do. But, it will do the ramping, timing, and peak resistance detection autonomously, freeing the operator to do other things.

**Warning: This process involves powerful chemicals, high voltage, and the discharge of very high current. It is critical to use all appropriate safety measures when using this device and process. The author is not a professional anodizer and may be unaware of other hazards. Consult a professional before using. Any use is at your own risk.**

## [Type II Anodizing Overview](https://github.com/dalegrover/ESSAPS/wiki/Type-II-Anodizing)
## [Hardware](https://github.com/dalegrover/ESSAPS/wiki/Hardware)
## [Software](https://github.com/dalegrover/ESSAPS/wiki/Software)
## [Capacitor Discharge Welding Option](https://github.com/dalegrover/ESSAPS/wiki/Capacitor-Discharge-Welding-Option)