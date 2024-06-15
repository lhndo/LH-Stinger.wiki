## Contents:
- [Contents:](#contents)
- [CAD](#cad)
- [Octopus Pro Wiring](#octopus-pro-wiring)
  - [Wiring Diagram](#wiring-diagram)
  - [Configuration Notes](#configuration-notes)
- [Assembly](#assembly)
- [Tips](#tips)

<br>

>[!IMPORTANT]  
> Please ensure you read the [**Safety**](Safety) section of this guide. 
<br>

## CAD

[Ebox - Online CAD Viewer](https://undoz.autodesk360.com/shares/public/SH30dd5QT870c25f12fc42308c997088bb35?mode=embed)

<br>

## Octopus Pro Wiring

![octopus wiring](Images/ebox_wiring.png)
![](Images/Guide/wire_back.png)

_Note: The WAGO connector holders are attached with strong double sided mounting tape._


<br>

### Wiring Diagram  

![LHS Ebox Power Wiring Diagram](Images/LHS%20Power%20Wiring.png)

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

## Assembly

- The following part groups have to be glued together with CA glue.

>Note: The latest EBox revision contains screw-in hinges that don't require gluing.

![ebox glue](Images/Guide/eboxglue.png)

<br>

- The hinges are connected using a filament segment as a pin
  
![hinge](Images/Guide/eboxhinge.png)

## Tips

* Ask for professional help when dealing with AC connections
* Disconnect the power cable when working on the electronics or opening the box exposing the AC side
* Use the appropriate tools for crimping (check the BOM for recommendations)  
* Do not tin wires going into ferrules or fork Connectors
* Do not tin or use ferrules for wires going to Wago splice connectors

#### Videos

* Crimping Fork Connectors: https://www.youtube.com/watch?v=goxVeefDpQg
