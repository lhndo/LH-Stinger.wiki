- [General Notes](#general-notes)
    - [Printed Guide Parts](#printed-guide-parts)
- [Frame](#frame)
    - [Assembly Order](#assembly-order)
    - [Drill and Tap Guide](#drill-and-tap-guide)
    - [Main Frame](#main-frame)
    - [Frame Assembly Steps](#frame-assembly-steps)
    - [Preloading Square T-Nuts](#preloading-square-t-nuts)
    - [Linear Rail insertion](#linear-rail-insertion)
- [Z](#z)
    - [Z Mount Assembly](#z-mount-assembly)
    - [Z Tensioners](#z-tensioners)
- [Y](#y)
    - [Feet Assembly](#feet-assembly)
    - [Motor Mount Assembly](#motor-mount-assembly)
    - [Carriage](#carriage)
    - [Y Belt Installation](#y-belt-installation)
    - [Bed](#bed)
- [X](#x)
    - [X Belt Installation](#x-belt-installation)
    - [X Mounts](#x-mounts)
    - [X Gantry](#x-gantry)
- [Belt Tension](#belt-tension)
- [Endstops](#endstops)
- [Probe Dock](#probe-dock)
- [Cable Routing](#cable-routing)


<br>

# General Notes

<br>

>[!IMPORTANT]  
> Please ensure you read the [**Safety**](Safety) section of this guide. 
<br>


***It is recommended to consult the **CAD Assemblies** before and during the build process.  
The models have been designed to reflect a real build as close as possible and will serve as your main reference guide.***

>[!TIP]  
> The **[[CAD Viewer Primer]]** contains a series of videos on how to use the **Online CAD Viewer** for this purpose.  
<br>


You can explore the **CAD Assemblies** by following the links below:

[**Printer** - Online CAD Viewer  ](https://undoz.autodesk360.com/shares/public/SH30dd5QT870c25f12fcc0718a84b1b91756?mode=embed)  
[**Toolhead** - Online CAD Viewer  ](https://undoz.autodesk360.com/shares/public/SHd38bfQT1fb47330c997cd77d01dc404337?mode=embed)  
[**Ebox** - Online CAD Viewer  ](https://undoz.autodesk360.com/g/shares/SH30dd5QT870c25f12fc500a6012c8f2692a?mode=embed)   
[**Aux Fan** - Online CAD Viewer  ](https://undoz.autodesk360.com/shares/public/SHd38bfQT1fb47330c99f176b1a153fa11a9?mode=embed)      
[**Breakout Box** - Online CAD Viewer  ](https://undoz.autodesk360.com/shares/public/SH30dd5QT870c25f12fc93f745886324b82e?mode=embed)      

<br>

Additional images from the **LH Stinger** prototype build are available in the **[[Build Log]]** section.

*Please feel free to join the [**LH Stinger Discord**](https://discord.gg/EzssCfnEDS) server to ask for advice, or to study other **LH Stinger** builds.*  

<br>


### Printed Guide Parts

The [**STL**](https://github.com/lhndo/LH-Stinger/tree/main/STL) folder (and **Other Parts.3mf**) contains an additional set of parts designed to aid you during the assembly process. 
It is recommended to print these parts and refer to the CAD Printer assembly for instructions on their usage.

<br>

![frame drill guide](Images/Guide/extras.png)

<br>



# Frame

<br>


### Assembly Order

<br>

* Due to the modular nature of the design, you are free to build the main assemblies in any order you like.
* My personal preference was the build them in the following sequence: **EBox**, **Toolhead**, **Main Frame**, **X Axis**, **Y Axis**.

<br>

![assemblies](Images/Guide/assemblies.png)

<br>


### Drill and Tap Guide

* If your extrusions did not come pre-tapped, then the following areas will have to be tapped to accommodate M8 screws.
* The highlighted brackets are not made for M8 screws, so the holes marked in blue will have to be enlarged with a drill.    

<br>

![frame drill guide](Images/frame_drill_guide.png)

<br>

### Main Frame

It is recommended to use **Threadlocker** for the screws part of the **Frame** assembly. 
Note that **Loctite** cannot touch printed parts, or they will degrade. Use it only  for the large metal to metal assemblies.

#### Frame Squareness

*The printer was design to be assembled using Die-Cast metal brackets. This will add extra rigidity to the assembly, and ensure that you don't have to rely on the precision of  extrusion cuts. 
Even so, the quality of the brackets is important, and  checking for their squareness before assembly is recommended. Don't be afraid to shim parts where needed to achieve a square fit!*   

* Since the main frame is composed by only four extrusions, it is worth spending some extra time during assembly to ensure it is as square as possible.
* The nature of the high preload rails require precise alignment and care. You will be able to notice small deviations during the carriage movements, and provide feedback if something is not right, or if it binds.
* This is a by-product of the design decisions, and will ensure the printer is assembled as well as possible.

*My most valuable tool during this process this has been an **Engineering Square**.*

![assemblies](Images/Guide/esquare.png)

You can find a link to the one I use in the bottom **Tools** section of the [**BOM**](https://docs.google.com/spreadsheets/d/1s8ulLfThmbuy1G_40MvkXXL2oVx9PZhvpAY9hMxqYbg/edit#gid=820214732)

<br>

### Frame Assembly Steps

* Start with the main bottom **3090 400mm** extrusion and attach the left  **3060 400mm** Z extrusion.
* After these are square and fully tightened, preload the [required Square T-Nuts](#preloading-square-t-nuts) and attach the second Z extrusion.
* Proceed with the rest of the preloaded Square T-Nuts and [insert the **MGN 12H 250mm** Z linear rails](#linear-rail-insertion).
* Insert the top **3030 400mm** extrusion with its set of preloaded Square T-Nuts
  * :exclamation: **The top needs to be tightened in such a way that it keeps the previous squareness in place, and doesn't add any forces that would shift things out of alignment. Don't use the top extrusion to bring things into alignment.**
* Triple check the squareness between each member in the end.

<br>

### Preloading Square T-Nuts 

<br>

* Preload the following Square T-Nuts before closing the extrusion members.  

![Nut Preloading](Images/Guide/nut_preload.jpg)


> [!TIP]
> If the frame members are not closed on both sides, it is then easier to pre-load the sub-assemblies that use T-nuts by loosely attaching the screws and sliding them in.

![Nut Preloading](Images/Guide/preload.png)

<br>

- Use the printed inserts to hold the square T-nuts into position. You can move the inserts using a hex key inserted into the circular hole.  

![nut clamp](Images/Guide/nut_clamp.jpg)
![nut clamp](Images/Guide/nut_clamp2.jpg)

<br>

:warning: _**The Linear Rails have to be inserted prior to closing access to the extrusion t-slot.**_

### Linear Rail insertion  

* Attach the square t-nuts loosely to the rail, then slide the rail into the extrusion t-slot.   
* **Z Axis** - Insert the rails before enclosing the frame with the top extrusion.
* **Y Axis** - Insert the rails before adding the motor mounts at the end of the extrusion. 
* Use the printed guides to help with the alignment of the rails. 
  * :exclamation: Try mirroring the exact steps, movements, and guide placement on both sides to ensure a precise alignment between the matching rails.  

<br>

# Z

### Z Mount Assembly

<br>

:exclamation: **The printed parts have markings on them to help with alignment and installation.**

<br>

Left Mount:
![](Images/Guide/z_mount_mark.png)

Right Mount:
![](Images/Guide/z_mount_mark_R.png)

<br>

* Please consult the diagram below for the Z Bearing Stack Assembly 

![](Images/Guide/z_bearing_stack.png)

<br>

### Z Tensioners

<br>

:exclamation: **The printed parts have markings on them to help with alignment and installation.**

![](Images/Guide/z_tension_mark.png)

<br>

Assembly Cross Section and Hardware:

![](Images/Guide/z_tensioner_cross.jpg)
![](Images/Guide/z_cross.png)

> [!TIP]
>  Add touch of glue to permanently lock the tensioning screw to the retaining hex nut.
  

<br>

# Y

<br>

### Feet Assembly
<br>

*Note: The Square nuts in the assembly below have to be pre-inserted into the extrusion prior to the Y stepper mounts.*  
*It is recommended to use larger washers than the image below.*  

![](Images/Guide/feet.JPEG)  

<br>

### Motor Mount Assembly

<br>


![](Images/Guide/y_mount_screw.png)

<br>

> [!TIP] 
> For ease of installation, you can pre-insert the small screw that attaches the stepper and secure it temporarily with a hex nut. This is later tightened into the stepper motor though the side access hole.  

![](Images/Guide/y_screw.png)

<br>

**Motor Pulley Setup**  

- Insert the bearing into the mount.  
- Attach the pulley to the shaft and _**leave a very small gap not to rub with the stepper motor's face**_.  
- Insert the stepper with the pulley attached into the mount and bearing.  
 
 <br>

> [!NOTE]
> The Y front pulley has the grub screws secured on the round/smooth side of the shaft. This will be help syncing the AWD Y steppers.  

<br>

❗ Make sure to leave gaps so that the pulley won't rub against the outer surfaces.  

> [!TIP]   
> You can print (or make) a 0.2mm thin washer that mates with the inner ring of the outer bearing to help with this.  
> Another way is to de-flange the pulleys (if possible) as described in the [**Y Pulley Mod**](Y-Pulley-Mod). In that case the pulley can touch the bearing.


![](Images/Guide/y_shaft.png)


<br>

> [!TIP]  
>  If the bearing is too loose into the mount, you can attach a piece of tape to decrease the tolerance.  
> The same can be done on the stepper motor inner face plate to change the alignment if necessary. 

<br>

![](Images/Log/yc_e.jpg)

<br>

An optional pulley mod is available here: **[[Y-Pulley-Mod]]**

<br>


### Carriage

<br>

:arrow_right: **For the Carbon Fiber Bed Carriage assembly instructions please check out the [[CF-Carriage-Assembly]] guide.**

![](Images/Log/c_c.jpg) 

<br>

#### Cart Mounts

<br>

- Sand flat the mating side the Y cart mounts. Be careful to keep things flat and not change the 90 degree angle between the cart and the bed carriage planes
  
![](Images/Guide/sady.png)

<br>

#### Carriage Mounting

<br>

Below are a couple of tips if you encounter any binding or misalignments during the Y carriage and cart mount installation:

* On each side, tighten the carriage to the mount by tensioning the screws progressively, while tightening the middle screw a bit more each time so that the carriage won't bow.
* After fully tightening, loosen the right side screws of the carriage to the cart mount just enough so things can self adjust (not totally loose or free). Move the carriage back and forth gently a few times.
* Tighten the right side again, as recommended in the first step.  
* Loosen the right side screws between the cart mount and the cart (linear bearing) just enough to self adjust. Move the carriage back and forth.  
* Tighten the mount back to the cart.  

<br>

Try the following steps if the movement still binds:

* With the carriage and cart mounts tightened, loosen up all the right rail screws just enough so it can self adjust. Move the carriage front and back to align the rail to the opposite one. Tighten it back using the same amount of torque/turns for every screw and do not over tighten it.
Move the cart and notice if there are individual binding spots. Adjust the torque of the screw in that location and see if the binding improves.

<br>

### Y Belt Installation

<br>

:arrow_right: **For the belt installation instructions please check out the [[Belt Installation Y Axis]] guide.**


<br>
  

*Note: In the images below, the Y axis has a printed test carriage installed.*  

![](Images/Log/y_a.jpg)  
![](Images/Log/y_b.jpg)  



  
![](Images/Log/c_l.jpg)

<br>


### Bed 

:arrow_right: **For the bed heater installation instructions please check the [[Bed Heater]] guide.**

<br>

>[!CAUTION]
> :exclamation: **Double check if there is enough clearance between the bed and the heater. Insert spacers or washers to increase the distance to a safe margin where there is no change of the heater rubbing with the screws.  
>If the screws come into contact with the bed heater, they will rub the polyimide layer, cause a short and start a fire!**  

![](Images/Guide/heatershort.png)  

<br>

* At minimum use one 3mm CF spacer + 1mm washer and check for clearance. Best to use 2x 3mm CF spacers.

![](Images/Guide/bedclearance.png)  

<br>




<br>

# X

### X Belt Installation

<br>

❗ Do not attach the belt module to the toolhead until finishing assembling the X gantry. 

The following steps are done off the printer:

* Fold the belt and roughly measure/mark the length of the loop that would go inside the tensioner. This will let you know when it's inserted all the way though.
* Coat the belt loop with water (and soap) to make the insertion easier
* Push it in using pliers if it doesn't go in easily
* When you think you are done, you can insert a hex key into the hole and pull the belt to check if it's looped all the way into the cavity.
* Insert the belt loop retaining screw that threads directly into the plastic 
* Leave the other side of the belt free until instructed to do otherwise

![](Images/Guide/x_belt.png)

> [!NOTE]
>  To make threading and setup process easier, it is recommended to carefully follow the mounting process described in the **X Gantry** section below. 

<br>

### X Mounts

<br>

**Right Mount**

* Insert the the idler shaft, two precision shims/washers, and the toothed idler
* Thread the X belt in behind the idler
* Screw the mount to the cart

> [!TIP]
>  If the belt insertion is difficult, you can insert a hex key though the front small hole to push out the idler shaft. This will give you more space to do this operation.
>  Keep the hex inserted and thread in the belt.
>  Insert the idler shaft back in while pushing out the hex key.


![](Images/Guide/x3.png)

**Left Mount**

  * Preload the four cart screws thought the round opening.
  * Screw the mount to the cart by using the hex key access holes from the right side.
  * Insert the hex nut in the side opening for the Z belt clamp
  * Attach the Z belt and tighten the securing screw that goes into the hex nut. 
     * ❗ This screw is only intended for some extra safety. Too much torque on it can crack the part.
     * At this step of the process you might need to trim the Z belt precisely
  * Insert the X belt loop into the mount
  * Insert the stepper motor with the pulley while keeping the belt in the right place 
  * Secure the screws of the stepper motor
  * Attach the Double Shear insert while making sure it clears all the inner components, and tighten it
 
  
  <br>

***Note: The Square nuts in the assembly below have to be pre-inserted into the extrusion prior to attaching it to the mounts.***  


![](Images/Guide/x1.png)
![](Images/Guide/x2.png)

<br>

### X Gantry


<br> 
  
- Make sure to leave a gap in the following places. This is so it permits movement during the Z tilt procedure.  

![](Images/Guide/xgap.png)  

<br>

**The X Gantry requires a series of special steps to ensure a proper installation.**  
**Please read them carefully.**  

* Preload the extrusion with two 2020 M5 square nuts on each side.
* Slide in the toolhead cart onto the rail, but do not attach it to the belt module 
* Insert the X extrusion into the mounts
* Push the X belt into the bottom extrusion groove
* Check the left and right spacings to make sure they are even
* Press down the extrusion to ensure that it sits flat, then pull it towards the front so it's aligned against with mount's front wall
* Loosely attach the screws. We want the extrusion to be able to tilt freely
* Attach the endstop mount. Leave a small gap on the left side to account for the extrusion tilt motion 
* Ensure that the screws sit on washers, and then tighten them in the following order: 1,4,2,3
* ❗ The front 1,2 screws require a **medium-low torque**, while the rear ones, 3, 4, require a **low torque**. This is to ensure that the gantry can tilt freely without putting a lot of stress on the mounts
* Insert the loose side of the belt into the tensioner module and make sure the [recommended tension](Tuning#Belt-Tension) can be achieved using the tensioning screw
* Now you can attach the toolhead to the belt module

<br>

![](Images/Guide/x_gantry.png)

<br>

When you have the printer setup and running, please repeat the following procedure:

* Run a Home and Z tilt procedure in Klipper (**QD HOME TILT** macro)
* After the Z tilt has been set and the gantry is aligned to the bed, keep the steppers engaged.
* Loosen the screws securing the X gantry and redo the extrusion setting by following the installation and tightening steps described above.

<br>

❗ Please check the torque of the screws from time to time. It is possible that they will tighten themselves due to the gantry tilt motion.   

:arrow_right: **For more information please consult the [[Toolhead]] guide.**

<br>

# Belt Tension

<br>

:arrow_right: **Pease refer to the following guide for setting up the belt tension: **[Belt Tension](Tuning#Belt-Tension)****  

<br>

# Endstops

**Microswitch installation:** 

- First test if the microswitch fits into the mount. There are backside holes built into the mounts to push the microswitch back out.
- Insert two cables though the mount channels (I did it though the cable exit towards the microswitch socket)
- Solder the outside pins of the microswitch to the cable
- Insert the microswitch into the mount and attach the M2 screws (if the mount has holes and your microswitch holes are 2mm diameter)
- Zip tie the cable to the mount
- Leave 10cm of cable in the back and crimp a two pin female Molex micro-fit  

<br>

![](Images/Log/w_a.jpg)

<br>

# Probe Dock

The following steps will ensure that the probe dock is properly set to work with the default parameters set in the configuration (**quickdrawprobe.cfg**)

1. Install the probe dock 97mm from the Z pillar (1)
2. Move the toolhead over the probe location, and lower the X gantry until the point where it touches the Z endswitch (3)
3. Adjust the dock height (2) so that the probe magnets engage with the Toolhead dock (4)

<br>

![](Images/Guide/probe.png)

<br>

- Please see the following guide for the Probe installation on the Toolhead side:  **[[Toolhead#probe]]**

<br>

# Cable Routing

➡️  Please check the [Printer CAD](https://undoz.autodesk360.com/g/shares/SHd38bfQT1fb47330c995e544902a3da36e0?mode=embed) assembly for the recommended cable routing setup. 

![](Images/Guide/p1.JPEG)
![](Images/Guide/p2.JPEG)
![](Images/Guide/p3.JPEG)
![](Images/Guide/p4.JPEG)
![](Images/Guide/p5.JPEG)
![](Images/Guide/p6.JPEG)
![](Images/Guide/p7.JPEG)
![](Images/Guide/p0.JPEG)

<br>
