# Overview

<img src="https://github.com/user-attachments/assets/59e6d080-767b-4553-bd26-09339e65fa82" width="100" alt="μRepRap Logo" align="right"> The PIKA XY Flexure Table is a 3D printable stage that can move freely by up to 8mm in the X and Y axes without moving significantly - even on the micron scale - in the Z axis. The X axis flexures and frame are printed as a single piece. The Y axis is fitted to the top with three adjustable screws that level the integrated Stage. It requires three [[Axis Drivers|Maus-Axis-Driver-Construction]] (one fitted with [[Z Axis parts|Probe-Z-Axis-Construction]]) and the [[Microscope Pole|Microscope-Pole]]. Note that the Stage and Central Pillar may have different dimensions on different PIKA variants, but that the assembly method is identical. The mechanism is designed so that screw lengths that are +/- 1mm can be used, and in many cases significantly more.

<img width="810" height="599" alt="image" src="https://github.com/user-attachments/assets/f8569248-3048-4018-b617-a052d20ba7d0" />

### Part Preparation

The Stage holds a 390μm-400μm UV LED in its central Light Well. A diffuse UV source is preferred to a point focused one, and USB UV LED lighting strips are an inexpensive source of UV LED modules (though if you have an SMT UV LED and know what to do, feel free to improvise) . Choose an LED strip that can have the LEDs cut off individually - some have a minimum cut size of more than one LED and are not suitable. Look for ones that have pairs of solder pads between every LED.

The LED used by this particular prototype runs off 5V, and the CNC Controller supplies 12V. Therefore a 680 Ohm resistor was needed in series, not shown in these instructions. Otherwise, choose an appropriate combination for your CNC Controller.

A UV LED needs to be wired on flexible multi-strand leads and mounted. A grounding probe for the CNC Z Touch function needs to be fabricated from a length of multi-strand insulated copper wire and a washer. Various holes and slots need to be checked for printing debris.

#### UV LED Safety

While a single small UV LED of wavelengths 390nm or larger is not instant death to your retina, it is still unhealthy to look at for an extended period. Try not to. If doing something that requires a lot of looking at the LED, wear sunglasses or use a camera. The more severe problems are generally caused by people using large UV lamps for "indoor gardens" or mistakenly purchasing UV-C (180–280 nm) light sources online.

#### Wire Up The UV LED

Take a length of 8mm LED UV strip light and cut off one segment, including solder pads on the segment.

Take each of the wires that will connect the UV LED to the CNC Controller and wind them closely 10 times around a small screwdriver shaft, leaving about 50mm of unwound excess at one end. Apply heat with flame or heat gun, and allow to cool for 30 second before slipping the wire off the shaft. They should maintain a coil. Using this coiled wire will place minimal force on the Stage when it moves.

![image](https://github.com/user-attachments/assets/5a5bfc98-a699-402f-afc3-fc0321941a82)

_Heating the coiled UV LED attachment wire_

![image](https://github.com/user-attachments/assets/99f97016-15a5-426f-bf22-e2eb455c6731)

_Finished coiled wire_

Strip the short ends of the wires and solder them to the UV LED strip's positive and negative contact pads to complete the UV LED Wiring.

#### Ground Lead For Touch Probe

<img width="437" height="305" alt="image" src="https://github.com/user-attachments/assets/b56179ef-a461-4bd7-899e-ca950a93d582" />

_Z Touch Grounding probe made from an M8 plain steel washer_

This provides the connection to the Touch Plate on the CNC controller, so select a suitable lead. The return path for the Touch Plate is attached to the Probe on the Z axis, for which you should have already selected a lead. If not, please read the [[Z Axis construction instructions|Probe-Z-Axis-Construction]] re _Z Touch Wire_.

Onto the end of the lead solder an M8 steel (plain steel or zinc plated) washer such that the lead passes over the centre of the washer. Stick the lead to the opposite edge of the washer to the soldering using a generous quantity of hot melt adhesive. The intention is to provide the lead with strain relief. Ideally, the lead should be coiled in the same way as the UV LED wires.

#### Clearing Holes

<img width="800" height="467" alt="image" src="https://github.com/user-attachments/assets/cf39fa53-1fcd-41fb-99ec-aac65c6e877c" />

_Sweeping printed debris from a nut slot_

With a small screwdriver sweep the insides of all nut slot cavities and ensure that the screw holes are clear.

<img width="519" height="394" alt="image" src="https://github.com/user-attachments/assets/a45d90ff-5368-4cb8-8856-c3999cb671c1" />

_Removing hole supports from Stage underside_

Pick the hole supports from the underside of the three holes in the Stage. Ensure they are completely removed. __Note:__ the width of the Stage may vary across PIKA versions.

<img width="525" height="402" alt="image" src="https://github.com/user-attachments/assets/c08659a9-a5d2-41d0-a1ba-e380f53a0e85" />

_Inserting magnets into Stage_

Insert two 30mm x 10mm x 3mm magnets into the cavities in the upper surface of the Stage. These __must__ sit below the Stage's surface. If they fit poorly, use a weak adhesive or very small spots of cyanoacrylate to secure them in place.

<img width="648" height="479" alt="image" src="https://github.com/user-attachments/assets/cf7fc361-5677-4322-b355-9d9603e9e1f7" />

_Fitting the UV LED Strip to the Stage Window_

With a piece of thin adhesive tape, fix the UV LED to the underside of the Stage such that the LED shines into the window. The wire for the LED should fit into a groove

#### Set the Axis Drivers To Centre Position

<img width="613" height="433" alt="image" src="https://github.com/user-attachments/assets/3527fe1e-269e-4605-9096-0190e1c572a4" />

_Axis Driver set to central position_

Ensure all the axis driver are at their central position as shown above. If large manual movement of an Axis Driver is required, this can be rapidly effected by pushing the Flexible Coupling with the side of a glue stick rod.

#### Nuts in Axis Drivers

The X and Y Axis Drivers each need a pair of nuts to be added. These will anchor the Axis Driver to the main body.

<img width="361" height="441" alt="image" src="https://github.com/user-attachments/assets/6040a7f9-8fbb-4a33-aabb-f31b484f71b6" />

_Nuts inserted in X and Y Axis Drivers_

For each Axis Driver, insert two M3 nuts into the lower nut slots on the Axis Driver's Motor Pillars, as indicated above.

## Assembly

<img width="607" height="454" alt="image" src="https://github.com/user-attachments/assets/42d213e4-1676-4181-83f9-f6a315318858" />

_Inserting nuts into Central Pillar_

Insert three M3 nuts into the nut slots in the central Stage Pillar ensuring that the sides of the nuts are parallel to the sides of the nut slots. Note that the two slots on the left side are angled.

<img width="615" height="444" alt="image" src="https://github.com/user-attachments/assets/d0a9209f-8a9f-49ab-91bb-c80e648bc16e" />

_Temporarily retaining nuts in Central Pillar_

Secure the nuts loosely in place with three convenient M3 screws to stop them falling out during the assembly process.

<img width="574" height="430" alt="image" src="https://github.com/user-attachments/assets/f57b8295-f9e2-47e1-a229-dbbc6a56ea26" />

_Inserting nuts in underside of Base_

Take the square Base and insert eight M3 nuts into the cavities in its underside. Ensure the nuts are fully seated into the bottom of their cavity (see [[General Notes On Assembly|PIKA-Build-Process#general-notes-on-assembly]]).

<img width="597" height="425" alt="image" src="https://github.com/user-attachments/assets/4cf7bf8d-fdd7-4f8a-8ac6-92d10288b38f" />

_Cutting away unwanted filament on X Axis Arm_

Find the point on the main body where the X Axis Arm protrudes. You may find a pair of very thin filaments holding the arm in place. These only serve to prevent 3D printers from filling the structure if a brim is used during printing. Cut these off short.

<img width="610" height="457" alt="image" src="https://github.com/user-attachments/assets/ec346767-423f-40f9-9b44-2320c075ee58" />

_Screwing the Base to the main body_

Flip the Base over and place the main body on it. Use eight M3 x 15mm screws to secure the main body to the Base.

<img width="708" height="515" alt="image" src="https://github.com/user-attachments/assets/ad523b43-4809-4a9f-967e-1f1bc0089106" />

_Inserting captive nuts into Axis Driver Mounts_

The framework has two Axis Driver Mounts, one on the left (Y) and one on the right (X). Take four M3 nuts and insert one into each of the four nut slots on the Mounts. Ensure that a screw can be inserted and removed from the captive nuts.

<img width="549" height="571" alt="image" src="https://github.com/user-attachments/assets/883935f3-1e0a-4041-b895-32029c1431ff" />

_Motor Mount nut slot locations on later versions_

**Note:** The Motor Mount nut slots have been moved slightly on later versions to make them easier to access. The other XY Table nut slots are no longer captive, so that the user puts less stress on the frame during assembly.

<img width="690" height="521" alt="image" src="https://github.com/user-attachments/assets/799a5a23-3342-46fb-a0db-3c2e28781f45" />

_Inserting captive nuts into Z tower sides_

Insert two M3 nuts into the horizontal nut slots below the tall pillars on the Z Axis Mount.

<img width="691" height="518" alt="image" src="https://github.com/user-attachments/assets/eff7bc15-2317-4cb4-8097-e8a255a9b109" />

_Inserting captive nuts into the rear of the Z Axis Driver Mount_

Insert two captive nuts into the vertical nut slots at the rear of the Z Driver Mount

Insert three M3 x 25mm screws into the three holes in the Stage, from the magnet side. Ensure that the screw heads are all below the level of the Stage surface. Take three springs and put them on the ends of the screws. Critical dimensions are that the spring should have a maximum compressed length of 2.5mm, a minimum uncompressed length of 6mm, and be wide enough to give complete generous clearance on an M3 screw. This particular build was done with 6.5mm dia x 10mm, 0.5mm wire section springs.

<img width="631" height="407" alt="image" src="https://github.com/user-attachments/assets/c43499dd-3f3d-4711-b378-ef2a23d1dcf3" />

_Fitting Stage to Centre Pillar_

Remove the temporary screws from the Centre Pillar and screw the Stage on top. Leave 3mm clearance between the Stage and Centre Pillar.

<img width="606" height="469" alt="image" src="https://github.com/user-attachments/assets/43dc298c-9d5a-4ae3-b83f-23ea582853ad" />

_Checking spacing between Stage and Centre Pillar_

This can be easily achieved by checking spacing with an M3 screw (or even easier with two screws held together with a bit of tape). If it is difficult to keep the centre spring in place during assembly, temporarily hold it with a piece of adhesive paper tape.

<img width="548" height="429" alt="image" src="https://github.com/user-attachments/assets/cfa7097c-b5f0-42aa-9831-f7f7d4474e91" />

_Aligning the Axis Driver to the central position_

Take all three Axis Drivers and ensure that the Drive Nut is in the centre position of the Drive Screw as shown in the picture above. If you cannot conveniently rotate the motor electronically, a glue stick pressed against the Flexure Coupling will rotate it quite easily.

<img width="587" height="436" alt="image" src="https://github.com/user-attachments/assets/516c360a-e79c-4066-980e-e2ac03dca22e" />

_Correct positioning of Axis Driver driven end behind the X Linkage Plate_

Try fit the X Axis Driver to the main body, ensuring that the driven end is **behind** the X Linkage Plate as shown in the image above.

<img width="580" height="438" alt="image" src="https://github.com/user-attachments/assets/3eaf077d-3225-496d-8f95-922eab86016b" />

_Securing X Axis Driver Frame_

Secure the frame of the X Axis Driver to the X Motor Mount using two M3 x 25mm screws.

<img width="580" height="436" alt="image" src="https://github.com/user-attachments/assets/d80a305a-e740-4b16-a329-7743fbdd5c99" />

_Securing the bottom of the X Axis Driver_

Secure the underside of the X Axis Driver to the main body using two M3 x 25mm screws. Insertion of the lower screw may require a utensil.

<img width="570" height="423" alt="image" src="https://github.com/user-attachments/assets/70c58bc3-f882-47b9-99f0-2669eb970f14" />

_Attaching X Axis Driver to X Linkage Plate_

Attach the driving end of the X Axis Driver to the X Linkage Plate using two M3 x 12mm screws. Try to tighten these screws evenly so as not to cause lateral strain on the X flexures.

<img width="618" height="430" alt="image" src="https://github.com/user-attachments/assets/62d7d6cd-a0b4-4d31-b394-2c91d880b581" />

_Attaching Y Axis Driver to main body. Note alignment of Y Linkage Plate_

As with the X Axis Driver, attach the Y Axis Driver's frame to the main body with two M3 x 25mm screws. Again, ensure the Driver's driving end is **behind** the Y Linkage Plate. Then secure the bottom of the Y Axis Driver's Motor Pillar to the main body with two M3 x 25mm screws (not shown) in the same manner as you did with the X Axis Driver.

<img width="583" height="425" alt="image" src="https://github.com/user-attachments/assets/3e0f9b21-44dc-4437-ae33-888ae588f68b" />

_Attaching Y Axis Driver driven end to Y Linkage Plate_

Attach the driving end of the Y Axis Driver to the Y Linkage Plate with two M3 x 12mm screws. Again, try to avoid any lateral tension. Note that the Y Linkage Plate's holes are elongated. If the height of the Stage is substantially adjusted during calibration, these two screws will need to be slackened and re-tightened to avoid stresses on the Y axis flexures.

<img width="608" height="481" alt="image" src="https://github.com/user-attachments/assets/fb509989-2d0a-460d-93fb-5441438a45db" />

_Attaching Z Axis Driver to the Z Tower_

Using two M3 x 25mm screws horizontally and two M3 x 50mm screws vertically, secure the Z Axis Driver to the Z Tower as shown in the image above.

<img width="567" height="432" alt="image" src="https://github.com/user-attachments/assets/3acca14c-f3e5-4509-b7f8-ac56c10e242c" />

_Inserting the Microscope Pole_

Insert the 16mm x 230mm Microscope Pole into the brackets at the front of the main body. No fasteners are required.

<img width="428" height="419" alt="image" src="https://github.com/user-attachments/assets/139a362b-e3c7-4265-ac2d-8e5235188635" />

_The completed PIKA μRepRap_

Connect the stepper motors, limit switches (note that the Z Axis has the limit switch at maximum extent), Z Touch probe, and UV LED to the CNC controller. The PIKA μRepRap assembly is now complete and you can proceed with alignment. Congratulations.