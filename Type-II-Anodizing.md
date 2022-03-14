In this project, we are concerned with anodizing aluminum, primarily for color, and secondarily for wear resistance.

Type II anodizing has a porous layer of an aluminum oxide; the porosity allows the introduction of dyes, while the aluminum oxide itself is much harder than the underlying aluminum (or more commonly, an aluminum alloy).  For dyeing, a layer thickness of between 0.5 and 1 mil is typical, though some claim the dye can only penetrate to about 0.7 mil so anything more is wasted effort.

(1 mil = 0.001" = 25.4 microns)

(Type III, or "hard" anodizing, produces a thicker layer but is not suited to dyeing and also requires colder temperatures.  Type I uses chromic acid and is thinner than Type II.)

Once the oxide layer is grown, the workpiece can be dyed.  Anodizing dyes are readily available in small quantities (e.g., Amazon, Caswell).  Some dyes such as "Rit" have also been used, but anodizing-specific dyes are probably well worth using.  Dyeing takes 5-12 minutes, often at 130 degrees F.

After dye has been introduced into the pores, the workpiece is sealed.  Some solutions such as nickel acetate will seal quickly, but boiling water does a great job (20-30 minutes).  The boiling water apparently converts the outer oxide layer into its hydrated form, which being more bulky seals up the pores.

Returning to the oxide layer itself, the layer is grown by immersing the workpiece in an acidic electrolyte; commonly a sulphuric acid solution, but other solutions such as sodium bisulfate can be used.  Current is then run through the workpiece and a second immersed electrode (usually aluminum or lead).  The workpiece is connected to the positive of the power supply and is therefore the anode (hence "anodizing"); the second electrode is the cathode and is connected to the negative of the power supply.

There are two competing processes at play in anodizing.  The first is the conversion of aluminum to an oxide of aluminum.  This is driven by the electrical current, with oxygen provided by the electrolysis (breakdown) of water which produces oxygen at the workpiece (anode).  (Hydrogen bubbles will be seen forming at the cathode.)  The second process is the dissolution of the forming layer by the acidic electrolyte.  At some point, the two processes will balance out, and no further useful layer growth will occur.  From what this author can determine, this point typically occurs at around 0.001" (1 mil) for Type II anodizing, which is conveniently thick enough to permit dyeing.  Until this point, layer growth can be roughly estimated based on the "720 Rule".

The 720 Rule states that 720 amp-minutes of current per square foot of workpiece will produce 0.001" of anodic oxide.

Typical commercial current density is 12-20 amp per square foot (ASF).  The Low Current Density (LCD) method popularized by Caswell is much lower, around 4.5 ASF.  The lower current takes longer, but obviously requires a smaller power supply, and heats the electrolyte less.

Given the current density in ASF, the time in minutes for a thickness of T mils is
time (minutes) = 720 * thickness (mils) / currentDensity (ASF)

Example:  For a thickness of 0.7 mils with a (relatively low) current density of 4.5 ASF, we calculate
720 * 0.7 / 4.5 = 112 minutes

In Type II anodizing, the electrolyte is ideally kept at 70 degrees F.  (The cooler temperatures of Type III anodizing may be the reason Type III layer thickness can be much thicker.)  At high power (and higher current density), such as in commercial processing, it is necessary to actively cool the electrolyte.

The coating is the result of the conversion of aluminum to an oxide.  The coating thus builds both into the workpiece and out.  As a rough rule of thumb, a layer of oxide that is 1 mil thick will add 0.5 mil to the workpiece, the other 0.5 mil representing the workpiece aluminum that has been converted.  (Anodizing both sides of a sheet will obviously double this.)

As the coating thickness increases during anodizing, the resistance increases.  For a constant current power supply, the voltage will therefore increase.  However, especially at low current density, it is observed that the resistance reaches a peak (which it is claimed corresponds to a maximum coating thickness), and then begins to drop.  This Peak Anodizing Resistance (PAR) could therefore act as a direct indication that peak thickness has occurred, independent of other variables such as electrolyte concentration, temperature, etc.

The PAR appears to be related to the current density; higher densities are associated with a lower PAR.  As well, PAR is influenced by alloy.

(The software has a very rough table mapping current density to PAR, but this is very preliminary.)

It thus appears we have two methods of determining the duration for anodizing; the first is the 720 rule, and a simple timer.  The second is in monitoring the anodizing voltage (and hence, resistance of the oxide layer) and halting when the voltage (resistance) has reached a peak.