# Circut Design
***Main Circut***
[![](http://i.imgur.com/TnDVD0V.png)](http://i.imgur.com/TnDVD0V.png)
**Click on the image to make it bigger**

***Sense HAT***  
*Use jumper cables to connect from senseHAT to Raspberry Pi*  
![](http://i.imgur.com/sp05hZj.png)  
_https://pinout.xyz/pinout/sense_hat_  


***MOSFET Switch***  
![](https://ae01.alicdn.com/kf/HTB17zrbJVXXXXXXaXXXq6xXFXXX0/WS16-Trigger-F5305S-PMOS-Switch-Module-FET-MOS-Field-Effect-Transistor-3V-5V-12V-24V-36V.jpg)  
___
## Assembly
### Cutting Holes in a coolerbox
***Tip: Heat up the blade you're cutting with. It makes the cutting easier.***  
***You can cut the holes wherever you desire.***
***First we cut holes for peltiers.***  
![](http://i.imgur.com/IbJGLyn.jpg)  
![](http://i.imgur.com/0J3M195.jpg)  
*If mistakes are made in cutting you can use silicon to fix them.*  
#### Hole for the senseHAT shield
![](http://i.imgur.com/LYOVu2J.jpg) 
## Fan hole  
![](http://i.imgur.com/Oa8j1AL.jpg) 
***This is on the cover of the cooler***  
### Peltier
We are gonna use nailing plates.  
We put Peltier element between two nailing boards and put termopasta on both sides of Peltier.
![](http://i.imgur.com/qF4PDlQ.jpg)
Then put the heatsink on the plate.
![](http://i.imgur.com/LU0TnVG.jpg)
Then use angle brackets and a nailing plate to fix the position of the heatsink.  
![](http://i.imgur.com/u9Ux4DN.jpg)  
*Do the same actions for the both Peltier elements.*  
*You can use wago connectors to connect the different elements to the Peltier like resistors or solder them together.*
### Raspberry Pi - pin connections
You have to make yourself a ground pin header since Raspberry Pi does not have enough ground pins.
![](http://i.imgur.com/ra2Fdil.jpg)
Follow the pin layout for sense HAT. Additionally, add jumper cables to following pins.  
* BCM 17 - Heating Peltier
* BCM 27 - Cold Peltier
* BCM 22 - Fan
Should look like this.  
![](http://i.imgur.com/WVJGfRM.jpg)  
Then connect the required jumper cables to their respective counterparts on sense HAT.  
# MOSFET Switches

### Fan Switch
![](http://i.imgur.com/9KSOJQR.jpg)  
Cut off the male part of the jumper cable. Attach it to the respective place on the switch.  
For the 5V voltage, use Raspberry Pi 5V pin.
## Peltier switches
***Connect the Control signal ground to ground header and signal to the respective pin at RPI.***
![](http://i.imgur.com/PFwvIec.jpg)
***Connect the peltier Positive and Ground to Peltiers output.***
![](http://i.imgur.com/GlG3i1L.jpg)
***Then connect the power source to input.***
![](http://i.imgur.com/adLr5zo.jpg)
***When MOSFET is on the led indicator will turn on.***
## Final Product
![](http://i.imgur.com/HIhe9gN.jpg)  
![](http://i.imgur.com/FvYd3sJ.jpg)  
![](http://i.imgur.com/RwlWTSi.jpg)  

***You can use Tie Mounts to do some sort of cable management.***