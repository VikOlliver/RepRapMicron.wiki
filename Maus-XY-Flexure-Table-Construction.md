## Axis Driver
<img src="https://github.com/user-attachments/assets/07f3ff25-468d-4fc1-bf67-1d5eedbc5320" align="right">
The 3D printed parts for the XY Table are all on one 3D print sheet (<i>maus_complementary_plate_A.stl</i>), though there are some slotted brackets on the sheet that will be used later. The mechanism's essentials are four pairs of rectangular complementary flexures, and a stack of perforated plates which form the Stage on which parts are printed. Two long, thin flexures are attached to this Stage, and these will connect the Stage to the Axis Drivers during final assembly.

### Component Choices
The Stage holds a UV LED in its central Light Well. A diffuse UV source is preferred to a point focused one, and USB UV LED lighting strips are an inexpensive source of UV LED modules (though if you have an SMT UV LED and know what do to, feel free to improvise) . Choose one that can have the LEDs cut off individually - some have a minimum cut size and are not suitable.

The LED used by this particular prototype runs off 5V, and the CNC Controller supplies 12V. Therefore a 680 Ohm resistor is needed in series, and the instructions will reflect this. Otherwise, choose an appropriate combination for your CNC Controller.

### Part Preparation

#### Wire Up The UV LED
A UV LED needs to be wired on flexible leads and mounted. A grounding probe for the CNC Z Touch function needs to be fabricated from solid coper wire and a piece of flat PET soda bottle.

![image](https://github.com/user-attachments/assets/9cabd9c6-ad0c-4878-853c-f2dc126870a7)

_Where to cut the UV LED Strip_

Take an 8mm section of LED UV strip light, and cut off one segment long enough to ensure the LED therein will sit in the centre of the Light Well in the Stage Top.

#### Make the Ground Probe Wire
The words are tricky, suggest looking at the picture to see how easy it is, but here we go: Make an 8mm diameter loop in the end of a piece of bare solid copper wire at least 60mm long, with the live end going an extra half way around the loop. Place an M3 screw in the loop. Flatten the loop, and put the screw closest to the dead end. Twist the excess of the loop and the live end together. You should end up with a lump of twisted wire, a screw caught in a tight loop, and a long length of wire poking out.

#### Make the Ground Probe Spring


%AUTHOR OUT OF WORDS ERROR +++