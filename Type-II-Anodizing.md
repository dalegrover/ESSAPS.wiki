In this project, we are concerned with anodizing aluminum, primarily for color, and secondarily for wear resistance.

Type II anodizing has a porous layer of an aluminum oxide; the porosity allows the introduction of dyes, while the aluminum oxide itself is much harder than the underlying aluminum (or more commonly, an aluminum alloy).  For dyeing, a layer thickness of between 0.5 and 1 mil is typical, though it appears to be the case that dye can only penetrate to about 0.7 mil so anything more is wasted effort.

(1 mil = 0.001" = 25.4 microns)

(Type III, or "hard" anodizing, produces a thicker layer but is not suited to dyeing and also requires colder temperatures.  Type I uses chromic acid and is thinner than Type II.)

The layer is grown by immersing the workpiece in an acidic electrolyte; commonly a sulphuric acid solution, but other solutions such as sodium bisulfate can be used.  Current is then run through the workpiece and a second immersed electrode (usually aluminum or lead).  The workpiece is connected to the positive of the power supply and is therefore the anode (hence "anodizing"); the second electrode is the cathode and is connected to the negative of the power supply.

It is crucial that the workpiece (and the cathode) have good physical and electrical connection.  One approach to making attachments to the workpieces is using a capacitive-discharge welder to attach aluminum wire.  See the discussion of CDW elsewhere on this site.

(Note that prior to anodizing, the surface must be finished and thoroughly cleaned.  Look for "water-break" test, where if you see water beading into droplets on the surface, you know you have some contamination.  Anodizing will not cover any surface imperfections, nor will it work with any contamination, including finger prints, oils, etc.)

There are two competing processes at play in anodizing.  The first is the conversion of aluminum to an oxide of aluminum.  This is driven by the electrical current, with oxygen provided by the electrolysis (breakdown) of water which produces oxygen at the workpiece (anode).  (Hydrogen bubbles will be seen forming at the cathode.)  The second process is the dissolution of the forming layer by the acidic electrolyte.  At some point, the two processes will balance out, and no further useful layer growth will occur.  From what this author can determine, this point typically occurs at or a little above 0.001" (1 mil) for Type II anodizing, which is conveniently thick enough to permit dyeing.  Until this point, layer growth can be roughly estimated based on the "720 Rule".

The 720 Rule states that 720 amp-minutes of current per square foot of workpiece will produce 0.001" of anodic oxide.

Typical commercial current density is 12-20 amp per square foot (ASF).  The Low Current Density (LCD) method popularized by Caswell is much lower, around 4.5 ASF (see discussion and resources below).

Given the current density in ASF, the time in minutes for a thickness of T mils is
time (minutes) = 720 * thickness (mils) / currentDensity (ASF)

Example:  For a thickness of 0.7 mils with a (relatively low) current density of 4.5 ASF, we calculate
720 * 0.7 / 4.5 = 112 minutes

In Type II anodizing, the electrolyte is ideally kept at 64-68 degrees F (18-20 C).  (The cooler temperatures of Type III anodizing may be among the reasons Type III layer thickness can be much thicker.)  At high power (and higher current density), such as in commercial processing, it is necessary to actively cool the electrolyte.

The coating is the result of the conversion of aluminum to an oxide.  The coating thus builds both into the workpiece and out.  As a rough rule of thumb, a layer of oxide that is 1 mil thick will add 0.5 mil to the workpiece, the other 0.5 mil representing the workpiece aluminum that has been converted.  (Anodizing both sides of a sheet will obviously double this.)

As the coating thickness increases during anodizing, the resistance increases.  For a constant current power supply, the voltage will therefore increase until equilibrium is reached.

There is the idea that this resistance (inferred from the voltage) can be used to automatically detect when maximum thickness is reached.  The idea (see Paul Yursis, below) is that the resistance not only reaches a maximum, but then starts decreasing, so a Peak Anodizing Resistance (PAR) could therefore act as a direct indication that peak thickness has occurred, independent of other variables such as electrolyte concentration, temperature, etc.  (It does not appear that resistance is used in this way in commercial anodizing, nor does the idea of PAR appear to be used.)  In DIY anodizing, this could be very useful, since it may be more difficult to maintain consistency with the many variables involved such as temperature, pH, agitation, etc.

The PAR appears to be related to the current density; higher densities are associated with a lower PAR.  As well, PAR is influenced by alloy.

The software has a very rough table mapping current density to PAR, but this is very preliminary.

At least theoretically, we have two methods of determining the duration for anodizing; the first is the 720 rule which gives us an overall time.  The second is in monitoring the anodizing voltage (and hence, resistance of the oxide layer) and halting when the voltage (resistance) has reached a peak.

# Ramping

It apparently is common for commercial anodizers to ramp up the current in the first several minutes of the anodizing process.  The claim is that this produces a more uniform anodized layer on objects that have more complex features.

# Low Current Density Anodizing

I believe that Paul Yursis may have developed the Low Current Density (LCD) anodizing process popularized by Caswell.  The idea is to (radically) reduce the current from the industrial levels of 12-20 ASF to a level of around 3-6 ASF, with 4.5 being recommended.

The benefits from LCD anodizing include:
* lower current means less expensive power supply
* lower current reduces the maximum voltage (the claim is a maximum voltage of 15V at 6 ASF)
* no heat build up (i.e., no need for active cooling of the electrolyte)

However, simple application of the 720 rule shows the anodizing time with LCD will be much longer than at higher ASF.

If we combine the LCD process, the 720 rule, the idea of PAR, and ramping, we get the following requirements:
* constant-current power supply (a necessity for repeatable, quality results)
* rampable current over the first few minutes (may not be necessary for simple, flat parts)
* ability to monitor/plot voltage to detect a peak voltage (i.e., peak resistance)
* timing to halt based on the 720 rule

The power supply in the project attempts to address these goals, and include other features to simplify the process.

# Dyeing and Sealing

Once the oxide layer is grown, the workpiece can be dyed.  Anodizing dyes are readily available in small quantities (e.g., Caswell, Amazon).  Some household dyes such as "Rit" have also been used by DIY anodizers, but anodizing-specific dyes are probably well worth using.  Dyeing takes 5-12 minutes, often at 130 degrees F.  (The dyes will have a recommended procedure.)

After dye has been introduced into the pores, the workpiece is sealed.  Some solutions such as nickel acetate will seal the pores quickly, but boiling water does a great job (20-30 minutes).  The boiling water apparently converts the outer oxide layer into its hydrated form, which being more bulky seals up the pores.

# Resources

The "bible" of aluminum anodizing appears to be _The Surface Treatment and Finishing of Aluminum and Its Alloys_, 6th Edition, P.G. Sheasby and R. Pinner, ISBN: 0-904477-21-5, 0-904477-22-3, 0-904477-23-1.

However, the small-scale anodizer might benefit from some friendlier introductions, such as:

"Home Shop Anodizing - Without the Acid", Roger Taylor, The Home Shop Machinist, Jan/Feb 2021, pgs 60-65.  Discusses the use of sodium bisulfate as an alternative to sulfuric acid.  However, does not use a controllable constant-current power supply.  This article is based in large part on the post here:  http://www.observationsblog.com/sciencetechnologyexperiments/anodizing-and-dying-aluminum-without-battery-acid

There is a great overview of the entire process (surface prep, cleaning, anodizing, dyeing, sealing) at https://gordsgarage.wordpress.com/tag/low-current-density/  Note his use of a constant-current source, the 720 rule, and Low-Current Density anodizing.

Caswell's PDF on Low Current Density Anodizing is very useful:  https://www.caswellplating.com.au/LCD.pdf  In particular, the appendix calls for an intelligent circuit to monitor the voltage so as to shut off just after Peak Anodizing Resistance.

The 720 rule from the commercial anodizer perspective:  https://www.pfonline.com/articles/how-to-apply-the-720-rule-to-current-density-anodizing

There are some informative posts on small-scale anodizing on the following forums:

* https://forum.caswellplating.com/  Primarily small-scale anodizing
* https://www.finishing.com/letters/#2b  Forum aimed more at professional anodizers
* https://www.hobby-machinist.com/forums
* https://www.model-engineer.co.uk

Other general resources:
* https://captaincorrosion.com/handbook-of-anodizing
* https://www.finishing.com/faqs/anodizing.shtml

