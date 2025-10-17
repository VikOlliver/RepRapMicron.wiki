The V0.05 "Maus L" is in active development. This is a μRepRap design using flexures that give the Axis Drivers linear (the "L" in "Maus L") movement on all axes rather than relying on pivoting flexure joints that approximate linear movement over short arcs.

The benefits of this system are:

* No software compensation is required for accurate positioning, allowing existing CNC hardware and software to be used over the full working volume.

* The Drive Screw used is always the same distance from the central flexure. This reduces load on the motor allowing the mechanism to move at greater acceleration and speed.

* The compound nature of the flexure mechanism adds more constraint perpendicular to the axis of motion in one plane perpendicular to the axis of motion.

* One of the X or Y axes can be directly connected to the Axis Driver with a rigid link rather than a flexible one as prior.

The flexures used are in an arrangement similar to a pantograph. As this allows motion in two axes, the Z Axis Driver is fitted with complementary flexures to limit motion to only the Z direction. This also substantially reduces vibration on the Z Probe and results in greater precision.

Because of the rigid link to the Y axis, a complementary flexure is now needed to link the Axis Driver to the X axis.

While the Axis Drivers are theoretically capable of 8mm of movement, this is limited by the dimensions of the V0.04 XY Table. This handily provides the second degree of constraint needed by the X and Y Axis Drivers. It also requires other redesigns as it had no constraint over rotation.

Another improvement is the addition of hardware bed levelling. Again, reducing the requirements to allow existing CNC software to be used.