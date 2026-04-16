# UNDER CONSTRUCTION

# Overview

<img src="https://github.com/user-attachments/assets/59e6d080-767b-4553-bd26-09339e65fa82" width="100" alt="μRepRap Logo" align="right"> The PIKA XY Flexure Table is a 3D printable stage that can move freely by up to 8mm in the X and Y axes without moving significantly - even on the micron scale - in the Z axis. The X axis flexures and frame are printed as a single piece. The Y axis is fitted to the top with three adjustable screws that level the integrated Stage. It requires three [[Axis Drivers|Maus-Axis-Driver-Construction]].

### Component Choices
The Stage holds a UV LED in its central Light Well. A diffuse UV source is preferred to a point focused one, and USB UV LED lighting strips are an inexpensive source of UV LED modules (though if you have an SMT UV LED and know what do to, feel free to improvise) . Choose one that can have the LEDs cut off individually - some have a minimum cut size and are not suitable.

The LED used by this particular prototype runs off 5V, and the CNC Controller supplies 12V. Therefore a 680 Ohm resistor is needed in series, not shown in these instructions. Otherwise, choose an appropriate combination for your CNC Controller.

### Part Preparation

A UV LED needs to be wired on flexible leads and mounted. A grounding probe for the CNC Z Touch function needs to be fabricated from a length of insulated copper wire and a washer. Various holes and slots need to be checked for printing debris.

#### Wire Up The UV LED

Take a length of 8mm LED UV strip light, and hold it up to the underside of the Stage Top. Cut off one segment.Well.

Take each of the wires that will connect the UV LED to the CNC Controller and wind them closely 10 times around a small screwdriver shaft, leaving about 50mm of unwound excess at one end. Apply heat with flame or heat gun, and allow to cool for 30 second before slipping the wire off the shaft. They should maintain a coil. Using this coiled wire will place minimal force on the Stage when it moves.

![image](https://github.com/user-attachments/assets/5a5bfc98-a699-402f-afc3-fc0321941a82)

_Heating the coiled UV LED attachment wire_

![image](https://github.com/user-attachments/assets/99f97016-15a5-426f-bf22-e2eb455c6731)

_Finished coiled wire_

Strip the short ends of the wires and solder them to the UV LED strip's positive and negative contact pads to complete the UV LED Wiring.

#### Ground Lead For Touch Probe

This provides the connection to the Touch Plate on the CNC controller, so select a suitable lead. Onto the end of the lead solder an M8 steel washer such that the lead passes over the centre of the washer. Stick the lead to the opposite edge of the washer to the soldering using a generous quantity of hot melt adhesive. The intention is to provide the lead with strain relief.

#### Clearing Holes

With a small screwdriver sweep the insides of all nut slot cavities and ensure that the screw holes are clear.

<img width="519" height="394" alt="image" src="https://github.com/user-attachments/assets/a45d90ff-5368-4cb8-8856-c3999cb671c1" />

__Removing hole supports from Stage underside__

Pick the hole supports from the underside of the three holes in the Stage. Ensure they are completely removed. __Note:__ the width of the Stage may vary across PIKA versions.

<img width="525" height="402" alt="image" src="https://github.com/user-attachments/assets/c08659a9-a5d2-41d0-a1ba-e380f53a0e85" />

__Inserting magnets into Stage__

Insert two 25mm x 10mm x 3mm magnets into the cavities in the upper surface of the Stage. These __must__ sit below the Stage's surface. If they fit poorly, use a weak adhesive or very small spots of cyanoacrylate to secure them in place.

## Assembly

<img width="574" height="430" alt="image" src="https://github.com/user-attachments/assets/f57b8295-f9e2-47e1-a229-dbbc6a56ea26" />

__Inserting nuts in underside of Base__

Take the square Base and insert eight M3 nuts into the cavities in its underside.

Find the point on the main body where the X Axis Arm protrudes. You may find a pair of very thin filaments holding the arm in place. These only serve to prevent 3D printers from filling the structure if a brim is used during printing. Cut these off short.

Flip the Base over and place the main body on it. Use eight M3 x 15mm screws to secure the main body to the Base.

Insert three M3 nuts into the nut slots in the central Stage Pillar ensuring that the sides of the nuts are parallel to the sides of the nut slots. Note that the two slots on the left side are angled.

Secure the nuts loosely in place with three convenient M3 screws to stop them falling out during the assembly process.

