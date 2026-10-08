# UV Print Head
# UNDER CONSTRUCTION

Current source files are here https://github.com/VikOlliver/RepRapMicron/tree/main/UV_head

<img src="https://github.com/user-attachments/assets/59e6d080-767b-4553-bd26-09339e65fa82" width="100" alt="μRepRap Logo" align="right">

## Overview

An existing method<SUP>[1](##Note1)</SUP> for curing UV resin in situ to make 3D structures can readily be implemented on the μRepRap using commonly available optical fibre leads and UV LED modules.

## Background

Optical fabrication techniques are not a primary aim for μRepRap as they do not work well on scales smaller than the wavelength of light accessible to the typical workshop (~380nm). Thus they will not scale to smaller μRepRaps.

However, using UV light patterning to cure resin in situ offers a rapid way to produce structures with members on the order of tens or hundreds of micrometres a side. These would otherwise be tedious to fabricate with dip-pen techniques.


<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/9b095a2d-9eb4-4222-a6ca-268b53f1cb12" />
<img width="234" height="399" alt="image" src="https://github.com/user-attachments/assets/3202c03e-21ec-4373-9b11-e162222b5355" />

_UV source and optical fibre parts described below (left), Optic Probe Holder on Z Axis (right)_

TBC
<p>

# Notes

## Note 1

Work by [[Diffraction Limited|https://github.com/0x23/MicroManipulatorStepper]] demonstrated how a UV laser directed down an optical fibre could be used by a micromanipulator to print 3D objects on the micron scale. Their technique is more refined, using a 4μm fibre, and adding a readily available dye to the resin to prevent the UV beam from over-curing the depth of the resin. These may be implemented on the μRepRap, but the objective from μRepRap's perspective is to rapidly generate bulk material. Fine detail can be added with probe-based deposition later