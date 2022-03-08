A good physical and electrical connection must be made between the power supply positive and the workpiece.  For this project, up to 10-12A must reliably be carried.

Aluminum and titanium will not contaminate the electrolyte--however common wire materials like stainless steel, copper, etc., must be avoided.

It is common commercially to use titanium clips to clamp onto the workpiece.  Aluminum bolts with aluminum wire can also be used.  However, it is very important to have a tight, void-free connection, since the anodized layer will have a lot of resistance.  (Good connections are a common problem in home anodizing.)

In 2004, Paul Yursis ("fibergeek" on the Caswell Plating forums) developed a capacitor-discharge welder (CDW) eventually known as the "Sputwelder" (for the sound it made).  It allowed one to attach an aluminum wire to an aluminum workpiece by welding the wire with an energetic spark.  Caswell distributed the Sputwelder Type 5 Professional model ($250) and Type 6 Amateur Model ($150) for a year or two until Paul's death.

Paul provided some hints about the design, key amongst them being:
14-100 Joules (adjustable)
No transistors in the output--direct connection to the capacitor
50V maximum (most welds in the 25-35V range)
Used a "100 KHz pulse width modulated DC/DC converter"

For a standalone CDW, the charging and maintaining circuit would be the bulk of the design.  However, in the anodizing power supply we have a programmable constant-current supply with voltage feedback.  It is trivial to add some relays and be able to charge (and discharge) a large value capacitor for CDW.

Energy in a capacitor (measured in Joules, or watt-seconds) is
E=(C*V^2)/2

If we can supply 45V (reasonable for the prototype's 48V switcher plus regulator), the above formula gives us a capacitance of about 0.1F (or 100,000 uF) if we want 100 Joules of energy per discharge.

If we choose to charge at 1A, this should be around a 4.5 second charge-time.  (v(t)= (i*t)/C)  More than fast enough.  (The Sputwelder took 20 seconds.)  If it is not, the power supply can do 10A, so there is no problem.

The energy level is set by the voltage the capacitor is charged to.  Different levels may be appropriate to different gauges of aluminum wire.  The programmable power supply allows the current and peak voltage to be set easily.

We do include a discharge resistor so the capacitor is discharged when not in use for safety.

Right now the software allows you to either measure or enter the capacitance of the capacitor.  It conducts the measurement by charging from 0V at a known current.  Another advantage of having a programmable power supply.

Can you use a manual constant-current power supply to charge a capacitor for CDW?  Safety and convenience aside, it would be the same.  Here we have the microcontroller setting the energy level (via voltage).

Note that 50V is at the edge of what most people would consider a dangerous voltage.  However, it is backed by an extremely low impedance source of energy (100J), so extreme care must be exercised when using the CDW.  Proper eye protection is a must, along with all the normal precautions associated with sparks.
