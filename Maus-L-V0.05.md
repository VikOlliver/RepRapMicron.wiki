The V0.05 "Maus L" is in active development. This is a μRepRap design using flexures that give the Axis Drivers linear (the "L" in "Maus L") movement on all axes rather than relying on pivoting flexure joints that approximate linear movement over short arcs.

## Linear Movement Benefits

The benefits of this system are:

* No software compensation is required for accurate positioning, allowing existing CNC hardware and software to be used over the full working volume.

* The Drive Screw used is always the same distance from the central flexure. This reduces load on the motor allowing the mechanism to move at greater acceleration and speed.

* The compound nature of the flexure mechanism adds more constraint perpendicular to the axis of motion in one plane perpendicular to the axis of motion.

* One of the X or Y axes can be directly connected to the Axis Driver with a rigid link rather than a flexible one as prior.

## Pantograph Flexures

![Screenshot_20260118-132739~2](https://github.com/user-attachments/assets/65da2312-f2e4-4026-b3bd-63694487c5e5)

The flexures used are in an arrangement similar to a 
pantograph. 



As this allows motion in two axes, the Z Axis Driver is fitted with complementary flexures to limit motion to only the Z direction. This also substantially reduces vibration on the Z Probe and results in greater precision.

Because of the rigid link to the Y axis, a complementary flexure is now needed to link the Axis Driver to the X axis.

## Improvements to XY Table

While the Axis Drivers are theoretically capable of 8mm of movement, this is limited by the dimensions of the V0.04 XY Table. This handily provides the second degree of constraint needed by the X and Y Axis Drivers. It also requires other redesigns as it had no constraint over rotation. Modifications to fit a larger stage with greater frame rigidity and reduce rotationare ongoing.

## Bed Levelling

Another improvement is the addition of hardware bed levelling. Again, reducing the requirements to allow existing CNC software to be used. This will require a series of improvements to the XY Table design. These include a wider stage, more clearance on the Z Touch Ground Probe, and attempts to reduce the number of components that need to be assembled. It is hoped to produce the frame as a single piece print, or perhaps only two sub-assemblies to be connected.

## Change of Resin Type

While V0.04 demonstrated the principle of depositing 3D printer resin, this comes with the problem of oxygen inhibition. Thin films of resin absorb atmospheric oxygen which reacts with the catalyst before it can completely solidify the resin. UV Curing nail art resin is designed to solidify in air in thin films and may be a more suitable material. Experiments have already shown that curing standard deposited resin in a box of oxygen-free gas will not prevent absorbtion of oxygen sufficiently to reliably cure the resin without exotic additives.  "Jelly" and "Top Coat" nail art resins have been tested. Top Coat forms sufficiently robust sheets when deposited approximately 40μm thick. Attempts to stack  roughly 10μm layers are ongoing.

## Slicer Filter

The filter used to turn PrusaSlicer gcode into printable voxels is being upgraded to move faster, link voxels more smoothly, automatically manage UV curing, and most importantly attempt 3D layered prints.

## Z Touch Probe

The grounding probe is inconveniently located and its sprung contact is difficult to connect up to the touch plate. It may be possible to combine this with the magnetic clamps that hold the glass slide print bed in place.