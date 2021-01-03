Depending on your particular printer and setup, you are going to need particular bed clearing commands.
Here are a few, based on a printer with a 200 by 200 mm bed
To have them go the other way(i.e. with the x and y axis flipped) just switch the x's and y's

***

## Down The y axis at three points on the x axis:
![](https://raw.githubusercontent.com/Zinc-OS/continuousprint/master/document_2.png)

> M17 ;enable steppers
M91 ; Set relative for lift_
G0 Z10 ; lift z by 10_
G90 ;back to absolute positioning_
M190 R50 ; set bed to 25 for cooldown_
G0 X0 Y200;_
G0 Z0.3;_
G0 Y0;_
G0 Y200;_
G0 X100;_
G0 Y0;_
G0 Y200;_
G0 X200;_
G0 Y0;_
G0 Y200;_
G28 ; home_

## Down The y axis at 10 points on the x axis:

> M17 ;enable steppers_
M91 ; Set relative for lift_
G0 Z10 ; lift z by 10_
G90 ;back to absolute positioning_
M190 R50 ; set bed to 25 for cooldown_
G0 X0 Y200;_
G0 Z0.3;_
G0 Y0;_
G0 Y200;_
G0 X20;_
G0 Y0;_
G0 Y200;_
G0 X40;_
G0 Y0;_
G0 Y200;_
G0 X60;_
G0 X80;_
G0 Y0;_
G0 Y200;_
G0 X100;_
G0 Y0;_
G0 Y200;_
G0 X120;_
G0 Y0;_
G0 Y200;_
G0 X4140;_
G0 Y0;_
G0 Y200;_
G0 X140;_
G0 Y0;_
G0 Y200;_
G0 X160;_
G0 Y0;_
G0 Y200;_
G0 X180;_
G0 Y0;_
G0 Y200;_
G0 X200;_
G0 Y0;_
G0 Y200;_
G28 ; home_
`
