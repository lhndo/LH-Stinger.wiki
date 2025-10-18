## Contents:
- [Contents:](#contents)
- [Safety](#safety)
- [Octopus Pro Wiring](#octopus-pro-wiring)
  - [Configuration Notes](#configuration-notes)
- [Ebox Assembly](#ebox-assembly)
  - [Hardware Views](#hardware-views)
- [Ebox Cable Lengths](#ebox-cable-lengths)
- [Ebox Wiring](#ebox-wiring)
- [Tips](#tips)

<br>

## Safety

>[!IMPORTANT]  
> Please ensure you read the [**Safety**](Safety) section of this guide. 


<br>

**Disclaimer**

>*This is a DIY (Do-It-Yourself) experimental project. This information is provided "as is" without any guarantees or warranty, and is not certified for any commercial or critical applications. Use it at your own risk. 
The creator assumes no liability for damages or injuries resulting from its use, including but not limited to fire, electric shock, personal injury or property damage.*
>*By using this you agree to the terms of this disclaimer.*

<br>
<br>

## Octopus Pro Wiring

![octopus wiring](Images/ebox_wiring.png)
![](Images/Guide/wire_back.png)

_Note: The WAGO connector holders are attached with strong double sided mounting tape._


<br>

### Configuration Notes


**Stepper Jumpers**:

* The steppers (**TMC2240**) are set up in the default configurations with  all four jumpers set to **SPI** mode
*  **X**, **Y** and **Y1** drivers have their power jumper set to the **Motor Pwr** (36V) position 


![Drivers Jumpers](Images/Guide/driver.png)

**Stepper Mapping**:

| Driver  | Motor  |
|---|---|
|**X**|*X Motor*|
|**Y**|*Y Rear Motor*|  
|**Y1**|*Y Front Motor*|
|**Z**|*Z Left Motor*|  
|**Z1**|*Z Right motor*|  
|**E**|*Extruder Motor*|  

<br>

 ⚠️ Lower the stepper current from 1.6A to 1A if testing the printer with the Ebox door open and no active cooling. You might experience shutdown driver errors otherwise.

 <br>

**MAX31865**:

For the 2 wire PT1000 hotend thermistor connected to the Octopus Pro though the MAX31865 IC you need to set the dip switches to the following positions:  
**1 ON | 2 ON | 3 OFF | 4 ON**

<br>

![2 wire PT1000 w MAX31865](Images/Guide/max.png)

<br>


<br>

## Ebox Assembly

<br>

[**Ebox** - Online CAD Viewer  ](http://tiny.cc/lhs-ebox)   

<br>

**Main Components List:**

| Type | Item  |  Quantity |
|---|---|---|
| Mainboard| Octopus Pro v1.1 h723| 1
| Host | BTT Pi v1.2 | 1
| Fan | Axial 6025 | 2
| PSU | Meanwell LSR-350-24V | 1
| PSU | Meanwell  LRS-150-36V | 1
| Connector | WAGO 221 5pos | 3
| Power Socket | 3P Fused Terminal  | 1

<br>

**Ebox Part List :**

| Type | Item  |  Quantity |
|---|---|---|
Magnet | 6x3 mm | 4
Heat Insert| M3 Short 5x4  |50
Screw Button Head| M3 10mm  |	3
Screw Button Head| M3 20mm  |	1
Screw Button Head| M3 6mm  |	5
Screw Button Head| M3 8mm  |	3
Screw Countersunk| M3 10m |	17
Screw Countersunk| M3 20mm  |	1
Screw Countersunk| M3 8mm  |10
Screw Countersunk| M4 10mm  |	3
Screw Socket Head| M2.5 8mm  |	4
Screw Socket Head| M3 30mm |	8
Screw Socket Head| M3 8mm  |	8

<br>
<br>

- The following part groups have to be glued together with CA glue

![ebox glue](Images/Guide/eboxglue.png)

- Glue the support standoffs on the back of the mainboard mount

![ebox glue](Images/Guide/eboxmount.png)

<br>

### Hardware Views


**View Map:**

![ebox glue](Images/Guide/ebox_all.png)

**Sections:**

*Note: The heat inserts are set into the back of the fans depending on your screw size.*
![ebox glue](Images/Guide/ebox_A.png)

![ebox glue](Images/Guide/ebox_B.png)

![ebox glue](Images/Guide/ebox_C.png)

![ebox glue](Images/Guide/ebox_D.png)

![ebox glue](Images/Guide/ebox_E.png)

![ebox glue](Images/Guide/ebox_F.png)

![ebox glue](Images/Guide/ebox_G.png)


<br>


## Ebox Cable Lengths

#### Fans
Cable | Length
-|- 
Ebox Fans | 23 cm

_* To be updated_

<br>

## Ebox Wiring  

![LHS Ebox Power Wiring Diagram](Images/LHS%20Power%20Wiring.png)

<br>

* Due to size constraints, the fork terminals that connect to the main PSU might need to be bent slightly at an angle following the cable direction depending on the type used. 

![hinge](Images/Guide/fork.png)

<br>

* The main wire loom is secured with a zip tie though the holes in the cable guide    
  It is easier to install it by having the outer insert piece loose

![hinge](Images/Guide/eboxzip.png)

<br>



## Tips
* Please ensure you read the [**Safety**](Safety) section of this guide. 
* Ask for professional help when dealing with AC connections
* Always disconnect the power cable when working on the electronics or opening the box exposing the AC side
* Use the appropriate tools for crimping (check the BOM for recommendations)  
* Do not tin wires going into ferrules or fork connectors
* Do not tin or use ferrules for wires going to Wago splice connectors
* Check the tightness of spade connectors (when NOT powered) and inspect the AC socket area from time to time to check for any signs of damage due to arcing or heat. This is a known point of failure that has been observed on other printers in the past

#### Videos

* Crimping Fork Connectors: https://www.youtube.com/watch?v=goxVeefDpQg
