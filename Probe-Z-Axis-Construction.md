## Probe Z Axis
## UNDER CONSTRUCTION
## See Wiki index for V0.04 assembly instructions
<img src="https://github.com/user-attachments/assets/59e6d080-767b-4553-bd26-09339e65fa82" width="100" alt="μRepRap Logo" align="right">

The printed part plates for the Probe Assembly are found in the 3D print file (<i>maus_probe.stl</i>) which is derived from <i>maus_probe.scad</i>. Two additional constraining flexures need to be fitted to the Z Axis Driver, and these are in <i>maus_complementary_plate_C.stl</i>. The flexures are derived from <i>maus_complementary.scad</i> by setting the "plate" variable at the end of the file.

The Probe Assembly consists of a blade with a vertical slot referred to as the Probe Beam, a U-shaped sliding bracket providing a grounded mounting position for the Probe Tip assembly called the Probe Shuttle, and the Probe Arm itself which is a carrier for the etched Probe Tip. The joints are articulated such that the Probe Tip can be positioned with 5 degrees of freedom anywhere in the printer's working volume. Two identical Probe Arms are supplied, one for making a coarse tip, and one for a fine tip.

Additionally, a Probe Jig is provided on the sheet, which is used to hold the Probe Tip in alignment when fitting it and to subsequently protect it during integration with the Probe Assembly.

<img width="512" height="351" alt="image" src="https://github.com/user-attachments/assets/1d9ed7e4-c876-4ec0-af5e-6d803a066f96" />

![image](https://github.com/user-attachments/assets/433c11bf-3045-4f54-9552-33d4909c6854)

### Part Preparation

#### Axis Driver

You will need to construct one [[Axis Driver|Maus-Axis-Driver-Construction]] for use with the Probe Z Axis.

#### Probe Tip Points

![image](https://github.com/user-attachments/assets/c86ec458-81be-4c03-a224-e664225cbf28)

_Electrochemically etched point (left) compared to a 0.5mm diameter hypodermic needle point_

The Probe Tip requires a fine, conductive point. Suitable ready-made points for coarse tips include 0.5mm or finer hypodermic needles, and 40mm+ acupuncture needles. Be careful with it, 007. If using a hypodermic needle, carefully crush the plastic connector on it with pliers or a vise and rotate the needle to remove it from the crushed remains. Remove all the fragments from the needle shaft (scraping with the back of a scalpel blade works well). Fine hypodermic needles are generally shorter than the Probe Arm. If so, take an approximately 60mm length of bare solid wire that will fit within the blunt end of the needle, and very delicately crimp it there with wire cutters.

Coarse tips are recommended while familiarity is developed with the μRepRap system. For the time being, instructions on how to fabricate a fine, electrochemically etched point can be found on Printables [[here|https://www.printables.com/model/874566-wire-electrolysis-cell-holder-for-etching-atomical]].

#### Insert Captive Nut

<img width="640" height="492" alt="image" src="https://github.com/user-attachments/assets/18f997db-c2d2-4ffc-9b3b-81f03e6e677d" />

_Probe Beam captive nut insertion_

Insert an M3 nut into the captive nut slot in the Probe Beam with the nut's sides parallel to the sides of the slot. Drive smartly home with a small screwdriver. Test by inserting a screw into the round hole and temporarily engaging it with the nut.

<img width="696" height="211" alt="image" src="https://github.com/user-attachments/assets/17d7b371-c6b6-4f78-950c-3dbcd32c3b66" />

_Grounding Wire_

This simplifies the removal of the Probe Assembly when changing probes. Strip 12mm or so of the end a 50mm wire with a Dupont connector or similar on it (here an insulated 0.1" pin is used). Put the bare end of the wire half way through an M3 spring washer, fold the bare wire, and twist firmly together to secure the washer. Try to secure it in the middle of the unsplit part.

<img width="660" height="534" alt="image" src="https://github.com/user-attachments/assets/c26ea625-9114-4b2c-a388-537f51b82fcd" />

_Removing centre nut from Axis Driver_

Carefully remove the central nut from the driving end of the Axis Driver. It would interfere with Probe Assembly attachment.

### Assembly

<img width="721" height="507" alt="image" src="https://github.com/user-attachments/assets/ed253ebe-56a8-491e-a613-f9ddb75092cb" />

_Inserting Probe Beam into Probe Shuttle along with two washers_

Hold two M3 7mm x 0.6mm washers on the end of the Probe Beam as shown - up to 10mm diameter is fine. They should rest in semi-circular depressions one each side the Beam. Slide this into the Beam Shuttle (pinching the Shuttle slightly will help hold them in place). Ensure you have the Shuttle in the correct orientation as per image above.

<img width="425" height="483" alt="image" src="https://github.com/user-attachments/assets/ebf1470b-8f3d-4b25-a5d7-74ca01f92c44" />

_Joining Probe Beam and Probe Shuttle, with additional washers_

Slide one M3 washer onto a 16mm M3 screw. Insert a convenient pointed object through the Beam and Shuttle, lining up the washer holes. Put the screw through the washers. ****Note:**** There is a slotted protrusion near the round hole on the end of the Probe Shuttle. This is a wire via. Make sure that you insert the screw from the other side, ending up with the nut on the same side as the wire via.

Onto the end of the screw, add another M3 washer, an M3 spring washer, and an M3 nut. Slide the Shuttle back and forth on the Beam a few times to clear any print imperfections before finger-tightening the nut. The Shuttle should still be able to slide on the Beam if moderate force is used. Adjust nut torque accordingly.

<img width="646" height="492" alt="image" src="https://github.com/user-attachments/assets/2554ffca-c9ff-4e02-acaf-085849893cc3" />

_Securing Grounding Wire in Probe Shuttle_

Temporarily secure the Grounding Wire washer in the circular depression in the Probe Shuttle with an M3 screw, M3 washer and M3 nut. This will prevent glue getting on the spring washer. Fix the Grounding Wire into the wire via on the Probe Shuttle with a flexible adhesive that you can remove if/when the Grounding Wire breaks. Remove temporary fasteners.

<img width="660" height="448" alt="image" src="https://github.com/user-attachments/assets/4f0edd09-5a63-4eb1-a608-e423cd369e93" />

_Aligned end of Axis Driver_

By rotating the Axis Driver either electrically or by manually rotating the Flexure Coupling, align the driving end of the Axis Driver with the base of the driver's frame as shown in the image above. This is the driver's neutral position. This is necessary as the two Z Flexures are ****not**** interchangeable and it is otherwise possible to align them incorrectly.

<img width="632" height="474" alt="image" src="https://github.com/user-attachments/assets/b56fc5f1-8ae7-4c49-8aa1-bf51ba13ea32" />

_Try-fitting a Z Flexure_

Try-fit a Z Flexure to the Axis Driver using two 25mm M3 screws in the central two holes of the Z Flexure. Ensure that the forward plate on the flexure (with four holes in it) is resting flat on the top of the driven end of the Axis Driver. If it does not lay flat, try the other Z Flexure to see if you have the right one.

Also check the protrusion of the M3 screw into the frame. If it looks likely to interfere with the driver's flexure mechanism, remember to add sufficient M3 washers under the screw heads during assembly to prevent them from interfering with the flexure mechanism. In this case it was determined one M3 washer was required.

<img width="552" height="451" alt="image" src="https://github.com/user-attachments/assets/7db8efc2-05ff-485b-bca0-d638f0092614" />

_Secured Z Flexure_

Put one M3 nut on each of the two 25mm screws, finger tight. The inside of the frame has a captive nut cavity. Carefully tighten the screws, causing the nut to be drawn into the cavities. Loosen the screws.

The 25mm M3 screws and their washers can now be removed, and replaced with 20mm M3 screws if desired. These will not protrude into the flexure mechanism. Do not fully tighten them yet though.

With two 10mm M3 screws, loosely attach the outer two holes on the Z Flexure to the driving end of the Axis Driver.

Repeat the process on the other side of the Axis Driver with the second Z Flexure.

Tighten all screws, taking care not to stress the flexures.

## I got this far. Ignore the rest.

![image](https://github.com/user-attachments/assets/4fd93d07-e9f2-4b4f-aa81-eeaaaba1c02f)

_Crimped hypodermic needle in Probe Arm groove_

Take the needle or wire you will use as a tip and lay it in the groove on the Probe Arm with 10mm of its tip overhanging. Lay a fine bead of cyanoacrylate adhesive along the groove and allow it to cure.

Insert an M3 x 15mm screw into the hole in the Probe Arm from the smooth side. Wrap the wire from the hypodermic (or acupuncture needle etc.) once around the M3 screw shaft clockwise as viewed from the screw tip. Put an M3 nut on the screw and wind it down until it holds the wire in place. Tighten the screw, driving the nut into the captive nut cavity in the Probe Arm and firmly trapping the wire in place. Trim excess wire. This provides a conductive path from the probe tip to the protruding screw.

![image](https://github.com/user-attachments/assets/a705fb41-8752-4a79-8221-5899ea0e0398)

_Probe Arm fitted with a tip made from a hypodermic needle_

Holding the Probe Arm at its tip with pliers, use needle-nosed pliers or a haemostat to bend the protruding point down away from the groove by about 60 degrees. The objective is to bend the point down so that it can probe a surface, but not bend it so much that the view of it is obscured by the rest of the tip.

To reduce vibration of the probe tip, cover the bend generously with hot melt adhesive above and below. Remove excess adhesive filaments with a flame.

Electrochemically etched tips will need careful storage, and plans for a suitable box are available on GitHub.

![image](https://github.com/user-attachments/assets/e5168bb2-47c0-4704-8684-bb03803ac316)

_Probe Arm/Probe Tip and short Dupont cable connected to Probe Holder_

Twist one end of the Z Touch probe wire from the CNC controller into a loop that will fit an M3 screw. Put the screw on the Probe Arm into the hole in the Probe Holder. Slip the loop of wire over the protruding end of the screw followed by a washer and secure with an M3 nut.

It is often useful to be able to disconnect the Z Touch probe wire to manually measure resistance on the tip, and the oft-used Dupont jumper wire is generally not very robust. Also, it is convenient to completely remove the Probe Holder from the Probe Rails when changing the Probe Arm. So it makes sense to make a short cable out of heavier wire with the loop on one end and a Dupont plug on the other, which can be readily connected and disconnected.

A 5.5mm nut driver is handy for fastening or undoing this nut, but do not over-tighten or it will be difficult to make fine manual adjustments to the angle of the Probe Arm.

The Probe Z Axis Assembly is now complete.

### Testing

Ensure the Probe Holder is firmly clamped by the Probe Rails. Check conductivity between the Z Touch probe wire and the Probe Tip. You may choose to remove the Probe Arm or the Probe Holder at this point to avoid stabbing yourself during later assembly.

The Probe Z Axis Assembly is now ready to be integrated with the support structure.
