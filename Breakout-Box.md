**Contents**
- [Assembly](#assembly)
- [LHS Breakbeat Board](#lhs-breakbeat-board)
  - [Specifications](#specifications)
- [Printer Cable Lengths](#printer-cable-lengths)
- [Cable Routing](#cable-routing)
- [Breakout Wiring Harness](#breakout-wiring-harness)
  - [Wiring Harness Diagram](#wiring-harness-diagram)
  - [Ebox Connection](#ebox-connection)
  - [Notes](#notes)
- [Issues](#issues)



<br>

## Safety

>[!IMPORTANT]  
> * Please ensure you read the [**Safety**](Safety) section of this guide 
> * Do not hot-plug connectors while the printer is turned on
> * The board is passive so any miswiring or short will be reflected on the mainboard, and will most probably damage it
> * Inspect your electronics periodically and don't leave the printer unattended

<br>

**Disclaimer**

>*This is a DIY (Do-It-Yourself) experimental project. This PCB is provided "as is" without any guarantees or warranty, and is not certified for any commercial or critical applications. Use it at your own risk. 
The creator assumes no liability for damages or injuries resulting from its use, including but not limited to fire, electric shock, personal injury or property damage.*
>*By using this PCB, you agree to the terms of this disclaimer.*

<br>

<br>

![](Images/Guide/breakbeat.png)

<br>

# Assembly
[**Breakout Box** - Online CAD Viewer  ](http://tiny.cc/lhs-breakout)        

![](Images/Guide/breakout.png)


<br>

**Breakout Box Part List:**

| Type | Item  |  Quantity |
|---|---|---|
| Board | LHS Breakbeat | 1
Heat Insert| M3 Short 5x4 | 9
Screw Countersunk | M3 10mm | 10
Screw Socket Head | M3 12mm | 1
Screw Socket Head | M3 30mm | 1
T-Nut - Drop In | 3030 - M3 | 2

<br>

**Assembly Video:**

https://github.com/lhndo/LH-Stinger/assets/42773937/23c60d3a-53c7-439f-947f-718dec9dadb5

<br>

<br>

![](Images/Guide/bbhardware.png)

![](Images/Guide/breakout2.png)



<br>

# LHS Breakbeat Board

**Project:**
https://github.com/lhndo/LH-Stinger/tree/main/PCB/LHS%20Breakbeat

**Schematic:**
https://github.com/lhndo/LH-Stinger/blob/main/PCB/LHS%20Breakbeat/LHS%20Breakbeat%20-%20Schematic.pdf

**PCB Layout:**


![](Images/Guide/bbpcb.png)

![](Images/Guide/breakbeat_ref.png)

**Notes**

* The **F SENS** and **Tach** pins are shared and cannot be used at the same time.  That line also includes a protection diode mainly intended for the Tach reading
* If CAN bus is used, then the FAN HE port is for the High and Low data lines, while the XT 30 connector supplies power

<br>

## Specifications

Note: these guideline limits are on top of your mainboard specifications, along with the wires and connectors used for the wire harness.

Circuit | Limit
--|--
Hotend Heater | 24V, 115W, 4.8 A 
Bed Heater | 24V, 220W, 9.2 A
Fans | 24V, 2 A 
RGB/5V | 2A
Steppers | 2.7 A

<br>

# Printer Cable Lengths

The cable lengths are approximate and designed to accommodate the suggested cable management which can be found in the CAD and in the Cable Routing section below.  

Test for fitting before cutting if your existing wires are already close to the recommended size.   

#### Toolhead
Cable | Length
-|- 
 Toolhead | 100-115 cm 

_For all components part of the toolhead._  
_On an unenclosed setup the toolhead wire loom can be routed on the outside of the Z pillar, requiring a shorter cable._  

#### Bed
Cable | Length
-|- 
Bed | 70-80 cm

#### Motors
| Cable | Length |
---|---
X Motor  | 38 cm
Y Rear Motor  | 26 cm
Y1 Front Motor  | 52 cm
Z Left Motor  | 6.5 cm
Z1 Right Motor  | 38 cm

#### Endstops
Cable | Length
-|- 
X Endstop  | 46 cm
Y Endstop  | 27 cm
Z Endstop  | 25 cm

#### Fans
Cable | Length
-|- 
Aux Fans | 80-90 cm

<br>

# Cable Routing


Note: the Yellow (Toolhead) route is set in this position for future enclosure compatibility.  
If your wires are not long enough, then you can route it the normal way, along the outside of the Z extrusion.


![](Images/Guide/lhsb_wiring.png)

* Route the bed cable in the way it's illustrated below, by clipping it to the Z pillar and forming the shown loop.
* This will prevent it from being snagged on the breakout box during large bed movements.

![](Images/Guide/bed_wiring.png)

:exclamation: Note:

Due to the limited space it is advised to bend the bed cable towards the top to achieve a larger bending radius.
You might have to carefully trim your cable heatsink if it's too long and inhibits bending. 

<br>

![](Images/Guide/breakbeat_cable.png)


* The XT60U-M variant has a smaller footprint and will give you more space to work with than the standard connector

![](Images/Guide/xt60.png)

<br>

# Breakout Wiring Harness

* For ease of installation you can tape wire bundles together at certain intervals 

![](Images/Guide/h1.jpg)

<br>

* The wire bundles are then inserted in the Techflex (12.7mm Split or larger) sleeve and terminated with smaller sleeve segments that merge with the main one. 
* You can finish by tying the ends together with PCV or cloth tape. 

![](Images/Guide/h2.jpg)

## Wiring Harness Diagram

![](https://github.com/lhndo/LH-Stinger/blob/main/PCB/LHS%20Breakbeat/LHS%20Breakbeat%20-%20Wiring%20Harness.png?raw=true)

<br>

## Ebox Connection




* **More information in regards to wiring the mainboard side can be found in the [[Ebox]] section.** 

<br>

## Notes

* The FYSETC boards have flipped JST pinouts for the thermistors on the main board.
* The FYSETC have flipped fan polarity on the main board. 

Please check the [[FYSETC Kit]] section for notes of any required changed from the shipped version.


<br>


# Issues


## Issue 1001:

<hr>

**Unreliable Hotend Thermistor Reading**

_The PWM value of the hotend heater is seen to pulsate between 0-100% which has been traced back to the PT1000 thermistor ground supply._  
_This is due to a mismatch in ground levels between the PSU and the mainboard_   

**Fix:**

This issue can be solved by sourcing ground from a different place, closer to the MCU point of reference.
<br>

1. Cut the fork terminal off the DC -v "Ground" wire  
 
![](Images/Guide/bbfix0.png)

2. Solder splice an AWG 22/24 cable extension and terminate that with a JST XH crimp and connector

![](Images/Guide/bbfix1.png)

3. Plug the JST connector as shown

![](Images/Guide/bbfix2.png)

<br>

Note: if you experience other issues in regards to maintaining the hotend heating power at very high fan values, then it's recommended to install the [AUX Fan Aero Diverter](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Toolhead/UHF_AUX_Aero_Diverter). This is required due to the large footprint of the heater block exposed to cooling.  

<br>
<br>
