![inside anodizing power supply](https://github.com/dalegrover/ESSAPS/blob/main/images/AnodizeInside.jpg)
The components were picked to create a low-cost power supply capable of anodizing small batches in an automated way.  (Here "low-cost" is under $100, not including case or capacitor-discharge welding.)  All the components are available via online sources like Amazon and Digikey.

A switching power supply provides power inexpensively.  12A is sufficient for 12 ASF for 1 sq ft of workpiece; at low current density (e.g., 4.5 ASF), 10A is sufficient for more than 2 sq ft.  36V gives plenty of headroom for the constant current / constant voltage regulator; 24V could be tried but may be a bit too low for some applications.  A 480W 10A 48V supply also supports capacitor discharge welding, and is used in the current prototype.  However, with a larger but lower voltage capacitor, 36V may be a sweet spot.  (10A 36V 360W power supply, about $30 on Amazon.)

Instead of designing a whole new programmable constant-current (CC) source, a CC/CV buck regulator was found that supports bidirectional communication--that is, one can set and query values using a serial port.  The DPS5015 (50V/15A) or DPS5020 (50V/20A) connects to the output of the switching power supply and provides a graphics display and interface to manually set voltage and current.  It can also be controlled via the ModBus protocol over a serial port.  (Around $50-$55.)  _Note that the DPS3012 will not work--it lacks the communication port._

The final module is the microcontroller.  While it apparently is possible to reprogram the microcontroller in the DPS5015, which already has a graphic display and interface buttons and knobs, a simple version change by the manufacturer could cause complications.  Using a separate microcontroller insulates from any version changes to the DPS5015.  To reduce the user interface cost, a WiFi enabled module, the ESP-WROOM-32, was picked so the user interacts via a web page served by the anodizing power supply.  This also allows the device to generate plots and to upload data collected during the anodizing run.  While the ESP32 is not supported out of the box in the Arduino environment, it is relatively easy to add support using the built-in boards manager.

![schematic / wiring diagram anodizing power supply](https://github.com/dalegrover/ESSAPS/blob/main/images/AnodizerV4.png)
[Schematic in PDF.](https://github.com/dalegrover/ESSAPS/blob/main/images/AnodizerV4.pdf).

A small switching 5V 1A power supply provides power for the ESP-32, the piezo module, and (if CDW is supported) the relay module.

The 100 ohm 10W power resistor should be sufficient for a 0.1F capacitor.  They are typically allowed a large power surge for short periods.  Using a larger capacitor (e.g., for a lower voltage system, such as 36V), you'll want to check the surge rating.

The schematic shows two options--anodizing only (upper dashed box), or anodizing plus CDW (lower dashed box).

The box is an 18 or 20 gauge steel enclosure plasma cut, bent, spot welded, and power coated.  Rivnuts provide mounting for a side panel (plastic)  The ESP-32 module being used does not have a connection for an external antenna, so some provision must be made for a WiFi signal--hence the plastic side panel.

The Fusion 360 file for the enclosure is [here](https://github.com/dalegrover/ESSAPS/blob/main/images/Anodizer%20Enclosure%20V1%20v21.f3d).

A flattened PDF of the enclosure is at [enclosure sheet metal](https://github.com/dalegrover/ESSAPS/blob/main/images/AnodV1Final.pdf)

**Important note--the above model and PDF have the opening for the DPS5015 display as too wide.  It should be narrowed.**

Filters are present on both the fan and the intake.

It is handy to mount the PCB for the DPS5015 module, the ESP-32, relay module, piezo module, and power resistor on a sub-panel.  This allows wiring at the benchtop, and then mounts with just a few screws.  Rivnuts provide built-in spacing.

A cable gland is used for the CDW leads so there's a low resistance connection directly to the capacitor.

This is probably not a project to tackle if this is your first electronic fabrication project.  High voltages are present internally, and the capacitor stores a lot of energy that can be discharged very quickly.

These plans are provided as-is with absolutely no warranty of any sort.  Construction and use is purely at the risk of the user.