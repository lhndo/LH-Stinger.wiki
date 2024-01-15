## Contents:
<!--ts-->
- **[Frame](#frame)**
    - [Drill and Tap Guide](#drill-and-tap-guide)
    - [Assembly](#assembly)
- **[Z](#z)**
    - [Z Mount Assembly](#z-mount-assembly)
    - [Z Tensioners](#z-tensioners)
- **[Y](#y)**
    - [Stepper motor and pulley preparation](#stepper-motor-and-pulley-preparation)
    - [Carriage](#carriage)
    - [Y Belt Installation and Tensioning](#y-belt-installation-and-tensioning)
    - [Bed](#bed)
- **[X](#x)**
     - [X Mounts](#x-mounts)
     - [X Gantry](#x-gantry)
     - [X Belt Installation](#x-belt-installation)
- **[Belt Tension](#Belt-Tension)**
- **[Endstops](#endstops)**
- **[Cable Routing](#cable-routing)**
<!--te-->
# Frame

### Drill and Tap Guide

![frame drill guide](Images/frame_drill_guide.png)

### Assembly

:exclamation: **Please check the CAD and pre-insert the Square T-Nuts prior to closing the ends of the frame members.**

<br>

- Use the printed inserts to hold the square T-nuts into position. You can move the inserts using a hex key inserted into the circular hole.  

![](/Images/Guide/nut_clamp.jpg)

<br>

# Z

<br>

### Z Mount Assembly

<br>

:exclamation: **The printed parts have markings on them to help with alignment and installation. Please consult the CAD model for guidance.**

![](Images/Guide/z_mount_mark.png)


### Z Tensioners

<br>

:exclamation: **The printed parts have markings on them to help with alignment and installation. Please consult the CAD model for guidance.**

![](Images/Guide/z_tension_mark.png)
  

<br>

# Y


### Feet assembly
<br>


![](Images/Guide/feet.JPEG)  

### Stepper motor and pulley preparation  
<br>

**Mount**  
- Make sure to insert that small screw that attaches the stepper beforehand. This is tightened onto the stepper though the side access hole.  

![](Images/Guide/y_mount_screw.png)

<br>

**Pulleys**  

- Insert the bearing into the mount first.  
- Attach the pulley to the shaft and leave some gap not to rub with the stepper motor's face.  
- Insert the stepper with the pulley attached into the mount and bearing.  

❗ Note: For the front Y pulley, I recommend attaching the grub screws on the smooth side of the shaft. This will be used to sync the AWD steppers.


![](Images/Guide/y_shaft.png)


<br>

- If the bearing is too loose into the mount, you can attach a piece of tape to decrease the tolerance.  
  The same can be done on the stepper motor inner face plate to change the alignment if necessary. 

<br>

![](Images/Log/yc_e.jpg)

<br>

*Note: An optional pulley mod is available here: [[Y-Pulley-Mod]]*

<br>


### Carriage

<br>

:exclamation: Cutting, drilling, or sanding carbon fiber has to be done in a well ventilated space and wearing a respirator mask. Wetting the surface helps to minimise the airborn particles. Please research the safety recommendations regarding processing carbon fiber composites. 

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

<br>

### Y Belt Installation and Tensioning 


<br>

- Attach a screw to the hex nut and push it inside the tensioner (right). Some force, or heat might be needed.
- Glue the hex nuts into the sockets of the belt clamp (left) to prevent them from falling during installation.   

![](Images/Guide/tensioners.JPEG)

<br>

- For ease of installation, insert a piece of tape though the carriage hole and attach it to the belt. Make sure that you attach a strip of tape on the underside of the belt as well.  
  Pull the belt though.

![](Images/Log/c_e.jpg)

<br>

- This is the belt setup and tightening tool.
- One side helps with securing the nuts in place for attaching the top tensioning plate.
- The other side is helps aligning the hex key for tensioning the belt with the bed mounted. 

![](Images/Log/c_f.jpg)

<br>

- Pull the belt tight and hold it with one finger on ribbed part. The belt needs to be pre-tensioned. 

![](Images/Log/c_g.jpg)

<br>

- Make sure the tensioning screws are inserted into the tensioner, but not screwed all the way though
- Place the tensioner onto the belt making sure that the teeth align, and hold it in place with the other finger.

![](Images/Log/c_h.jpg)

<br>

- Place the tensioner top plate, and hold it pressed onto the tensioner block.  
- Start securing the first screw.

> Note: I decided to upgrade the top plate from the printed version to a very thin PCB. This was done for the higher stiffness of the FR4 material.   

![](Images/Log/c_i.jpg)

<br>

- Now you can start tensioning the belt.
- Alternate the screws little by little making sure the block stays aligned and both screws hold the same amount of force.
- Please consult the **[Belt Tension](#Belt-Tension)** section for additional information.

![](Images/Log/c_j.jpg)

<br>

- This is how the tool is used on the tensioning side for when the bed is attached and access to the tensioner is difficult (or impossible). 

![](Images/Log/c_k.jpg)
![](Images/Log/c_l.jpg)

<br>


### Bed 

>[!CAUTION]
> :exclamation: **Double check if there is enough clearance between the bed and the heater. Insert spacers or washers to increase the distance to a safe margin where there is no change of the heater rubbing with the screws.  
>If the screws come into contact with the bed heater, they will rub the polyimide layer, cause a short and start a fire!**  

![](Images/Guide/bedclearance.png)  

<br>

**For the bed heater installation instructions please check the [[Bed Heater]] guide.**


<br>

# X

### X Mounts

<br>

**Right Mount**

* Insert the the idler shaft, two precision shims/washers, and the toothed idler.
* Screw the mount to the cart.

**Left Mount**

  * Preload the four cart screws thought the round opening.
  * Screw the mount to the cart by using the hex key access holes from the right side.
  * Attach the stepper motor. 


### X Gantry

<br>
  
- Make sure to leave a gap in the following places. This is so it permites movement during the Z tilt procedure.  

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
* From time to time check the torque of the screws. It is possible that they will tigthen themselves due to the gantry tilt motion.   



<br>
  

![](Images/Guide/x_gantry.png)



<br>

### X Belt Installation

<br>

* If the belt is too difficult to insert, then try coating it with some soap and water. 

![](Images/Guide/x_belt.png)

<br>

**For more information please consult the [[Toolhead]] guide.**

<br>

# Belt Tension

- The recommended belt tensions are the following:  

**X - 106hz**  (Carriage all the way to the left)  
**Y - 110hz**  (Carriage all the way to the back)  
**Z - 90hz**   (Pluck the rear belt segment)  

<br>

**Y Axis Tensioning**
- Move the carriage all the way to the back.  
- Loosen up the front motor pulley grub screws.  
- Insert the tensioning aid tool.  
- Adjust the screws while verifying the belt frequency.  

<br>

- To measure the belt frequency you can use the [Prusa Belt Tool](https://belt.connect.prusa3d.com/) on your phone.  
- Or you find a musical tuner app that displays frequency e.g Pano Tuner ([iOS](https://apps.apple.com/us/app/pano-tuner-lite/id449780743)/[Android](https://play.google.com/store/apps/details?id=com.soundlim.panotuner&hl=en&gl=US))

  <br>
- To calculate your own belt tension requirments you can use the following calculator: 
  https://docs.google.com/spreadsheets/d/1mgBJEO6Ef19EgX-LgE-lGDI9BayG98oX33mT0myVEUg/edit?usp=drive_link



<br>

# Endstops

**Microswitch installation:**

- Test that the microswitch fits into the mount. There are usually backside holes in the mounts to push it back out.
- Insert two cables though the mount channels (I did it though the cable exit towards the microswitch socket)
- Solder the outside pins of the microswitch to the cable
- Insert the microswitch into the mount and attach the M2 screws (if the mount has holes and your microswitch holes are 2mm diameter)
- Zip tie the cable tot the mount
- Leave 10cm of cable in the back and crimp a two pin female Molex micro-fit  

<br>

![](Images/Log/w_a.jpg)

<br>

# Cable Routing



![](Images/Guide/p1.JPEG)
![](Images/Guide/p2.JPEG)
![](Images/Guide/p3.JPEG)
![](Images/Guide/p4.JPEG)
![](Images/Guide/p5.JPEG)
![](Images/Guide/p6.JPEG)
![](Images/Guide/p7.JPEG)
![](Images/Guide/p0.JPEG)
![](Images/Guide/p8.JPEG)
