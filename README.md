# Open-Development-GIME-Replacement
A repository to gather information, requirements, hardware designs, software, and testing to create an open source replacement for the Color Computer 3.

First steps:
- Gather information: GIME spec sheet, Color Computer 3 schematic and tech ref, SAM and VDG spec sheets, GIME-X and I-MMU-nity reference manuals.
- GIME socket plug and carrier designs.
- 32 channel logic analyzer: Digilent Digital Discovery?

Requirements:
- Support all applicable legacy SAM, VDG, and GIME operating modes.
- To the extent practical, support CoCoFPGA, GIME-X, and I-MMU-nuti (CoCoMem) modes.
- Support at least 8MB RAM, either on the GIME replacement or as CoCo3 expansion RAM.
- Least cost possible.
- Simplest fabrication possible, although Surface Mount will be required due to space.
- Leverage existing open source projects to the greatest extent possible.

Initial conclusion from Requirements:
- does the requirement to support both on GIME memory and CoCo3 expansion memory de facto imply to different designs?


Investigation hardware:
- an inexpensive PLCC-68 plug is required: Part Number EPL-0068 at e-PBoard Design, Unit Cost $21.25USD (https://www.epboard.com/eproducts/parts/EPL-0068.htm)?
- plug adpater and GIME carrier designs:
  - carrier added to KiCad directory as 'PLCC-68 Carrier with Index' at https://github.com/DEBazinet/Open-Development-GIME-Replacement/tree/19ac608d96e272a2388048b68fc26b723d0b74bf/KiCad/PLCC-68%20Carrier%20with%20Index
- 32 channel logic analyzer: Digilent Digital Discovery (https://digilent.com/reference/test-and-measurement/digital-discovery/start?srsltid=AY6E962de_ZVTEwY7EdNLCJqUZk6qi3-0MrZxbnsjetoN5XuYWFVuwA4)?

Additionally, as there was no where else to put it for now, there is a copy of Rocky Hill's 26-313xB CoCo2 motherboard which has integrated Daiquiri and Pepper circuitry and CoCoTang, all in through hole, at [KiCad/26-313xB modded for CoCoTang
](https://github.com/DEBazinet/Open-Development-GIME-Replacement/tree/19ac608d96e272a2388048b68fc26b723d0b74bf/KiCad/26-313xB%20modded%20for%20CoCoTang)
