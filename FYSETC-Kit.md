
- [Fysetc - LH Stinger Kit -  Rev 2](#fysetc---lh-stinger-kit----rev-2)
- [Overview](#overview)
- [Printed Parts](#printed-parts)
- [Configuration](#configuration)
    - [Firmware](#firmware)
    - [Klipper](#klipper)
- [Wiring](#wiring)
- [Kit Notes](#kit-notes)
    - [PEI Sheet](#pei-sheet)
    - [Sherpa Mini](#sherpa-mini)
    - [E Driver Wiring - Optional](#e-driver-wiring---optional)
    - [Phaetus Dragon UHF](#phaetus-dragon-uhf)
    - [UHF Aux Fan Aero Diverter](#uhf-aux-fan-aero-diverter)
    - [ADXL](#adxl)
- [Errata](#errata)
- [Rev 2 Kit](#rev-2-kit)
  - [Issues](#issues)
- [Rev 1 Kit](#rev-1-kit)
  - [BOM Changes](#bom-changes)
  - [Issues](#issues-1)







<br>

#  Fysetc - LH Stinger Kit -  Rev 2 

***You can identify the Rev 2 kit variant based on the Breakout board version (v1.01), or by checking if the CFRP carriage plates are already epoxied.***  

**Notable Changes:**
- The CF carriage is now pre-epoxied
- Stepper motor shafts are now 30mm for better double shearing support
- Printer wiring is trimmed to specified lengths
- BOM fastener and magnet quantities have been adjusted
- Z foam pads changed to softer variants
- FR4 PCB Y tensioner retainer plate is now included
- 48V PSU changed to Delta
- Breakout board updated to V1.01 specifications
- Most wiring issues have been resolved

**Possible issues:**
- Check [Rev 2 Kit Errata](#rev-2-kit)


<br>


# Overview

You can check out a great overview video of the unboxing and build process by [@LimboBuilds](https://www.youtube.com/@LimboBuilds)

[![](Images/Guide/yt.png)](https://www.youtube.com/watch?v=kGeDKnkNh3M)

https://www.youtube.com/watch?v=kGeDKnkNh3M

<br>


# Printed Parts

Ready made Orca slicer Plates are available:
https://github.com/lhndo/LH-Stinger/tree/main/STL

Select the **FYSETC** labeled plates and omit the parts which these replace. 


![](https://raw.githubusercontent.com/lhndo/LH-Stinger/main/Images/prev_o_printer.png)



If you prefer to download the individual parts instead of the 3mf, then the following **additional** parts are required to match the component configuration of the **FYSETC** kit:

* **Toolhead:**       [**Toolhead Dragon UHF + Sherpa Mini**](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Toolhead/Toolhead%20Dragon%20UHF%20%2B%20Sherpa%20%20Mini%20-%20%40LH)  

* **Aux Fan:**  [**Flap UHF x2**](https://github.com/lhndo/LH-Stinger/blob/main/STL/Printer/Aux%20Fan/Flap%20UHF%20SUP%20x2.stl)  

* **Ebox:** [**FYSETC Spider Mount**](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Ebox/FYSETC%20Spider%20V3%20Mount%20-%20%40MakerMylo)  


* **ADXL:**  [**FYSETC Nozzle ADXL Bed Mount**](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Other/Fysetc%20Nozzle%20ADXL%20Bed%20Mount%20-%20%40LH)  



<br>



# Configuration

<br>

:arrow_forward: For a complete set-up please follow the [**LH Stinger - Software Installation Guide**](https://github.com/lhndo/LH-Stinger/tree/main/Config/Klipper_Config)


<br>

### Firmware

#### Fysetc Spider 3.0 H723 - STM32H723VGT6

Firmware flashing instructions:  **[[FYSETC S3 H7 Firmware Guide]]**

<br>

**Reference Firmware Settings:**

```
[*] Enable extra low-level configuration options
   Micro-controller Architecture (STMicroelectronics STM32)
   Processor model (STM32H723)
   Bootloader offset (No bootloader)
   Clock Reference (25 Mhz crystal)
   Communication interface (USB (on PA11/PA12)) *
   USB ids (leave default)
() GPIO pins to set at micro-controller startup
```

*\* or Serial Communication interface (USART1 PA10/PA9) for direct UART to Pi connection (USB recommended)*



<br>

#### Nozzle ADXL Probe
For flashing the ADXL probe please follow these instructions: https://github.com/FYSETC/Nozzle-Input-Shaper/issues/9

<br>

### Klipper


 :children_crossing: It is recommended to use the **FYSETC Kit** configuration files from the LH Stinger Repository linked below.  
 These are up to date and compatible with the latest LH Stinger changes.

 :blue_book: This configuration is set up to include all the changes mentioned in the [Issues](#issues) section below

https://github.com/lhndo/LH-Stinger/tree/main/KITS/FYSETC/Klipper_Config_FYSETC

<br>

# Wiring

>[!IMPORTANT]  
> Please ensure you read the [**Safety**](Safety) section of this guide. 

<br>

**Disclaimer**

>*This is a DIY (Do-It-Yourself) experimental project. This information is provided "as is" without any guarantees or warranty, and is not certified for any commercial or critical applications. Use it at your own risk. 
The creator assumes no liability for damages or injuries resulting from its use, including but not limited to fire, electric shock, personal injury or property damage.*
>*By using this you agree to the terms of this disclaimer.*

<br>


**Stepper Mapping**:

| Driver | Motor            |
| ------ | ---------------- |
| **X**  | *X Motor*        |
| **Y**  | *Y Rear Motor*   |
| **Y1** | *Y Front Motor*  |
| **Z**  | *Z Left Motor*   |
| **Z1** | *Z Right motor*  |
| **E**  | *Extruder Motor* |

<br>

_Wiring Diagram:_

:children_crossing: The following diagrams include the fixes noted in the [Issues](#issues) section below, and are compatible with the configuration found on this repository.

[Diagram](Images/LH_Stinger_WIRING%20FYSETC.jpg)


![](Images/LH_Stinger_WIRING%20FYSETC.jpg)

<br>

**LH Stinger - FYSETC Spider 3.0 H7 HV**

https://github.com/FYSETC/FYSETC-SPIDER-H7

<br>

![](Images/Guide/spider.png)

<br>

![](Images/h7_pinout.png)

<br>

**LHS Breakbeat**

![](Images/Guide/breakbeat_ref.png)

<br>

![](Images/Guide/bbpcb.png)

<br>

**FYSETC Breakout Wiring Harness**

![](Images/LHS%20Breakbeat%20-%20Wiring%20Harness%20-%20FYSETC.png)

<br>

# Kit Notes

### PEI Sheet


* :warning: It is advised to not install the supplied PEI sheet **due to the difficulty of removing the adhesive**! 
  This will most probably lead to a few hours of scraping the adhesive off, including a high chance of damaging the CF surface.    

* Printing on the bare CF plate works well with or without a bit of glue. It is recommended to try this method, at least in the beginning.  

* Do not attach any bed surface sheet until you are absolutely sure you don't have to disassemble the bed soon enough, otherwise you will have to cut access holes for the screws. 

<br>

### Sherpa Mini

* Reverse the motor orientation so that the cables point downwards.

![](Images/Guide/s1.png)

* Check if the mating of the bottom surface is flush. Loosen the motor mount screws, set the extruder on a flat surface and tighten everything back up.

![](Images/Guide/s2.png)

* Adjust the gearing backlash by unscrewing the left side of the motor and gently set the 8T gear against the POM gear.

![](Images/Guide/s3.png)

<br>

### E Driver Wiring - Optional

* For ease of cable routing, on the EBox side, instead of using the E plug from the sensor harness you can use the X1 plug from the motor harness to connect the E motor driver.  
Then on the breakout board side you connect the E motor cable from the toolhead to the X1 port.

<br>

### Phaetus Dragon UHF

* Due to the thickness of the heater wire sleeves it is recommended to mount the Dragon UHF hotend at 90 degrees for easier cable routing

![](Images/Guide/uhf.png)
_Image by Aavikkokettu_


<br>


### UHF Aux Fan Aero Diverter

* For UHF hotend variants it is recommended to use the Aux Aero diverter from User Mods
This will provide better hotend shielding and part cooling 
https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Toolhead/UHF_AUX_Aero_Diverter

![](https://raw.githubusercontent.com/lhndo/LH-Stinger/refs/heads/main/User_Mods/Toolhead/UHF_AUX_Aero_Diverter/1.png)

<br>


### ADXL

The Fysetc Nozzle ADXL is meant to be temporarily mounted when testing for input shaping resonances.  

During the X axis testing procedure, it is mounted on the nozzle.   

When testing the Y axis, it is mounted on the bed using the following mount: [**FYSETC Nozzle ADXL Bed Mount**](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Other/Fysetc%20Nozzle%20ADXL%20Bed%20Mount%20-%20%40LH), which is also included in the **Other Parts.3mf** plate.   
The bed mount is then secured with a thin double sided mounting tape thinner than 0.1mm and the adxl PCB is secured with a spare V6 nozzle screwed into the mount.  

More details can be found here: https://github.com/lhndo/LH-Stinger/wiki/Tuning#resonance-testing

#### Software setup:

* The ADXL probe firmware needs to be updated by follow these instructions: https://github.com/FYSETC/Nozzle-Input-Shaper/issues/9

* The **adxl.cfg** include needs to be un-commented from the printer.cfg configuration.

* The serial address from **adxl.cfg** needs to be updated to match your device

<br>
<br>
<br>

<br>
<br>
<br>


# Errata
<br>

# Rev 2 Kit

<hr>


## Issues 

**Possible issues:**
- On the Ebox side, Fan A (Aux) pin polarity needs to be reversed (Fan H and P are correct)

![](Images/Guide/rev2fana.png)

- Z motor cable might need to be re-terminated with a JST XH 4P connector on one side

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


# Rev 1 Kit
<hr>


## BOM Changes 

The following list keeps track of BOM changes or differences from the main project since the FYSETC Rev1 Kit release. These differences are being communicated back to FYSETC.  
The Kit includes extra fasteners but you might need to supplement with a few of your own.


<br>


**Corrections:**
* Corrected 6x3m Magnets amount from 12 to 16pcs
* M3 4.6x7 Heat Inserts are provided instead of M3 4.6x5.7 (Heat Insert M3 Long) (39 pcs total)
  * Bag is also mislabeled as Threaded Insert Short instead of Threaded Insert Long


**Additions :**
* +30pcs M3 4x5 Heat Insert Short (100 pcs total)
* +12pcs M3 10mm FHCS (35 pcs total)

 

<br>




## Issues 
<br>

:large_orange_diamond: Please go though your FYSETC Rev1 KIT content and verify the state of the reported issues below:

<br>



### Issue 1001:

<hr>

**An error was found in the **Breakbeat Wiring Harness specifications V1.0**, which had the 2 Pin JST HX Fan connectors polarity flipped.**  

*This was due to the fact that Fysetc boards use reversed fan polarity and the harness ended up in a "double flip" situation when it's only meant as a passive passthrough*  

**Fix:**

**"Sensor" Wiring Harness (EBox side):**  
* De-pin the 2 Pin JST XH connectors with the following labels and flip the wires to match the orientation in the image below:  
 **Fan H**  ,  **Fan P**  (Not Aux)

![image](https://github.com/lhndo/LH-Stinger/assets/42773937/b4f359d0-967a-408b-a955-0721f141788a)


How to Remove and swap leads for JST XH 2.54 Terminal:   
https://www.youtube.com/watch?v=q8tU_NEZK9g

<br>
<br>

## Issue 1002:

<hr>

**Endstop microswitches**

_The endstop wires have to be routed first though the endstop case._  

![](Images/Guide/microwire.png)


**Fix:**

* Remove the crimps and thread the cable though the endstop mounts. Re-crimp after mounting the microswitch to the mount and measuring the required cable length. 


<br>

<br>

## Issue 1003:

<hr>

**AGND jumper not set on the LHS Breakbeat board**

:children_crossing: Please read [Issue 1008](https://github.com/lhndo/LH-Stinger/wiki/FYSETC-Kit#issue-1008) as a follow-up.

_The AGDN pins provide ground to the thermistors. It is an optional input that allows bringing a filtered analog ground to the sensors. If that is not provided, then the pins should be bridged._  

![](Images/Guide/agnd.png)


**Fix:**
* Install a jumper to bridge the two AGND pins

<br>
<br>

## Issue 1004:

<hr>

**Z Feet Pads**

_The choice of a hard rubber material for the Z Feet Pads is not ideal for the intended weight distribution and dampening. This will most likely affect the resonance test results and input shaping performance by minimizing the decoupling of the axis._  

![](Images/Guide/feet.png)


**Fix:**
* Replace the feet with a hard foam material which allows for some compression

<br>
<br>

## Issue 1005:

<hr>

**Z Motor Cables**

_The Z motors have a different pinout for the coils than the X and Y motors, and require a different wiring order_   

![](Images/Guide/fzcable.png)


**Fix:**

Flip the middle two wires to match the orientation in the picture above.
Perform this procedure on both Z and Z1 cables

1. Pull the cable tag down
2. Lift the plastic tabs on the middle two pins with some tweezers (one at a time)
3. Pull the middle two wires
4. Push down on the plastic tabs to revert to their position and retain the wires better
5. Reinsert the wires in the orientation matching the picture above

<br>
<br>

## Issue 1007:

<hr>

**Y Stop Cable 5V Source**

_The Y Stop cable also functions as a 5V power supply to the breakout board. On the Spider, this is found on the Y_MAX port, Y_MIN supplying only 3.3V_  

![](Images/Guide/fystop.png)


**Fix:**
* Swap the Y connector with the F Sens connector, such as the Y Stop cable is connected to Y_MAX. 
* Make sure the pins match in the configuration (default configuration will be provided for this wiring setup)

<br>
<br>

## Issue 1008:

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

![](Images/Guide/bbfix1b.png)

3. Plug the JST connector as shown

![](Images/Guide/bbfix3.png)

<br>

Note: if you experience other issues in regards to maintaining the hotend heating power at very high fan values, then it's recommended to install the [AUX Fan Aero Diverter](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Toolhead/UHF_AUX_Aero_Diverter). This is required due to the large footprint of the heater block exposed to cooling.  



<br>
<br>


## Issue 1009:

<hr>

**Printer Cable Lengths**

_The cables between the printer and the breakout board are not pre-cut to optimal lengths_  




**Fix:**
* Please consult the [Breakout Box - Printer Cable Lengths](https://github.com/lhndo/LH-Stinger/wiki/Breakout-Box#printer-cable-lengths) section for the optimal cable lengths. 
* It is advised to leave anything related to the toolhead and bed in its existing form for now, and only shorten the Motor, Endstops and Aux Fan cables. 

<br>
<br>

## Issue 1010:

<hr>

**PWM/RGB Connector**

_The PWM wire is not set into the appropriate place_  

![](Images/Guide/fpwm.png)



**Fix:**
* De-pin the PWM wire (**A**) and connect it into the middle slot next to the RGB one (**B**).

![](Images/Guide/fpwm2.png)

<br>
<br>
