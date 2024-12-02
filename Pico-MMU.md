## Contents:
- [LH Stinger - Pico MMU](#lh-stinger---pico-mmu)
  - [BOM](#bom)
  - [Print](#print)
  - [Assembly](#assembly)
- [Software](#software)
  - [Klipper](#klipper)
  - [Macros](#macros)
  - [Slicer](#slicer)
    - [Orca Slicer](#orca-slicer)
- [Setup and Calibration](#setup-and-calibration)
- [Tips](#tips)
- [Troubleshoot](#troubleshoot)

<br>

# LH Stinger - Pico MMU

GitHub: https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/MMU

**CAD:** [**Online CAD Viewer**](http://tiny.cc/lhs-pico-mu)

![alt text](https://github.com/lhndo/LH-Stinger/blob/main/User_Mods/MMU/Stinger%20Pico%20MMU%20-%20@LH/Assets/1.png?raw=true)




<br>


## BOM

Item | Quantity
-|- 
[EMAX ES3004 Servo](https://emaxmodel.com/products/emax-es3004-17g-3-5kg-0-13sec-23t-metal-gear-analog-servo-for-rc-airplane-es3104-upgrade)  | 1
Nema 17 (max 40mm length) | 1
Steel D-Shaft 5mm x 72mm  | 2
Bearing MR115  | 4
Bearing MR83  | 3
BMG Drive Gear  | 3
PTFE Tube 4mm OD, 3mm ID  | 1
ECAS 4 Collet  | 6
Kevlar or Low Stretch Braided Fishing Line ~0.3mm | 1
Heat Insert M3 4x5mm  | 17
Screw Cap Head M3 10mm  | 2
Screw Cap Head M3 22mm  | 2
Screw Cap Head M3 30mm  | 2
Screw Cap Head M3 8mm  | 2
Screw Countersunk M3 10mm  | 9
Screw Countersunk M3 16mm  | 2
Screw Countersunk M3 8mm  | 1


**Notes:**
*You will also need a free stepper driver on your mainboard, or an ERCF EASY BRD or EBB42 board*  
*A filament hub and a toolhead filament sensor is also required* 

<br>

## Print

![](https://github.com/lhndo/LH-Stinger/raw/main/User_Mods/MMU/Stinger%20Pico%20MMU%20-%20%40LH/Assets/2.png)

* 3 perimeters, 95% infill - It is highly recommended to use the print settings included in the Orca files 
* Make sure your extrusion multiplier is spot on. The tolerances are very small so print some parts and check for fitting. 
* Some slight post processing might be needed.
* :exclamation: The Idler arms have to be printed top face down on a smooth sheet (not textured PEI) 

The assembly uses two small **TPU** 2mm tabs for pushing force.   
Rubber or silicone patches cut from random household items might also work.  


<br>

## Assembly


**CAD:** [**Online CAD Viewer**](http://tiny.cc/lhs-pico-mu)

<br>

**Notes**   

* The entire assembly can be done off the stepper motor, and mounting that in the end.
* Lube the printed herringbone gears and the tip of the cams with Super Lube

<br>

**Winch Assembly**

*The pulley stack is more tricky to set up. Look at the CAD and try to understand its functioning mechanism.*

1. Tie two threads of wire to the CAM pulley 
2. Tie the other ends to the two smaller stepper pulleys
3. Loop the wires over the CAM pulley as shown in the CAD assembly
4. Close both sides of the assembly which holds the bearings in place
5. Install the printed CAM alignment guide that sets the 0 position
6. Power on the stepper and set the angle to 0 (it is usually 0 when it receives power)
7. Roll the first pulley while bringing it closer to the servo shaft.
8. With the string tensioned, insert the pulley into the geared shaft
9. Repeat the procedure with the second pulley
10. Finish by tightening the screw that holds the pulley stack onto the servo shaft  


Video:


https://github.com/user-attachments/assets/9c9595f5-44c6-4c4d-97ec-6a70c5e83886




For support please join the [LH Stinger Discord](https://discord.gg/EzssCfnEDS)

<br>


# Software

## Klipper

**Download:**
 https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/MMU/Stinger%20Pico%20MMU%20-%20%40LH/Klipper

1. Place the files above in your config directory and add `[include sp_mmu.cfg]` to your **printer.cfg** below any other macro includes  
(This renames the base RESUME macro)

2. Edit **sp_mmu.cfg** and configure your hardware settings and user variables

<br>

## Macros


![](Images/MMU/macros.png)

**Remember to use the dropdown arrow on the macro buttons for parameters** :arrow_down:

<br>

>[!IMPORTANT] 
> - The following macros are meant to be used for testing, setting and error recovery in case of issues during print time.
> - They are listed in order of complexity and operation and I recommend starting testing them from the top and progressing towards the bottom
> - All the printing operations should be automatically handled by the slicer **T** commands and automatically pause when an error is encountered. 
> - The MMU system cannot detect an error past the extruder gears so I recommend monitoring the print and hitting PAUSE to fix the issue if something happens 


<br>
 
### TESTS 

`SP_TEST_SERVO`
Allows you to manually move the angle of the cam shaft to find the point where it engages with maximum force for each lane. Keep an eye it transitions smoothly between lanes and doesn't get stuck.  

`SP_TEST_MMU`
Tests each lane is succession by moving the filament in an out for a tiny bit. Good for testing the mechanical operation of the unit stand alone

`SP_TEST_LOAD_UNLOAD_EXTRUDER`
Tests both operations in sequence between the HUB and the extruder

<br>

### OPERATIONS



`SP_HOME`

Homes the unit, frees the filament and turns the servo and the motor off

<br>

`SP_FORCE_MOVE_LANE`

Lets you manually move the filament inside a lane. It is handy for calibrating distances, or for manually doing move commands

<br>

`SP_LOAD_HUB` and `SP_UNLOAD_HUB`  
- Load or unloads a lane to and from the HUB
  - If no filament is in the hub triggering the sensor when running SP_LOAD_HUB, then the macro can park the filament precisely inside the hub.
  - If you want to unload a lane and a filament is present in the hub, then use SP_UNLOAD_HUB FORCE=1 

<br>
  
`SP_LOAD_EXTRUDER` and `SP_UNLOAD_EXTRUDER`

Lets you load or test the filament operations between the HUB and the extruder

<br>

`SP_LOAD_HOTEND and SP_UNLOAD_HOTEND`

Loads and unloads the filament previously parked in the coldzone. It automatically heats the hotend if needed

<br>

`SP_LOAD_LANE` and `SP_UNLOAD_LANE`

Loads the filament from the HUB to the nozzle, chaining LOAD EXTRUDER and LOAD HOTEND and doing some error checks in between

<br>

`SP_FILAMENT_CHANGE` 

Replicates the entire unloading and loading procedure that is usually encountered during print time
 
<br>

### SET 

`SP_FORCE_SET_LOADED_LANE` and `SP_FORCE_SET_HOTEND_LOADED`

The loaded lane and state of the hotend are always tracked and saved on the SD to be recalled between host resets

You can use these to manually set the current physical state of the machine for the code to recall in case you loaded the filament manually into the extruder or into the hotend

<br>

`SP_CLEAR_ERROR_CODES`

Clear the internal error variable used by the chained commands to track the success of the previous execution

<br>

`SP_SET_ANGLE_OFFSET`

Temporary solution to set an angle offset to the cam selector in case things go wrong or drift during a print  

<br>

`SP_INIT`

Initializes the MMU, clears the variables, homes and turns off the unit


<br>
<br>

## Slicer

<br>

### Orca Slicer

The **LH Stinger** profiles have the following settings built-in and a "**LH Stinger- Pico MMU**" printer profile is available for selection in the drop-down.  
You can find the latest profiles here: https://github.com/lhndo/LH-Stinger/tree/main/Config/Orca_Slicer

<br>

#### Printer

 1. Slicer: Add: `_SP_PRINT_START LANE=[initial_tool] TEMP=[nozzle_temperature_initial_layer]` to your slicer's start G-code before the PRINT_START macro 

2. Macros: Add: `_SP_PRINT_END` to your slicer's start G-code after the PRINT_END macro.

![](Images/MMU/orca_gcode.png)

3. Set most fields of the `Multimaterial` tab to 0, and set the changing time to 20, or to your measured time later on.
 
![](Images/MMU/orca_printer.png)

<br>

#### Filament

In the Filament **Multimaterial** tab set all fields to 0

![](Images/MMU/orca_filament.png)


- If using MPC feed forward, or any particular filament g-code, make sure to set it in the filament Advanced tab. These are applied after filament change.

<br>

The Flushing Volumes for filament transitions can be adjusted here:

![](Images/MMU/orca_purge.png)

<br>

#### Process

Adjust your **Multimaterial** settings in the Process / Print Profile tab 

![](Images/MMU/orca_print.png)



<br>


# Setup and Calibration

<br>

....

*The filament tips breaks off at the transition point between the coldzone and the hotzone*

![](Images/MMU/toolhead.png)


<br>

# Tips

<br>

* You can also use the unit as a filament selector for single color prints. Make sure you assign the right filament/lane to the objects in the slicer (Select Object > Right Click > Change Filament) and the _SP_PRINT_START macro will automatically unload and load the right filament before starting the print.

* The operational success of the MMU highly dependent on the tip forming procedure. Make sure you experiment and adjust this to get consistent results, and that your tips are sharp when parked inside the hub and don't leave any filament blobs blocking the extruder tube past the gears. The user **_SP_TIP_FORM** macro can be found in the **sp_mmu.cfg** 
  * Verify your klipper [extruder] limits for extrude only moves and make sure they are set high enough to be able to perform fast moves
  * Use dry filament
  * Make sure your hotend is cooled properly and doesn't suffer from heat creep or clogs when moving hot filament inside the coldzone

* Be smart when slicing or picking up the models to print. Try to minimize the color changes as much as possible to reduce filament waste, time, or chances of failure due to heat creep and other issues. It is usually best to print multiple objects and the same time and trying to have enough volume of filament moving though the hotend between changes.  
* If printing the same material type then equalize your material temperature presets between filaments. Otherwise the hotend will have to heat up and cool down between changes. 


# Troubleshoot

<br>

* Timer too close error
  *  :exclamation:  Make sure to have your sensor wired to a pin that has a hardware pullup. On a Fysetc Spider these can be found on the Z Max, Z Min ports. The BTT Octopus Pro all of the endstops are pulled up.  