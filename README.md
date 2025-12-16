## Summary

**FEB 7 2021 UPDATE:** Prototype works with the files you can download! However, there is a list of small and large problems that need addressing. Everything except the bed work very well, the bed with magnetic, kinematic couplings is trouble.

**So first of all, I want to state that this is in the process of being prototyped currently and I will be documenting that process on my Instagram at @edwardmakesthings.**
I'm about 90% sure it will work as-is because I've designed redundancies, but for now I would recommend to wait on building it.
The toolchanger is also not yet shown here because I am focusing on getting the structure figured out before I get that designed. There are A LOT of fairly novel ideas being tested in this printer that I've never done, so I need to take it step by step.

If you're interested in working on this project with me, reach out! It is a lot of work for one person.

## The Mythos Ecosystem

What if you could design your own 3D printer to suit your own needs, but without using design software? What if you built a printer using linear rod and later decided you wanted to swap to linear rails on all axes? Want to test out a belt driven z axis and be able to easily switch to a screw style if you don't like it? What if you wanted to go further and actually convert a Prusa style (bedslinger) cartesian printer to an Ultimaker style (cube) cartesian printer while reusing as many parts as you can manage?

The Mythos ecosystem is designed with that in mind. It is an open-source 3D printing design system that allows you to design your own printer. Through the use of standardized parts, modular design, and a lot of foresight, the Mythos ecosystem (in time) should allow you to build or convert a printer in almost any way you could ever need. This is a huge task to develop, but I think it will be worth it.

The Lycan is designed to be the most modular of the possible printers. It uses 500mm 2040 and 2060 extrusion that hasn't been cut so it can be cannibalized easily later if desired.

## Lycan Printer Features

### Magnetic, Kinematically Coupled Print Bed (with redundancy)

I've been seeing these appear on other printers recently, but I believe this will be the first on a Prusa-style printer. There are a few features of it that are perhaps unusual:

-   The mounts all have adjustable height that is independent from the bed itself. This means you could lift the bed entirely off, put it back on, and it should stay level.
-   Speaking of level: because the kinematic mount in the back is centred, you should theoretically only need to adjust the front two mounts to level your bed vs the usual four.
-   Magnets are being tested to secure the bed to the gantry. Assuming I don't have temperature issues, this will also allow you to easily remove the bed.
-   M5 button head bolts are being used as the "balls" and two M3 bolts are being used as the track... because why not? They're easier and cheaper to source than ball screws and steel pins, and with the M3 bolts covered in tape (what I'm testing) they should be adequately smooth for this purpose.
-   If problems arise for whatever reason from using the kinematic bed then the gantry is also designed to hold a bed using the spring method.

### Printer Bed Wiring Cover + Connector

I got this idea from Jon of ProperPrinting. His implementation is excellent. However, I wanted to design something which may be more approachable by using standardized parts. This is still being tweaked, but currently I'm using an XT60 and JST SM Connector to create what would act as a plug for the printer bed.

### Toolchanger

I have a novel idea for a toolchanger which can operate on a Prusa-style printer vs a CoreXY one. For now I am running a Hemera extruder, but will design this properly once I have the rest of the printer running.

### Belt or Screw Driven Z Axis

It is up to you whether you want to run your gantry up and down using belts or screws in this design.

### A e s t h e t i c s

My background is as a designer, so while the function is paramount, I have been designing everything to also look great (I think).

## Modules Designed - January 1 2021

### Prusa-style Cartesian (Bedslinger)

**Extruder Carriage**

-   E3D Hemera + 5015 Cooling Fan (Optional: BLTouch, Duet Rotating Magnet Filament Sensor)

**Print Bed**

-   200x300 Print Bed (can use magnetic kinematic mount with the redundancy of 4-corner spring mounting. As long as it has 6 holes, the bed wiring plug works)
-   200x200 Print Bed (not ideal, would have to use standard 4-corner spring mounting instead of kinematic mount and doesn't currently have compatibility with bed wiring plug)

**X Axis Motion**

-   Linear Rail

**X Axis Motor**

-   40mm to 72mm NEMA17

**Y Axis Motion**

-   Linear Rail

**Y Axis Motor**

-   63mm NEMA17

**Z Axis Motion**

-   Linear Rail + Belt (3:1 gearing ratio, 60t to 20t gear)
-   Linear Rail + Leadscrew

**Z Axis Motor**

-   40mm to 63mm NEMA17

**Electronics**

-   Duet Wifi + Duex
-   Mean Well SE-450

**Screen**

-   PanelDue

## To Do

If there is something you'd like to see, let me know. This is a list of what I have in mind for now.

-   Assembly Manual
-   Bill of Materials (BOM)

### Prusa-style Cartesian (Bedslinger)

**Extruder Carriage**

-   Toolchanger (This is high priority once the rest of the printer development is stabilized)

**Print Bed**

-   200x200 Print Bed (while I mentioned this will work, I want to design it properly to work with the plug and kinematic mount)
-   300x300 Print Bed
-   400x400 Print Bed

**X Axis Motion**

-   Linear Rod
-   V-Slot

**Y Axis Motion**

-   Linear Rod
-   V-Slot

**Y Axis Motor**

-   40mm NEMA17
-   48mm NEMA17

**Z Axis Motion**

-   Linear Rod + Belt (3:1 gearing ratio, 60t to 20t gear)
-   Linear Rod + Leadscrew
-   V-Slot + Belt (3:1 gearing ratio, 60t to 20t gear)
-   V-Slot + Leadscrew

**Electronics**

-   Generic Mounts for boards
-   Generic Mounts for power supplies
-   MKS Base mount
-   Other Power Supply mounts

**Screen**

-   Generic Mount for Screen
-   RepRap Discount Screen

### E3D Toolchanger Style CoreXY (Cube)

The APIS Toolchanger I have designed is currently on pause, but was being developed alongside this printer for a while. Will continue once the Prusa-Style is sufficiently far along.

### Ultimaker-style Cartesian (Cube)

A conversion will be designed once the Prusa-Style is sufficiently far along.
