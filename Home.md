# Summary
<img src="https://github.com/user-attachments/assets/59e6d080-767b-4553-bd26-09339e65fa82" width="100" alt="μRepRap Logo" align="right">
The µRepRap is intended to be a RepRap capable of micron (1/1000th of a millimetre, or 1µm) and sub-micron fabrication. This degree of accuracy was initially made possible by 3D printed microscope platforms designed by The OpenFlexure Project. Variations more suitable for prototyping and fabrication have since been developed, but kudos to them. Expectations for the initial μRepRap prototype were to demonstrate repeatable positioning to better than 3µm on a work area 10mm across (accuracy is highest at the centre) and to produce a probe tip in lieu of a print head that is suitable for manufacture in a simple home workshop.

<p>

The current prototype "Maus C" is achieving approximately 5μm positioning over a 4mm square.  [[Maus-C-Build-Process]] instructions have been created. If you want to download the pre-built STL files [go here to Printables](https://www.printables.com/model/1286343-reprapmicron-micron-accurate-3d-printer) and day-to-day progress is detailed on [the RepRap blog](http://blog.reprap.org).

<br clear=all>

![image](https://github.com/user-attachments/assets/c90612cf-21a4-4a7b-aa05-5a8bb65e541f)

_A finished Maus 'C' V0.02 μRepRap. V0.03 is similar, image to follow._

# Overview
Microelectronics and Micro-electromechanical Systems (MEMS) are essential components of most of the electronic wizardry we use in our everyday lives, whether we realise it or not. In the way that RepRap brought Open 3D fabrication to the masses, the aim of the µRepRap Project is to bring users the same capabilities on a much smaller scale and allow those components to evolve in the same way. The solution is effectively a very precise and compact CNC machine.

# Background
![image](https://github.com/user-attachments/assets/1117fefc-e405-4ab7-bd2a-c1083ba4295a)

_A 1.3mm "Hello World" mechanically etched in Sharpie Marker on glass slide_

Precision manufacturing began somewhere in the 1700's, and the first micron scale electronic devices were fabricated from silicon in the 1960’s. The [Intel 4004](https://en.wikipedia.org/wiki/Intel_4004), for example, was made with a precision of 10μm. Ever since then the technology focused largely on silicon, with fabrication systems becoming ever more complex, esoteric, and costly. The techniques used are difficult for the average hobbyist to manage, and in many cases are downright dangerous.

In biology and medicine, equipment to measure and manipulate objects on the micron scale are relatively common - though these devices tend to be large, specialized, and expensive. Recently though, microscope platforms capable of sub-micron resolution were developed by [The OpenFlexure Project](https://openflexure.org), and these have created an interesting opportunity for developing micron scale fabrication.

If micron scale manufacturing can be achieved by RepRap-like technology, it is likely that these fields will be advanced in the same way that manufacturing was by the RepRap. The biological sciences will gain from inexpensive, rapidly-evolving equipment. The microelectronics field will regain the potential for independent communities develop on the micron scale, and break away from its fixation on silicon as its main platform. As with 3D printing, there will certainly be new developments in fields that do not currently even exist.

There is also the possibility that this technology could replicate in the future, and do so at a yet smaller scale.

# Requirements

Micron scale 3D printing has many of the same requirements that The RepRap Project developed when initially printing on the macro scale:
* A 3-axis positioning system
* CAD/CAM software
* Axis zeroing sensors
* A deposition system
* Building material

In addition there is the practical aspect that humans are unable to directly manipulate micron scale assemblies and sub-assemblies. Novel systems are therefore needed to:
* Detach printed items
* Transport items
* Rotate and position items
* Conduct micron scale maintenance tasks
* Operate and interface with items

While conventional optics are readily available to allow humans to initiate and inspect the fabrication processes, it is likely that some customisation of the optics will be desirable.
