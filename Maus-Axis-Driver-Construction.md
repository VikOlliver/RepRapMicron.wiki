## Axis Driver
## Note: Under Construction
## V0.04 Axis Driver Instructions still available on wiki
<img src="https://github.com/user-attachments/assets/59e6d080-767b-4553-bd26-09339e65fa82" width="100" alt="μRepRap Logo" align="right">
The 3D printed parts for a V0.05 Axis Driver are on two 3D print sheet (<i>maus_parallelogram_axis_driver.stl flexure_coupling.stl</i>). Note that the Flexure Coupling will likely need to be printed with a brim, and so is kept separate. The mechanism's essentials are spacers and mounting for a NEMA17 stepper, a coupling, a supported drive screw, an endstop, and a frame containing a pantograph-like flexure mechanism. Three of these completed assemblies are needed, and they are identical.

<br clear="all">
<img width="652" height="479" alt="image" src="https://github.com/user-attachments/assets/62d06aa7-cdba-4c17-b433-8510a8fd5271" />
<img width="708" height="550" alt="image" src="https://github.com/user-attachments/assets/9b83530c-abf1-4a3a-b70c-679adf7ae535" />

### Part Preparation
Three fasteners need to be prepared, and these are the most complex machining operations in the assembly process. That said, they're not hugely sophisticated. Also, some wiring.

<img src="https://github.com/user-attachments/assets/d806027e-c930-4a43-a0a1-f715acc6a30e" width="100" align="left">

Select the most pristine M3 x 50mm screw available. Wrap the thread with a non-gummy soft tape and secure in a drill chuck with the head sticking out. Run the drill and simultaneously file the side of the screw head. The objective is to reduce the diameter of the screw head to less than 5.2mm - slightly smaller the width of an M3 nut from flat to flat. Be very careful not to damage the thread. If you damage it, pick another screw and start again. This 50mm screw will be used for the Drive Screw. It is **VERY IMPORTANT** that the screw thread not be bent, scuffed, scratched, spalled, or mutilated in any way.

Remove the tape and clean the thread.

Wind an M3 nut onto the screw to about 10mm from the head. Apply a small quantity of thread locking adhesive to the thread adjacent to the head. Turn the nut all the way down to the head and tighten. Wipe off any excess adhesive.

To make the two Bearing Nuts, fit the 3mm drill bit to the drill. Hold an M3 nut in pliers or a vice and cleanly drill the thread out of the nut. A little oil will help prevent the drill bit binding. Clean away any fragments of oily swarf. These nuts will be used for the Nut Bars.

![image](https://github.com/user-attachments/assets/260738d7-2372-4b2d-93d7-9ea529ecff63)

_Preparing limit switch wires_

Take the limit switch wires you will be using on the CNC Controller for this axis. Bare both ends approximately 10mm. Take a 50mm length of 28ga stainless steel or nichrome wire, place it alongside a switch wire so the ends are flush. Bend the switch wire and 28ga wire out at 45 degrees to ensure a tight twist, and twist together 10 times or so - it is important that both wires twist, rather than just one wraps around the other. Trim off any uneven ends on the twist. Fold the twist down against the insulation on the switch wire, point the 28ga wire forward, and shrink heatshrink over the twist to secure it to the insulated wire (image shows this process from left to right). Repeat for the other switch wire.

### Assembly

![image](https://github.com/user-attachments/assets/35edbe28-b1ca-4ebd-bc85-ceb42460af9d)

_Fitting Flexure Coupling to NEMA17 - note coupling is held by static face of the clamp_

Drive the bottom (flat with maze-like patterning) end of the conical Flexure Coupling onto the NEMA motor shaft until the shaft contacts the flat shelf inside the coupling's cavity. This is recessed approximately 7mm, and you may find it convenient to mark this off on the shaft. Gentle pressure from squeezing with a clamp will suffice, or a more percussive approach may be taken with careful deployment of a soft-faced mallet.

Rotate the coupling, and by eye ensure it is correctly centred on the shaft. It may be necessary to push down on one side or the other to achieve this if the initial fitting was not perfectly square on.

<img width="625" height="486" alt="image" src="https://github.com/user-attachments/assets/0f69c6f0-f7ec-4afb-960b-9ab87428a0fa" />

_Motor with coupling, Motor Pillar Assembly, and optional Spacers_

The Motor needs to fit into the Motor Pillar Assembly such that the Coupling is recessed into the central circular hole by approximately 1mm. The number and size of Spacers required to achieve this will depend on the length of the Motor's shaft. It may be necessary to print additional Spacers, or scale vertically to suit your Motor. In this example a 4mm and 5mm Spacer were required for a Motor with a shaft length of 22mm.

<img width="616" height="486" alt="image" src="https://github.com/user-attachments/assets/82bfad05-4106-461d-918a-1ee0b10ade64" />

_Clearing nut cavities and installing nuts in the Motor Pillar Assembly_

Each captive nut cavity in the Motor Pillar Assembly has a built-in support which will need to be picked out with a pointed tool before the nuts can be installed. Once cleared, insert 4 M3 nuts into the captive nut cavities in the Motor Pillar Assembly, shown in the image above.

<img width="375" height="502" alt="image" src="https://github.com/user-attachments/assets/1b6fefcd-6086-4353-b34b-5d381ec8bb4e" />

_Securing Motor and Spacers to Motor Pillar Assembly_

Adding any necessary Spacers, secure the Motor to the Motor Pillar Assembly with four M3 screws. Keep the Motor centred as well as practicably possible. The exact length of the screws will vary depending on the Spacers used. In this case 29mm M3 screws were required, as the threaded holes in the Motor were too shallow to accept a 30mm M3 screw. Rather than shorten the screw, washers were added under the screw heads.

<img width="629" height="489" alt="image" src="https://github.com/user-attachments/assets/4ad397f8-ae67-4e33-8168-9bd14230e3cc" />

_Removing built-in support from Nut Bars and Frame Trio_

Remove the support material from the five captive nut cavities on the Frame Trio and from the pairs of holes on the Upper and Lower Nut Bar. Note that the Upper Nut Bar has octagonal holes. This is intentional, and they do not hold nuts.

<img width="474" height="477" alt="image" src="https://github.com/user-attachments/assets/8abe119b-8f66-4a72-8fb5-0a576ba91125" />

_Inserting nuts in Lower Nut Bar_

Insert two M3 nuts into the two hexagonal cavities in the Lower Nut Bar, and press them home with a 50mm M3 screw.

<img width="614" height="496" alt="image" src="https://github.com/user-attachments/assets/35b6af4b-c46d-4b34-b6a5-1a7d7ba36e56" />

_Inserting nuts into the underside of the Frame Trio_

Insert five M3 nuts into the five hexagonal nut cavities on the Frame Trio. Be careful to avoid stressing the flexures in the Frame Trio when inserting nuts; it is best to lay the Frame Trio upside down on the edge of a bench, supporting the overhang with one hand. Use a 50mm M3 screw to press the nuts home.

<img width="594" height="480" alt="image" src="https://github.com/user-attachments/assets/c4090fa2-9a2d-4abd-859e-ff18e6b7767f" />

_Insertion of nuts into the top side of the Frame Trio_

At the other end of the Frame Trio is a cross-shaped structure. This contains a nut cavity which holds the Drive Nut, and it is important to select an M3 nut that is free from defects for this purpose. Insert this nut taking care not to damage the thread (i.e. screw a 50mm M3 screw all the way through the nut for leverage) and to insert it as fully and evenly as possible. Note that this cavity is particularly tight by design and significant force will be required.

Take two M3 nuts and insert them into the slots indicated above. Place them in with pliers, tweezers, or forceps to ensure they present flat sides to the edges of the cavity when they go in. Tap them smartly home with a small screwdriver. They should click into place, and when fully seated it should be possible to access their internal thread through the holes at the end of the framework. If not, hit them again with a little more enthusiasm.


<img width="654" height="487" alt="image" src="https://github.com/user-attachments/assets/055a55e9-02cb-4b7d-95df-f11e832e77df" />

_Insert Bearing Nuts into Nut Bars_

Insert the two drilled-out Bearing Nuts into the Upper and Lower Nut Bars, and push them in as far as they will go with the head of an M3 screw.

<img width="1031" height="515" alt="image" src="https://github.com/user-attachments/assets/8231a20e-b279-4c31-b89c-1339b5ee1733" />

Take a bunch of 3 or 4 silicone "Loom Bands" or a thin 'O' ring approximately 25mm-30mm diameter. Thin silicone bracelet string loops may be used. **Do not** use ordinary rubber bands or rubber string. Stretching the bunch gently, slip them under the hooks near the Drive Nut on the Frame Trio. Then temporarily use a long M3 screw to hold them out of the way. Repeat with more bands and hook on the other side of the Drive Nut.

**I only got this far**

![image](https://github.com/user-attachments/assets/be1b87b5-f1a5-4b12-b214-020bc12b79e7)

_Limit Switch's crossed wires (white Metriccano Strip used for clarity)_

Take the limit switch wires and thread them through the two widely-spaced holes in the Motor Pillar Assembly. Using a 2-hole Metriccano Strip and two M3 x 12mm screws, secure the wires so that the bare wire is level with the top of the panel in the Motor Pillar Assembly. The top of the Metriccano Strip should also be flush with this surface. Fold the two wires flat over the Metriccano Strip so that they cross but do not touch. Trim the wires flush with the exposed face of the Metriccano Strip.

![image](https://github.com/user-attachments/assets/feb2a2e0-1c09-4ee5-adea-98d99d26a0a6)

_Completed Motor Pillar Assembly_

Place the NEMA Plate on the stepper motor, and the Motor Pillar Assembly on top of that. Secure in place with four M3 x 20mm screws and washers. If your NEMA17 motor's threaded holes are too shallow, you may need additional washers.

![image](https://github.com/user-attachments/assets/3ce2aeb6-5ebf-491d-95c1-48d9a575a34a)

_Checking initial Drive Screw and Flexure Coupling alignment (Note: nut should fit inside coupling)_

Press the Drive Screw vertically into the hexagonal hole in the top of the Flexure Coupling so that it does not wobble, while avoiding impaling yourself on the Limit Switch wires. Most of the nut will go into the coupling. Rotate the coupling by hand and make sure the Drive Screw can rotate vertically and has not been accidentally bent. If it does not remain vertical when rotated, even when its position is corrected, chances are that the Flexure Coupling is not properly fitted to the motor shaft. Press down hard on the coupling away from the direction of lean to fix this.

Remove the Drive Screw and screw it into the Drive Nut Holder until 16mm of thread remains between the Drive Nut Holder and the head of the Drive Screw. Place the Platform Assembly on the Motor Pillar Assembly, push the Drive Screw firmly back into the Flexure Coupling and rotate the Flexure Coupling until the two assemblies meet, barely pushing the Drive Nut Holder up. When you rotate the Flexure Coupling back and forth by half a turn, the downward pressure should be only just sufficient to keep the Drive Screw locked inside the Flexure Coupling.

Connect the Platform Assembly to the Motor Pillar Assembly with four M3 x 50mm screws - you may need to rotate the Flexure Coupling again to relieve any stress added to the Drive Nut Holder when the screws were tightened. When this is done the Drive Screw should be firmly held vertical.

![image](https://github.com/user-attachments/assets/b9609945-ee64-4abe-ba68-af4ba25d71f7)

_Try-fitting the Bearing Block_

Screw two M3 nuts onto the exposed Drive Screw leaving approximately 6mm of thread, and place two M3 washers on top. Avoid rotating the Driver Screw at this point. Temporarily fit the Bearing Block in place with two M3 x 15mm screws. Adjust the nuts below so that they are finger tight against the Bearing Block. Remove the Bearing Block.

Carefully remove the two M3 washers. Raise the top M3 nut by one-half a turn. Hold the nut from above with pliers. **Do not rotate this nut again.** Using needle-nosed pliers (or heaven forbid, a proper 5.5mm spanner) lock the lower nut into the upper nut. With your fingers, check they are tight.

Replace the two M3 washers on top of the locked nuts. With a small drop of oil each, lubricate the top washer, Drive Nut, and Bearing Nut. You may now clip away the fine pieces of PLA on each side of the Drive Nut Holder.

![image](https://github.com/user-attachments/assets/83bb15c6-5f26-43fd-8131-0a2863b783fe)

_Loom Bands on the Bearing Block_

Loom Bands are weak elastic bands approximately 18mm in diameter, made from a non-latex material that does not readily degrade. They can be obtained online, or from toy and craft shops where they are used for making woven jewellery. They are used here to provide anti-backlash tension on the Drive Nut. It is helpful to use a variety of colours.

Place five loom bands on each side of the bearing block. Re-attach the Bearing Block taking care not to trap any of the Loom Bands.

Working from the centre bands, hook the bands under the hooks on the side of the Drive Nut Holder alternating left and right to reduce sideways stress. Use blunt tweezers or a dental tool for this, as a sharp object will damage the bands. This completes the Axis Driver assembly process.
 
![image](https://github.com/user-attachments/assets/4a4a9ecf-7615-420c-a620-5ce5c138c442)

_Completed Axis Driver_

### Testing

Manually test the mechanism by rotating the Flexure Coupling and ensuring that rotation is smooth. Connect the motor and limit switch to the CNC Controller. Verify both work, movement is in the expected direction, and that adequate tension is applied on the Drive Nut and Flexure Coupling to ensure backlash-free movement. The mechanism will initially be inconsistent and make occasional small cracking noises while all the flexures wear in. Run the mechanism back and forth for approximately 10mm on the Drive Screw four or five times using the CNC Controller's manual jog capability.

When testing an axis for the first time, it is not uncommon to see the Drive Screw moving back and forth as it rotates. This indicates the Flexure Coupling is not quite seated and will cause retrograde movement of the platform. Use the CNC controls to rotate the Drive Screw so that the screw is moved closest to you in its orbit, place a stout screwdriver or similar lever under the edge of the Flexure Coupling, and pry it away from you against the Motor Pillar Housing. Try a few test rotations. Repeat the process until Drive Screw eccentricity is minimal. Perfect centring is not necessary, but overall displacement should be less than 0.4mm

You may need to bend the limit switch wires slightly, so be observant on the first limit switch test.

Smooth movement of the platform and lack of backlash can be verified by examination with a USB microscope. Approximate movement calibration can be achieved by observing the movement of the 3D printed layers on the platform's surface with a USB microscope and counting the 0.2mm layers as they pass a fixed point on the monitor.

Remember that you will need to complete three of these to build a μRepRap.