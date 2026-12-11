CoCoTANG (https://github.com/lfantoniosi/CoCoTANG) "upgrades the Radio Shack/Tandy Color Computer 1 and 2 with a Tang Nano 20K FPGA board and CoCo 3 video and memory features. It retains the MC6809E CPU and motherboard PIAs while the FPGA implements the GIME video and memory subsystem, HDMI and analog video outputs, and a Glenside-compatible IDE interface backed by a microSD card. It also provides 8 MB of RAM, Orchestra-90 audio with stereo over HDMI, and Tandy Speech/Sound Cartridge (SSC) support." (ref the ReadMe.md Overview)

CoCOTang for all intents and purposes implements an enhanced GIME for the CoCo 1/2. The enhancements are:
- 8MB memory
- HDMI out with sound:
  - 6 bit DAC
  - Orchestra-90
  - Speech / Sound Cartridge

The GITHUB linked above provides the hardware and software design.

As such, it can also be implemented as a GIME replacement. The inital though was to repackage the Tang Nano 20K to reduce it's footprint onto a GIME plug. However:
- the cost of the repackage is greater than the cost that Tang Nano 20K board are currently available, and
- @Bluetip (https://discord.com/users/699760500212367420) on the CoCo Discord relaized that the Tang Nano 20K could be hosted on a board in the CoCo3 memory sockets, with a ribbon cable to get some signals from the GIME plug, making it much more secure.

As of 11 Dec 2026 the primary work is by @Bluetip and documented on the CoCo Discord Hardware-general channel at https://discord.com/channels/301741082600013824/301743394055651330

Tang Nano 20K information us at https://wiki.sipeed.com/hardware/en/tang/tang-nano-20k/nano-20k.html

The Tang Nano 20K's FPGA, GoWin GW2AR Arora 2 information is at https://www.gowinsemi.com/en/product/arora-ii-fpga/





