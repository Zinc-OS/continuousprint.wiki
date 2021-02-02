Depending on your particular printer and setup, you are going to need particular bed clearing commands.
Here are a few, based on a printer with a 200 by 200 mm bed.
If you want them to go the other way(i.e. with the x and y axis flipped) just switch the x's and y's

***

## Down The y axis at three points on the x axis:
![](https://raw.githubusercontent.com/Zinc-OS/continuousprint/master/document_2.png)

``` M17 ;enable steppers
M91 ; Set relative for lift__
G0 Z10 ; lift z by 10__
G90 ;back to absolute positioning__
M190 R25 ; set bed to 25 for cooldown__
G0 X0 Y200;
G0 Z0.3;
G0 Y0;
G0 Y200;
G0 X100;
G0 Y0;
G0 Y200;
G0 X200;
G0 Y0;
G0 Y200;
G28 ; home
```
## Down The y axis at 10 points on the x axis:

``` M17 ;enable steppers
M91 ; Set relative for lift
G0 Z10 ; lift z by 10
G90 ;back to absolute positioning
M190 R25 ; set bed to 25 for cooldown
G0 X0 Y200;
G0 Z0.3;
G0 Y0;
G0 Y200;
G0 X20;
G0 Y0;
G0 Y200;
G0 X40;
G0 Y0;
G0 Y200;
G0 X60;
G0 X80;
G0 Y0;
G0 Y200;
G0 X100;
G0 Y0;
G0 Y200;
G0 X120;
G0 Y0;
G0 Y200;
G0 X4140;
G0 Y0;
G0 Y200;
G0 X140;
G0 Y0;
G0 Y200;
G0 X160;
G0 Y0;
G0 Y200;
G0 X180;
G0 Y0;
G0 Y200;
G0 X200;
G0 Y0;
G0 Y200;
G28 ; home
```
