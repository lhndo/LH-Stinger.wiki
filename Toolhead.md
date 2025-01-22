**Contents:**

<!--ts-->
- [Toolhead](#toolhead)
    - [Assembly](#assembly)
    - [Tensioner Block](#tensioner-block)
- [Probe](#probe)
    - [QuickDraw Probe](#quickdraw-probe)
    - [Toolhead Probe Dock](#toolhead-probe-dock)
- [Bowden Length](#bowden-length)
- [Cable Routing](#cable-routing)

<br>
<!--te-->

![](Images/Log/toolhead_a.jpg)

<br>

<br>  

# Toolhead

[**Toolhead** - Online CAD Viewer  ](http://tiny.cc/lhs-toolhead)  

<br>

### Assembly

**Toolhead Part List:**

| Type | Item  |  Quantity |
|---|---|---|
Cooling Fan | Radial 5015 | 2
Cooling Fan | Axial 4010 | 1
Hotend | Phaetus Dragon HF | 1
Extruder | Orbiter V2.0 | 1
Heat Insert | M3 Long 4.6x5.7 | 4
Heat Insert | M3 Short 5x4 | 7
Nut Hex | M3 | 1
Screw Button Head | M3 12mm | 2
Screw Button Head | M3 16mm | 4
Screw Button Head | M3 20mm | 4
Screw Button Head | M3 40mm | 4
Screw Button Head | M3 8mm | 2
Washer | M3 7x0.5mm | 2

<br>

:exclamation: Recommendations: 
* Start by setting up the [Toolhead Probe Dock](#toolhead-probe-dock). If the magnet installation fails you might need to re-print the toolhead.
  
* Fully build and assemble the toolhead off the printer. Mount it onto the X MGN12H rail cart (detached from the linear rail) and have it sit on a dummy plastic rail holder (part of Other Parts.3mf).    

The same procedure can be used for servicing the toolhead off the printer by disconnecting it from the Tensioning Block and sliding it off the rail onto a dummy plastic rail holder.




<br>

![](Images/Guide/toolheadhardware2.png)

<br>

- The heated insert in this location has to be done with the iron sideways at 90°
  - The hole should self align the insert, but if there are issues with that, you can heat up the brass part and then insert a screw though the backside to fix the alignment.

![](Images/Guide/thins.png)  

<br>
Toolhead Assembly Video:

https://github.com/lhndo/LH-Stinger/assets/42773937/e78657a8-f34e-4cee-94e4-286ffe866ce1

<br>
<br>

### Tensioner Block

**Tensioner Block Part List:**
| Type | Item  |  Quantity |
|---|---|---|
|Heat Insert | M3 Long 4.6x5.7| 3
|Heat Insert | M3 Short 5x4|2
Screw Button Head | M3 6mm | 2
Screw Countersunk | M3 16mm | 1
Screw Socket Head | M3 12mm | 3
Screw Socket Head | M3 40mm | 1

<br>

![](Images/Guide/xtensblock.png)  

<br>

- Sand flat the mating area of the tensioner block and clean any hanging bridges, or obstructions from inside the cavity which holds the sliding toothed block. 
  
![](Images/Guide/sandx.png)  

<br>

- If you have difficulties inserting the belt loop on the left side of the belt tensioner, then try wetting the belt, or dipping it in soapy water to decrease friction, and push the belt in with a pair of pliers.
  
![](Images/Guide/beltloop.png)
  
![](Images/Guide/x_belt.png)  

>[!TIP]
> * A part with larger tolerances ( *AC Toolhead Tensioner Inner - Tolerance ++.stl* ) is included in the default Printer Parts.3mf  project file
>  This can be identified by the dot feature on the side 
> 
> ![](Images/Guide/xtol.png)

<br>

- The two side screws are used to add extra stiffness to the assembly by clamping the linear rail cart.  
   This solution showed a considerable improvement in resonance testing.
1. Add a threadlocker to the screws (1)
2. Tighten the screws into the block while keeping an eye to the side gap between the cart and the toolhead (2).   
   The screws should be snug against the cart, but not so they would bend the printed part (too much :smiley: )

![](Images/Guide/xclamp.png)

<br>

# Probe



### QuickDraw Probe

<br>

**QuickDraw Probe Part List:**
| Type | Item | Quantity |
|---|---|---|
|Microswitch| Omron D2F-5| 1
|Magnet | 6x3 mm | 2
|Screw Cap Head | M2.5 8mm | 2

<br>

##### Installation Steps

1. Get familiar with the orientation of the switch and the screws by checking the taper of the side slots

![](Images/Guide/QD.png)

2. Measure the magnets (6x3mm) and the inner diameter of the magnet sockets
3. Use a 6mm drill bit to clear up the holes, or reprint the part using shrink compensation if needed
4. Cut the middle pin of the microswitch and insert it into the printed body
5. Push the microswitch pins into the adjacent wall so there's enough room for the magnet
6. Make sure the polarity of the magnets matches between the toolhead dock and the probe 
     * The polarity between the right and left side doesn't as matter much, but it is usually recommended to have them opposite
     * If you do so, then make absolutely sure the probe is oriented in the correct way, with the screws facing right, and the microswitch button closer to the front of the printer, and it matches the ones installed inside the toolhead dock 
7. Insert the magnets fully and make sure they are absolutely level 
8. Use a multimeter to check the switch and the continuity of the magnets when done
    
<br>

**Assembly Video:**  
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/kusA4ySgTvc/0.jpg)](https://www.youtube.com/watch?v=kusA4ySgTvc)

<br>

### Toolhead Probe Dock

<br>

**Toolhead Part List:**

| Type | Item  |  Quantity |
|---|---|---|
|Magnet | 6x3 mm | 4
| Wire | Endstop cable | 1

<br>

##### Installation Steps

- Clean up any excess plastic from the holes and check the diameter before inserting the magnets. A 6mm drill bit can be helpful in this case 
- Getting the magnets stuck in the wrong place during insertion is not easiest thing to deal with 
  - In case this happens and you can absolutely not remove or insert them fully, try heating up the magnet with a soldering iron and then push it in place white supporting the printed part



1. Strip a slightly longer section of wire and twist the strands together.  
2. Insert the cable in the dock and out of the magnet holes.  
   The wiring order doesn't matter since the microswitch just closes or opens the circuit
3. Push the magnets (two on each side, four in total) in the holes of the dock while keeping the cable compressed on the side.
   * Make sure the the polarity of the magnets matches the probe if you assembled that one first. If not, then it is usually recommended to have them opposite between each side, but it doesn't matter much
   * The magnets should be absolutely level and protrude less than 1mm from the dock
4. Trim the excess cable

>[!TIP]
> If the magnets are too loose then you can insert another dummy wire on the side of wall of the hole to secure it better 

![](Images/Guide/tp1.png) 

<br>

- When done. measure the continuity between the magnet and the cable at the other end
- The Probe wire is inserted though the following holes and secured with a zip cable tie
  
![](Images/Guide/qdwire.png) 


<br>

# Bowden Length

<br>

**Toolhead**

- ~12.30 mm for Orbiter 2.0 and Dragon HF
- Flat cut on the hotend side, tapered bore on the extruder side
  
![](Images/Guide/bowden.JPEG)

**Reverse Bowden**

- 60 cm

<br>

# Cable Routing

Note: The fan cables are glued to the outside face of the blower fans

<br>


![](Images/Guide/t1.JPEG)
![](Images/Guide/t2.JPEG)
![](Images/Guide/t3.JPEG)
![](Images/Guide/t4.JPEG)