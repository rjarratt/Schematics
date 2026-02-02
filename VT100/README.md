# VT100 Schematics

This directory contains a partial schematic for an early VT100. Currently only the Elston Monitor Board.

The [Feb 82 printset](https://bitsavers.org/pdf/dec/terminal/vt100/MP00633_VT100_Schematic_Feb82.pdf) has a schematic for this board on p58 of the PDF).
My earlier board seems to follow mostly the same schematic (including component references, values etc), but my board differs in some substantial ways. Q414 in 
particular seems to be a BU411 and nothing like the BU407D in the Feb 82 schematic, but I also have CR406 installed on my board, which the Feb 82
printset shows as optional, presumably because a BU407D includes the diode.

The other big difference is the absence of the 555 (E1 in the Feb 82 schematic) that drives Q413. I have not reverse engineered the lower 
half of the schematic because the problem is to determine whether Q414 as installed on my board is correct or not.

Note that the PCB design is not done at all, I have not chosen footprints for the components, nor laid out any traces.
