## Contents:
<!--ts-->
- **[General Notes](#general-notes)**
- **[Frame](#frame)**
    - [Drill and Tap Guide](#drill-and-tap-guide)
    - [Assembly](#assembly)
    - [Preloading T-Nuts](#preloading-square-t-nuts)
- **[Z](#z)**
    - [Z Mount Assembly](#z-mount-assembly)
    - [Z Tensioners](#z-tensioners)
- **[Y](#y)**
    - [Feet Assembly](#Feet-Assembly)
    - [Motor Mount Assembly](#Motor-Mount-Assembly)
    - [Carriage](#carriage)
    - [Y Belt Installation and Tensioning](#y-belt-installation-and-tensioning)
    - [Bed](#bed)
- **[X](#x)**
     - [X Mounts](#x-mounts)
     - [X Gantry](#x-gantry)
     - [X Belt Installation](#x-belt-installation)
- **[Belt Tension](#Belt-Tension)**
- **[Endstops](#endstops)**
- **[Probe](#probe)**
- **[Cable Routing](#cable-routing)**
<!--te-->

<br>

>[!IMPORTANT]  
> Please ensure you read the [**Safety**](Safety) section of this guide. 
<br>

# General Notes

It is recommended to load the [**CAD Models**](https://github.com/lhndo/LH-Stinger/tree/main/CAD) into the **Online Viewer** or **Fusion 360**  and study them closely before and during assembly.  
The models have been designed to reflect a real build as close as possible and will serve as your main reference guide.

If you don't have access to **Fusion 360**, then you can download a free version for personal use from here: https://www.autodesk.com/products/fusion-360/personal


As an alternative, you can use the following **Online CAD Viewers** in your browser.
Inside the viewer you can open the *model browser* to identify the components needed.

[**Printer - Online CAD Viewer**  ](https://undoz.autodesk360.com/g/shares/SHd38bfQT1fb47330c995e544902a3da36e0?mode=embed)  
[**Toolhead - Online CAD Viewer**  ](https://undoz.autodesk360.com/g/shares/SHd38bfQT1fb47330c997cd77d01dc404337?mode=embed)  
[**Ebox - Online CAD Viewer**  ](https://undoz.autodesk360.com/g/shares/SHd38bfQT1fb47330c99017bc93465881edb?mode=embed)  

The [**STL**](https://github.com/lhndo/LH-Stinger/tree/main/STL) folder (and **Other Parts.3mf**) contains an additional set of parts designed to aid you during the assembly process. It is recommended to print these parts and refer to the CAD for instructions on their usage.

![frame drill guide](Images/Guide/extras.png)

<br>

Please feel free to join the [**LH Stinger Discord**](https://discord.gg/EzssCfnEDS) server to ask for advice, or to study other **LH Stinger [**Build Logs**](https://github.com/lhndo/LH-Stinger/wiki/Build-Log)**.  

# Frame

### Drill and Tap Guide

* If your extrusions did not come pre-tapped, then the following areas will have to be tapped to accommodate M8 screws.
* The brackets are usually not made to take M8 screws, so the holes marked in blue will have to be enlarged with a drill.    

![frame drill guide](Images/frame_drill_guide.png)

### Assembly

* Due to the modular nature of the design, you are free to build the main assemblies in any order you like.
* My personal preference was the build them in the following sequence: EBox, Toolhead, Main Frame, X axis, Y axis.

![assemblies](Images/Guide/assemblies.png)

<br>

### Preloading Square T-Nuts 


* Preload the following Square T-Nuts before closing the extrusion members.  

![Nut Preloading](Images/Guide/nut_preload.jpg)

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
* Use the printed guides to help with the alignment of the rails. Try to mirror the exact steps, movements, and guide placement on both sides to ensure precise alignment.  

<br>

# Z


### Z Mount Assembly

<br>

:exclamation: **The printed parts have markings on them to help with alignment and installation.**

Left Mount:
![](Images/Guide/z_mount_mark.png)

Right Mount:
![](Images/Guide/z_mount_mark_R.png)


* Please consult the diagram below for the Z Bearing Stack Assembly 

![](Images/Guide/z_bearing_stack.png)


### Z Tensioners

<br>

:exclamation: **The printed parts have markings on them to help with alignment and installation.**

![](Images/Guide/z_tension_mark.png)

Assembly Cross Section and Hardware:

![](Images/Guide/z_tensioner_cross.jpg)
![](Images/Guide/z_cross.png)

Note: Add touch of glue to permanently lock the tensioning screw to the retaining hex nut.
  

<br>

# Y


### Feet Assembly
<br>

*Note: The Square nuts in the assembly below have to be pre-inserted into the extrusion prior to the Y stepper mounts.*  
*It is recommended to use larger washers than the image below.*  

![](Images/Guide/feet.JPEG)  

### Motor Mount Assembly
<br>


![](Images/Guide/y_mount_screw.png)

> [!TIP] 
> For ease of installation, you can pre-insert the small screw that attaches the stepper and secure it temporarily with a hex nut. This is later tightened into the stepper motor though the side access hole.  

![](Images/Guide/y_screw.png)

<br>

**Motor Pulley**  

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
> Another way is to de-flange the pulleys (if possible) as described in the [Y Pulley Mod](Y-Pulley-Mod)

![](Images/Guide/y_shaft.png)


<br>

> [!TIP]  
>  If the bearing is too loose into the mount, you can attach a piece of tape to decrease the tolerance.  
> The same can be done on the stepper motor inner face plate to change the alignment if necessary. 

<br>

![](Images/Log/yc_e.jpg)

<br>

An optional pulley mod is available here: [[Y-Pulley-Mod]]*

<br>


### Carriage

<br>

:exclamation: Cutting, drilling, or sanding carbon fiber has to be done in a well ventilated space and wearing a respirator mask. Wetting the surface helps to minimize the airborne particles. Please research the safety recommendations regarding processing carbon fiber composites. 

- Cut the extra pieces using a small handsaw, Dremel or Jigsaw.
- Sand the places where the cuts were made.  

![](Images/Log/c_a.jpg)  

<br>

- Use a file and sandpaper to round the holes in which the belt loops around, to avoid the possibility of the belt being cut by the sharp edge.
  
![](Images/Guide/filec.png)  

<br>

- Put the plates together and trace the outlines where the plates overlap using a visible pen.
- Sand the overlapping areas that will make contact together.
- Clean the surfaces very well using Isopropyl Alcohol.
- Prepare a couple of screws, washers, clamps and Vaseline 
- Add a thin layer of epoxy to one of the sanded areas. 
- Position the pieces together precisely and clamp them.
- Add Vaseline to the screws as an epoxy release agent, and secure the plates together, while double checking for alignment
- Leave to cure according to the instructions.

![](Images/Log/c_b.jpg) 

<br>

![](Images/Log/c_c.jpg) 

<br>

- Sand flat the mating side the Y cart mounts.
  
![](Images/Guide/sady.png)

**Carriage Mounting**

Below are a couple of tips if you encounter any binding or misalignments during the Y carriage and cart mount installation:

* On each side, tighten the carriage to the mount by tensioning the screws progressively, but tightening the middle screw a bit more each time so that the carriage won't bow.
* After fully tightening, loosen the right side screws of the carriage to the cart mount just enough so things can self adjust (not totally loose or free). Move the carriage back and forth gently a few times.
* Tighten the right side again, as recommended in the first point.
* Loosen the right side screws between the cart mount and the cart just enough to self adjust. Move the carriage back and forth.
* Tighten the mount to the cart.
<br>

Try the following steps if the movement still binds:

* Loosen up the right rail screws just enough so it can self adjust. Move the carriage front and back to align the rail to the opposite one. Tighten it back using the same amount of torque/turns and do not over tighten it.
Move the cart and notice if there are individual binding spots. Adjust the torque of the screws between the rail and the extrusion in that location, and see if the binding improves.

<br>

### Y Belt Installation and Tensioning 


:arrow_right: **For the bed heater installation instructions please check the [[Belt Installation Y Axis]] guide.**


<br>
  


*Note: In the images below, the Y axis has a printed test carriage installed.*  

![](Images/Log/y_a.jpg)  
![](Images/Log/y_a.jpg)  



  
![](Images/Log/c_l.jpg)

<br>


### Bed 

>[!CAUTION]
> :exclamation: **Double check if there is enough clearance between the bed and the heater. Insert spacers or washers to increase the distance to a safe margin where there is no change of the heater rubbing with the screws.  
>If the screws come into contact with the bed heater, they will rub the polyimide layer, cause a short and start a fire!**  

![](Images/Guide/heatershort.png)  

* At minimum use one 3mm CF spacer + 1mm washer and check for clearance. Best to use 2x 3mm CF spacers.

![](Images/Guide/bedclearance.png)  

<br>

:arrow_right: **For the bed heater installation instructions please check the [[Bed Heater]] guide.**


<br>

# X

### X Mounts

<br>

**Right Mount**

* Insert the the idler shaft, two precision shims/washers, and the toothed idler.
* Screw the mount to the cart.

![](Images/Guide/x3.png)

**Left Mount**

  * Preload the four cart screws thought the round opening.
  * Screw the mount to the cart by using the hex key access holes from the right side.
  * Insert the hex nut in the side opening for the Z belt clamp
  * Attach the Z belt and tighten the securing screw that goes into the hex nut. 
     * Attention! This screw is only intended for some extra safety. Too much torque on it can crack the part.
  * Attach the stepper motor. 
  * Attach the Double Shear insert, make sure it clears all the inner components, and tighten it.
 
  
  <br>

*Note: The Square nuts in the assembly below have to be pre-inserted into the extrusion prior to attaching it to the mounts.*  


![](Images/Guide/x1.png)
![](Images/Guide/x2.png)



### X Gantry

<br> 
  
- Make sure to leave a gap in the following places. This is so it permits movement during the Z tilt procedure.  

![](Images/Guide/xgap.png)  

<br>

**The X Gantry requires a series of special steps to ensure a proper installation.**  
**Please read them carefully.**  

* Preload the extrusion with two 2020 M5 square nuts on each side.
* Insert the X extrusion into the mounts.
* Check the left and right spacing and make sure that it is even.
* Press down to ensure that it sits flat, then pull it towards the front so it's aligned against with mount's front wall.
* Loosely attach the screws. We want the extrusion to be able to tilt freely
* Attach the endstop mount. Leave a small gap on the left side to account for the extrusion tilt motion. 
* Run a Home and Z tilt procedure in klipper
* After the Z tilt has been set, and the gantry is aligned to the bed, start tightening the screws
* ❗ The front 1,2 screws require a **medium-low torque**, while the rear ones, 3, 4, require a **low torque**. This is to ensure that the gantry can tilt freely without putting a lot of stress on the mounts.
* Ensure that the screws sit on washers, and then tighten them in the following order: 1,4,2,3
* From time to time check the torque of the screws. It is possible that they will tighten themselves due to the gantry tilt motion.   



<br>
  

![](Images/Guide/x_gantry.png)



<br>

### X Belt Installation

<br>

* If the belt is too difficult to insert, then try coating it with some soap and water. 

![](Images/Guide/x_belt.png)

<br>

:arrow_right: **For more information please consult the [[Toolhead]] guide.**

<br>

# Belt Tension

<br>

* Pease refer to the following guide for setting up the belt tension: **[Belt Tension](Tuning#Belt-Tension)**  

<br>

# Endstops

**Microswitch installation:** 

- Test that the microswitch fits into the mount. There are usually backside holes in the mounts to push it back out.
- Insert two cables though the mount channels (I did it though the cable exit towards the microswitch socket)
- Solder the outside pins of the microswitch to the cable
- Insert the microswitch into the mount and attach the M2 screws (if the mount has holes and your microswitch holes are 2mm diameter)
- Zip tie the cable to the mount
- Leave 10cm of cable in the back and crimp a two pin female Molex micro-fit  

<br>

![](Images/Log/w_a.jpg)

<br>

# Probe

The following steps will ensure that the probe dock is properly set to work with the default parameters set in the configuration (**quickdrawprobe.cfg**)

1. Install the probe dock 97mm from the Z pillar (1)
2. Move the toolhead over the probe location, and lower the X gantry until the point where it touches the Z endswitch (3)
3. Adjust the dock height (2) so that the probe magnets engage with the Toolhead dock (4)

![](Images/Guide/probe.png)

<br>


# Cable Routing

➡️  Please check the [LH Stinger CAD](https://github.com/lhndo/LH-Stinger/tree/main/CAD/Printer) mode for the recommended cable routing setup. 

![](Images/Guide/p1.JPEG)
![](Images/Guide/p2.JPEG)
![](Images/Guide/p3.JPEG)
![](Images/Guide/p4.JPEG)
![](Images/Guide/p5.JPEG)
![](Images/Guide/p6.JPEG)
![](Images/Guide/p7.JPEG)
![](Images/Guide/p0.JPEG)

<br>
