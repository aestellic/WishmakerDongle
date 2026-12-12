# 3D-Printed Case

Here you will find the files needed to 3D-print and/or modify the case.

## Printable Files

`WishmakerDongleCase.zip` contains various .3mf files that will assemble into the case for the Wishmaker Dongle.

These .3mf files can be loaded into your slicer of choice and printed. I recommend using PETG filament with these settings (located in the "Others" tab in OrcaSlicer):
![OrcaSlicer Settings](/images/manufacturing/orcaslicer_settings.png) 

All parts of the case are designed to be printed without supports. The top of the lid, bottom of the base, and bottom of the switch/button covers should be printed flat against the bed.

> Note: Make sure to print at least two button covers! Also, the case snap-fits together, so there's a chance you may need to print it a few times to get the tolerances correct. If it doesn't fit together the first time, you'll need to adjust the scale of the object(s) in your slicer or modify the source files.

## Source Files

`WishmakerDongleCase.FCStd` is the FreeCAD source file. 
This is a (mostly) parametric model, and as such, has a spreadsheet that controls (most of) the dimensions for the case.

`WishmakerDongleCase.step` is a STEP file for people who'd prefer to work with programs other than FreeCAD.

> Note: The buttons are misaligned in the Pico model I utilized, so the button covers may look a bit wonky in your CAD program. Once you actually print it, it should line up correctly.