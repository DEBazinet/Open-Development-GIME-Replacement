# Open-Development-GIME-Replacement
A repository to gather information, requirements, hardware designs, software, and testing to create an open source replacement for the Color Computer 3.

First steps:
- Gather information: GIME spec sheet, Color Computer 3 schematic and tech ref, SAM and VDG spec sheets, GIME-X and I-MMU-nity reference manuals.
- GIME socket plug and carrier designs.
- 32 channel logic analyzer: Digilent Digital Duscovery?

Requirements:
- Support all applicable legacy SAM, VDG, and GIME operating modes.
- To the extent practical, support CoCoFPGA, GIME-X, and I-MMU-nuti (CoCoMem) modes.
- Support at least 8MB RAM, either on the GIME replacement or as CoCo3 expansion RAM.
- Least cost possible.
- Simplest fabrication possible, although Surface Mount will be required due to space.
- Leverage existing open source projects to the greatest extent possible.

Initial conclusion from Requirements:
- does the requirement to support both on GIME memory and CoCo3 expansion memory de facto imply to different designs?

