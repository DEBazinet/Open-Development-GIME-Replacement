BlueTip [VRN],  — 4:04 PM
I did a little exploration of how a the GIME-Tang carrier board might be placed somewhere a bit more convenient than over the PLCC socket. After feeding Claude some Athena motherboard model data and some vertical/horizontal clearance data I had manually measured/collected for various popular upgrades for the CoCo3 mainboard (OneROM, Daiquiri, Pepper, etc), I asked it about using the RAM expansion connectors for power/ground and to physically anchor the Tang carrier board in nice open area to allow a larger fully through-hole carrier design. The result was a roughly squarish board sitting on the RAM expansion connectors with a short ribbon to the GIME PLCC socket.
since Tang provides the RAM and the expansion connectors go unused, this seemed like a sensible place to put it
physically anchors the carrier board (a lot better than floating it on a PLCC socket in a cramped area)
provides needed (adequate) voltage/grounds
provides access to additional connector data pins for slow signaling use.
allows a larger footprint that accommodates a carrier board with 100% through-hole implementation.
Just thought I'd share this in case you find it helpful. 
<img width="1024" height="775" alt="image" src="https://github.com/user-attachments/assets/cbbf7b86-f4a2-4f09-a70b-926fd5642354" />

Scott Wendt — 4:13 PM
does it have connections to everything the gime needs to talk to?

BlueTip [VRN],  — 4:13 PM
The current design I fed in supports only HDMI out (not composite or RGB)
The ribbon and PLCC plug picks up what it needs from the PLCC socket.
Not sure what you mean... can you explain?

Scott Wendt — 4:15 PM
the gime is more than graphics
it is also the MMU
not sure what else it has packed in there
so I am working from the assumption that every signal in the PLCC is important and you would want connections to them from whatever other location you are using

BlueTip [VRN],  — 4:17 PM

RAM expansion connectors (19 of 36 pins)
Connector    Pin    Normal signal    How we use it
CN4    1, 12    Ground    Ground
CN4    2    /RAS    Held high (RAM off)
CN4    3    Z0    Carries /IL2
CN4    4    Z1    Carries /IL1
CN4    5    Z2    Carries /IRQ
CN4    6    Z3    Carries /FIRQ
CN4    7    Z6    Carries /RESET
CN4    8    Z5    Carries /IL0 (/CART)
CN4    9    Z4    Carries /HSYNC
CN4    10    Z7    Carries /VSYNC
CN5    1, 12    Ground    Ground
CN5    6    /CAS    Held high (RAM off)
CN5    8    /WE0    Held high (RAM off)
CN6    1, 12    Ground    Ground
CN6    2    /WE1    Held high (RAM off)
CN6    11    +5 V    Powers the main board and Tang
Not used: Z8 (CN4 pin 11) and all 16 RAM data lines.

PLCC socket (47 of 68 pins)
"In" means into the GIME-TANG.
Pins    Signal    Direction    Reaches the main board by
1    Ground    –    Both ribbons
6, 7    E, Q    Out    Ribbon J4
8    R/W    In    Ribbon J4
12–19    D0–D7    Both    Ribbon J4
31, 30, 29    S0, S1, S2    Out    Ribbon J4
25–28    A0–A3    In    Ribbon J3
43–54    A4–A15    In    Ribbon J3
9    /RESET    In, and pulled low at power-up    Z6 (pin 40)
20    /FIRQ    Out    Z3 (pin 36)
21    /IRQ    Out    Z2 (pin 34)
22    /IL0 (/CART)    In    Z5 (pin 38)
23    /IL1    In    Z1 (pin 33)
24    /IL2    In    Z0 (pin 32)
55    /VSYNC    Out    Z7 (pin 41)
56    /HSYNC    Out    Z4 (pin 37)
That's 38 signals, one ground and eight Z pins. On the plug board, each slow signal is joined to its Z pin, and the motherboard's own trace carries it to CN4.
Not used:
Clock and test: EXTAL, XTAL, TEST (2, 3, 39)
RAM control: /RAS, /CAS, /WE0, /WE1 (4, 5, 10, 11). The main board handles these at CN4–CN6.
Power: +5 V (35), taken from CN6 instead
RAM: Z8 (42) and RAM data (57–64)
Analog video: CVIDEO, B, G, R (65–68)
 
So, it's basically leveraging both the PLCC socket and the RAM expansion connector signals it needs
if it works more than just on paper, it could be a good approach

Scott Wendt — 4:20 PM
yeah, makes sense, if all the necessary signals are available it seems like it works
if it requires flying leads to get to some signals I think just plugging into the PLCC socket would be better

BlueTip [VRN],  — 4:20 PM
and way more fun soldering 😄

Scott Wendt — 4:20 PM
remixed motherboards should have a pin socket option in additionto the PLCC

BlueTip [VRN],  — 4:20 PM
Claude did some simulation testing and found the short ribbon connection is a non-issue

Scott Wendt — 4:21 PM
yeah, I am not worried about signal degredation (though maybe I should be) but instead thinking of the pain of installing boards in other computers that have 5 or 6 leads that need to be connected around the motherboard

BlueTip [VRN],  — 4:21 PM
I'm only looking at how to plug to an existing athena/orig MB at the moment
Other than the Tang, the design should be super cheap with a fabricated PLCC plug
and completely buildable at home
for new MB designs, of course, the best thing would be to remove what's no longer needed and properly integrate the tang.
Do you think it's a waste of time? 😄

Scott Wendt — 4:26 PM
So I don't see the PLCC connection as being that big of a deal for end users, you just plug it in and you are good.
The folks manufacturing the boards might have opinions however.

Deek — 4:27 PM
Seems if you were going to do that, might be worthwhile to do a single board that plugs into both the PLCC socket and the RAM to do a better job of holding the PLCC part in place.

Scott Wendt — 4:27 PM
isn't that fairly far apart?

BlueTip [VRN],  — 4:27 PM
The PLCC plug board is actually much smaller than a GIME-Z, so I don't think it will be that unstable in comparison

Deek — 4:28 PM
2.5 inches or so, with nothing in the way

Scott Wendt — 4:28 PM
the gime-z with its centered PLCC seems like it wouldn't have issues like the gime-x does with its cantilevered design

Deek — 4:28 PM
And yet it does.

Scott Wendt — 4:28 PM
I suppose it would be need to be checked but that might take the device above the size limits for the ultra cheap PCBs that the fabs sell

Scott Wendt — 4:29 PM
ahh, I haven't installed mine so good to know

BlueTip [VRN],  — 4:29 PM
it's less than 100x100
and it's looking possible to route it 2 layer
 [VRN], 

Scott Wendt — 4:29 PM
to have a single board span from the ram header to the PLCC?

BlueTip [VRN],  — 4:29 PM
oh... that.. no

Deek — 4:29 PM
The size is less of a factor than the fact that it cannot lock into the socket.

Scott Wendt — 4:30 PM
is there a screw hole anywhere near the PLCC socket?

Deek — 4:30 PM
The straight pins just let it move about.

Scott Wendt — 4:30 PM
(I don't have the drawings of the board handy)

BlueTip [VRN],  — 4:30 PM
yes, but this has always been a problem

Scott Wendt — 4:30 PM
my thought is maybe what we need is a 3d printed frame that connects to a couple of motherboard screw holes

BlueTip [VRN],  — 4:30 PM
I'm not trying to solve it since it's really not a big problem

Scott Wendt — 4:30 PM
its something I always wanted to look into for the gime-z and just hadn't
 [VRN], 

Scott Wendt — 4:31 PM
I have to open my coco 3 with gime-x and reseat it every time I take it off the shelf, it likes to come out of socket

Deek — 4:31 PM
Almost want to take a file to the outside edges of the pins to give them a locking trough

Scott Wendt — 4:32 PM
I wonder if a minor redesign of the 3d printed "plug" that the pins surround would help with that?
little nubs in the corners or something

BlueTip [VRN],  — 4:32 PM
is there any gap under the socket to get some type of micro clip under the edge of it? 

Scott Wendt — 4:33 PM
I might need to point an unpaid intern at the problem and see if it can design a retainer that could be 3d printed easily and use the motherboard screw holes
it would need to both hold the board down and hold it up in just the right places

Deek — 4:34 PM
I've been considering putting my '87 back in to make my CoCo reliable again

Scott Wendt — 4:35 PM
I hope the pins in the socket haven't been expanded to the point where the real gime is also unreliable 🙁

Deek — 4:39 PM
The DVI is nice looking, but without any sound at all... I am using RGB to HDMI external stuff that doesn't look as good, but which I can hear.
HDMI audio injector boxes... no. Just no.

Scott Wendt — 4:42 PM
I just use external speakers plugged into the audio out on the coco 3

BlueTip [VRN],  — 4:53 PM
looks like the ribbon connectors can get moved to make it much more compact - not much larger than the PLCC socket itself.
<img width="845" height="862" alt="image" src="https://github.com/user-attachments/assets/2228584a-c34d-4433-a78c-1eae96dd2ec1" />
(trace routing not updated yet)
 [VRN], 

Baz — 5:14 PM
That’s quite interesting. A couple of thoughts:
What about FPC instead of ribbon. Lighter, less insertion strain, easy to put all required signals in one place.

BlueTip [VRN],  — 5:15 PM
that is an fpc
and a rough approx of the Tang carrier
<img width="805" height="710" alt="image" src="https://github.com/user-attachments/assets/cbcc1255-63ee-4b82-9434-5ba9a2436d32" />
not to scale

Baz — 5:18 PM
I’ve been recreating the schematic of the Tang Nano today. If you get rid of all the extra stuff and build it your self you can include the level shifters, and there’s enough pins to get rid of the MSELs. So pick a footprint and put a GIME on that.

BlueTip [VRN],  — 5:18 PM
oh, I was wrong... I use FPC on my keyboard design, not on this
Let me try it with FPC 20-pin

BlueTip [VRN],  — 5:20 PM
By this you mean design your own board and supporting parts for USB, HDMI, etc? In that case it would be back to surface mount instead of a socketed Tang dev board?

Baz — 5:20 PM
Doing a surface mount with U2-U6 in it should be tiny.

BlueTip [VRN],  — 5:21 PM
yeah, very likely the whole thing would shrink dramatically with the logic included in the FPGA and the remaining bits as SMD
I did order a Tang dev board... ugh... $$$ flying out of my wallet 😄
 [VRN], 

Baz — 5:23 PM
The schematics for the Tang Nano are published. So use any what you need (I think that is a JTAG, HDMI, and FLASH), put that plus surface mount level shifters, and standardize a footprint (I started with 18 pin headers in a square with empty space in the middle).
 [VRN], 

Baz — 5:23 PM
I got one a couple of weeks ago.

BlueTip [VRN],  — 5:24 PM
I figured it was neat enough to get and there will always be some use for it

Baz — 5:24 PM
You ok if I try to archive this conversation?

BlueTip [VRN],  — 5:24 PM
sure!... I can do you one better and give you also access to the repo where I'm storing this exploratory sturf
Where it ends up I'm flexible

Baz — 5:25 PM
Ok. Feel free to also put stuff in the repo I shared. Your call.

BlueTip [VRN],  — 5:26 PM
Let me get the FPC stuff rerouted and see what it looks like. After that we can figure it out
It's probably not that helpful if your target is already SMD and an FPGA package without the dev-board. In that case, you  won't have the same constraints, but bits may be useful.
one problem with these FPC connectors is plug/unplug wear cycles are very low (like 10-30 cycles) 😄 
makes me wonder how my GIME-Z is holding up 😄 probably plugged/unplugged those 50 times
 [VRN], 

Baz — 5:44 PM
I think we need to properly define the crieria and constraints before a target is chosen. My only focus right now is what is a minimum design so that we can observe the GIME operating (ie a breakout). If the first prototype can plus into the breakout so much the better.

captainkirchoffRole icon, Server Booster — 5:46 PM
not complaining but if anything needed a channel, it would be this IMO

BlueTip [VRN],  — 5:52 PM
You are certainly not being taken as a complainer 😄 I agree -sorry for flooding general hardware.
 [VRN], 

Baz — 6:15 PM
That’s why I was thinking it may be better in a GitHub discussion, with threads. It will get organized and archived that way. I notice that the same subjects get rehashed on Discord because it’s so hard to see what has already been said.

captainkirchoffRole icon, Server Booster — 6:22 PM
Nah go on here as long as you are collecting input
then Github or whatever
