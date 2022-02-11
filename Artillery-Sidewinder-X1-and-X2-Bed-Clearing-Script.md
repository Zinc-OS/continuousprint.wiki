# Clear Bed from the Back
This script clears the bed from front -> back. Meaning the part will be ejected from the back of the printer.
I created this "Bed Dozer" to help in reaching smaller pieces: https://thangs.com/willindiana/Sidewinder%20X1%20Bed%20Clearing%20Dozer%20for%20Continous%20Printing-50099?manualModelView=true
```
M17 ;enable steppers
G91 ; sets relative positioning
G1  Z5 F3000 ; Move Z Up just a little 
G28 Y F3000 ; Home Y so bed is facing back of printer
G90 ; Set Absolute Movements
G0 X295 F3000 ; Move X to far right
G28 Z F3000; Home Z Down
G91 ; Set Relative Movements
G0 Z1 F3000 ; Move Z just a bit higher to not drag head
G90 ; Set Absolute movements
G0 Y245 F3000 ; Sweep Y
G28 ; home
```