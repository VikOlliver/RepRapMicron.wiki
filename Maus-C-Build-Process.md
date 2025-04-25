# Under Construction

# Overview
<img src="https://github.com/user-attachments/assets/59e6d080-767b-4553-bd26-09339e65fa82" width="100" alt="μRepRap Logo" align="right">
This document covers the construction of the Maus C, a μRepRap design featuring an XY Table based on complementary flexures hence the 'C'. It is intended to be controlled by any CNC Controller capable of being interactively operated, and other than fasteners and wire is mostly 3D printed. A Bill Of Materials is being created.

<br clear=all>

# Assemblies
Major components of the system are:
* Optics
* CNC Control System
* Axis Drivers
* XY Flexures
* Stage
* Probe
* Support And Enclosure

## Optics
The prototype as built requires two USB Microscopes, self-illuminating, 30mm dia. One of 10Mpixel resolution to observe the print area, the other can be of lesser quality and is used to gauge the approximate probe height. It is convenient if one can be obtained to fit a 16mm pole on a stand via a height adjustment system, but this is not essential.

## CNC Control System
The CNC Controller needs to drive 3 x NEMA17 400 step/rev motors with 5mm diameter output shafts approximately 23mm long. The shafts can be round or have a flat. For I/O the CNC Controller needs to support Z Touch, Normally Open max & min limit inputs, and have one spare output capable of driving a 20mA UV LED.

## Required Tools
You will require:
* Screwdriver to fit chosen M3 fasteners
* Needle-nosed pliers
* Small wire cutters
* Electric drill
* 3mm HSS drill bit
* Medium flat file
* Fine awl or similar long pointy tool with blunt edges
* Lighter or similar heat source
* Thread locking adhesive
* Cyanoacrylate adhesive ("Superglue")

You may find useful:
* Magnifying glasses
* Wire stripper
* Tweezers
* Haemostat
* Dental tool with a hook and probe
* Adjustable clamp
* Portable bench vise
* Soft-faced mallet
* Caffeinated beverage

## 3D Printed Components
Parts are printed in plain PLA or eSun PLA+, 0.2mm layers, 2 perimeters, 4 top/bottom layers, 20% grid infill, no support or brim. PLA with additives to give unusual finishes such as matt, roughened, metallic etc. will definitely not work. Cheap 'PLA' tends to have a very low actual PLA content, so stick with a reputable brand. Maus C print sheets required from the repository (TBA but can be compiled from Github source) are:
* Axis Driver (three of)
* Maus Complementary A
* Maus Complementary B
* Maus Probe

Names used in the assembly documentation will usually closely resemble the names used in the OpenSCAD design files.

**Note:** The prints may be tidied, but if you see lose filaments around any of the flexures, just leave them. It is highly likely that the flexure will be damaged if you attempt to remove them.

# Assembling The Modules
The gist of each section is to prepare any parts requiring hand tooling, insert captive parts, then assemble.

When inserting M3 nuts into cavities face first, it often helps to screw an M3 x 50mm screw into them first for use as a handle. When inserting M3 nuts edge first, it is essential that the sides of the nut are in parallel with the sides of the nut slot. Push nuts into the slot, then poke a pointed object into the screw hole and use that to align the nut.

## Axis Driver
<img src="https://github.com/user-attachments/assets/63a26217-31fe-4bf6-8fd3-7c104693b2df" align="right">
The 3D printed parts for an Axis Driver are all on one 3D print sheet. The mechanism's essentials are a spacer and mount for a NEMA17 stepper, a coupling and drive screw that fits a lever arm and bearing block, and a structural box with a parallelogram-like flexure on the end. Three of these completed assemblies are needed, and they are identical.

### Part Preparation
Two fasteners need to be prepared, and these are the most complex machining operations in the assembly process. That said, they're not hugely sophisticated. Also, some wiring.

<img src="https://github.com/user-attachments/assets/d806027e-c930-4a43-a0a1-f715acc6a30e" width="100" align="right">

Select the most pristine M3 x 50mm screw available. Wrap the thread with a non-gummy soft tape and secure in a drill chuck with the head sticking out. Run the drill and simultaneously file the side of the screw head. The objective is to reduce the diameter of the screw head to less than 5.5mm - the width of an M3 nut from flat to flat. Be very careful not to damage the thread. If you damage it, pick another screw and start again. This 50mm screw will be used for the Drive Screw. It is **VERY IMPORTANT** that the screw thread not be bent, scuffed, scratched, spindled, or mutilated in any way.

Wind an M3 nut onto the screw to about 10mm from the head. Apply a small quantity of thread locking adhesive to the thread adjacent to the head. Turn the nut all the way down to the head and tighten. Wipe off any excess adhesive.

To make the Bearing Nut, fit the 3mm drill bit to the drill. Hold an M3 nut in pliers or a vice and cleanly drill the thread out of the nut. Clean away any fragments of swarf. This nut will be used for the Bearing Block.

![image](https://github.com/user-attachments/assets/260738d7-2372-4b2d-93d7-9ea529ecff63)

Limit switch wires

Take the limit switch wires you will be using on the CNC Controller for this axis. Bare both ends approximately 10mm. Take a 50mm length of 28ga wire, place it alongside a switch wire so the ends are flush. Bend the switch wire and 28ga wire out at 45 degrees to ensure a tight twist, and twist together 8 times or so. Trim off any uneven ends on the twist. Fold the twist down against the insulation on the switch wire, point the 28ga wire forward, and shrink heatshrink over the twist to secure it to the insulated wire (image shows this process from left to right). Repeat for the other switch wire.

### Assembly
<img src="https://github.com/user-attachments/assets/b60ab775-0c68-4204-93bc-d65c257daee3" width="400">

Fitting Flexible Coupling to NEMA17

Drive the bottom (flat with maze-like patterning) end of the conical Flexible Coupling onto the NEMA motor shaft until the shaft contacts the flat shelf inside the coupling's cavity. This is recessed approximately 7mm, and you may find it convenient to mark this off on the shaft. Gentle pressure from squeezing with a clamp will suffice, or a more percussive approach may be taken with careful deployment of a soft-faced mallet.

<img src="https://github.com/user-attachments/assets/82e4a894-1a60-4880-ba5f-a0a7a5ceec57" width="400">

Insert 6 captive nuts into Motor Pillar Assembly

Insert 6 M3 nuts into the captive nut cavities in the Motor Pillar Assembly, shown in the image above.

<img src="https://github.com/user-attachments/assets/514b3ce7-b180-4668-8719-fa96357d7300" width="400" >

Insert 3 captive nuts into Platform Assembly

Please **DO NOT** trim the small bits of filament on each side of the Drive Nut Holder. These stabilize the flexures during assembly.

Insert one M3 nut into the captive nut slots on either side of the Platform Assembly.

<img src="https://github.com/user-attachments/assets/8fc0f196-ec30-4a87-ae95-b3a6ee853323" width="400">

Inserting a tight captive nut into the Drive Nut Holder

Select a pristine M3 nut to insert into the cavity in the central Drive Nut Holder until the nut is fully enclosed. This hole has a very tight fit and a taper. Take care not to snap the small bits of filament on either side. This is best done by carefully but very firmly inserting the nut slightly (your mallet and an M3 x 50mm screw may be needed), and then inserting an M3 screw and washer from underneath and tightening the screw to seat the nut. It is important to hold the Drive Nut Holder with pliers when doing this, as holding any other part of the Platform Assembly will cause excessive torque and damage the flexures.

![image](https://github.com/user-attachments/assets/78f167ba-93c4-4bb5-8035-6dc6bf2ffd82)

Insert Bearing Nut into Bearing Block

Insert the drilled-out Bearing Nut into the Bearing block and push it in as far as it will go with the head of an M3 screw.

![image](https://github.com/user-attachments/assets/be1b87b5-f1a5-4b12-b214-020bc12b79e7)

Make the Limit Switch

Take the limit switch wires and thread them through the two widely-spaced holes in the Motor Pillar Assembly. Using a 2-hole Metriccano Strip and two M3 x 12mm screws, secure the wires so that the bare wire is level with the top of the panel in the Motor Pillar Assembly. The top of the Metriccano Strip should also be flush with this surface. Fold the two wires flat over the Metriccano Strip so that they cross but do not touch. Trim the wires flush with the exposed face of the Metriccano Strip.

the author got this far, it's hard, give 'em a break
