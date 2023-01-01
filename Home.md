# Welcome to the Easythreed X1 plus wiki!
This printer was Easythreed X1 but I took it, redraw it and completely upgrade it to new printer. 


**Frame**: 
Begin with Z axis bottom, put it on rods (don't forget to add nuts into before). Then add it to frame front and back (nuts and Y bushings first) and screw it together with original M3 screw worms. Assembly Z carriage, put it on rods, add extrusion (printed/aluminium) and complete Z axis. Lastly assambly X axis and put it together. At the end complete X carriage with hotend.

**Extruder**: 
[Compact Bowden Extruder](https://www.thingiverse.com/thing:275593)

**X carriage**: 
[Carriage](https://www.thingiverse.com/thing:4877136)
I used e3d_v6_carriage_holder_x4.stl and e3d_v6_holder_cap_x4_with_tab.stl from this guy. To tab I just add 12V 5015 blower to blow on the end of nozzle. CAREFUL! The blower is powerful and can cause high temp drops, so use silicone sock on heatblock to prevent it. 

**Electronics box**: 
It is designed to hold original board with Raspberry Pi Zero. You can use it without, but it will be hard with lack of any control options. You can add 40mm fan to cool down drivers on board. 

Bill of material: 
* Frame 
  * X axis rod (original = 228mm) - 2x
  * Y axis rod (original = 203mm) - 4x 
  * Z axis rod (original = 213mm) - 2x 
  * Aluminium extrusion 2020 215mm - 1x 
* Electronics
  * Original controller board
  * Raspberry Pi Zero W 
  * 4010 axial fan - 1x for electronics cooling
* E3D V6 hotend clone with fan (better with PTFE heatbreak than all-metal)
* Extruder
  * 608ZZ bearing - 1x 
  * MK8 hobbed pulley - 1x 
  * M5 push-fit bowden connector - 1x 
  * 3mm spring - 1x
  * PTFE tube 4/2mm 40cm  
* Steppers
  * Nema 17 (17HS3401) - 3x for X, Y and Z axis
  * Nema 17 pancake (17HS4026) - 1x for extruder 
* XY motion
  * Endstop - 3x original 
  * GT2 belt 3mm: 
    * around 40cm X axis
    * around 50cm Y axis
  * Original idler pulley - 2x 
  * GT2 6mm pulley 16 tooth 5mm bore - 2x 
* Z motion
  * M8 threaded rod - around 20cm 
  * M8 nut - 1x
  * Motor coupler rigid 5/8mm 25mm long
* Print bed 
  * Original lower bed
  * Original spring - 4x 
  * Original screw and nut - 4x 
  * Original upper bed 
  * Glass (120x100x3mm) - 1x 
* M3 screw - many, I used socket cap type head but you can use any other, from 6mm to 40mm
* M3 nut - many


Images: 
![Front view](https://github.com/wodzir/Easythreed-X1-plus/blob/main/Images/Screenshots/Easythreed%20X1%20plus%20v52%20front.png)
![Side view](https://github.com/wodzir/Easythreed-X1-plus/blob/main/Images/Screenshots/Easythreed%20X1%20plus%20v52%20side.png)
![Back view](https://github.com/wodzir/Easythreed-X1-plus/blob/main/Images/Screenshots/Easythreed%20X1%20plus%20v52%20back.png)