# An Experimental Small-Scale Anodizing Power Supply

## Anodizing
In this project, we are concerned with anodizing aluminum, primarily for color, and secondarily for wear resistance.

The so-called Type II anodizing has a porous layer of an aluminum oxide; the porosity allows the introduction of dyes, while the aluminum oxide itself is much harder than the underlying aluminum (or more commonly, an aluminum alloy).  (Type III, or "hard" anodizing, produces a thicker layer but is not suited to dyeing and also requires colder temperatures.)

The layer is grown by immersing the workpiece in an acidic electrolyte; commonly a sulphuric acid solution, but other solutions such as sodium bisulfate can be used.  Current is then run through the workpiece and a second immersed electrode (usually aluminum or lead).  The workpiece is connected to the positive of the power supply and is therefore the anode (hence "anodizing"); the second electrode is the cathode and is connected to the negative of the power supply.

There are two competing processes at play in anodizing.  The first is the conversion of aluminum to an oxide of aluminum.  This is driven by the electrical current, with oxygen provided by the electrolysis (breakdown) of water which produces oxygen at the workpiece (anode).  (Hydrogen bubbles will be seen forming at the cathode.)  The second process is the dissolution of the forming layer by the acidic electrolyte.  At some point, the two processes will balance out, and no further useful layer growth will occur.  From what the author can determine, this point typically occurs at around 0.001" (1 mil) for Type II anodizing.  Until this point, layer growth can be roughly estimated based on the "720 Rule".

The 720 Rule states that 720 amp-minutes of current per square foot of workpiece will produce 0.001" of anodic oxide.

Typical commercial current density is 12-20 amp per square foot (ASF).  The Low Current Density (LCD) method popularized by Caswell is much lower, around 4.5 ASF.  The lower current takes longer, but obviously requires a smaller power supply, and heats the electrolyte less.

Given the current density in ASF, the time in minutes for a thickness of T mils is
time (minutes) = 720 * thickness (mils) / currentDensity (ASF)

Example:  0.7 mils, 4.5 ASF
720 * 0.7 / 4.5 = 112 minutes



(The cooler temperatures of Type III anodizing may be the reason Type III layer thickness can be much thicker.)

In Type II anodizing, the electrolyte is ideally kept at 70 degrees F.