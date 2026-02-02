
- [Y Belt Clamp](#y-belt-clamp)
- [Y Belt Routing](#y-belt-routing)
- [Y Belt Tool](#y-belt-tool)
- [Y Belt Tensioner](#y-belt-tensioner)
- [Y Tensioner Installation Procedure](#y-tensioner-installation-procedure)
- [Belt Tension](#belt-tension)



##  Y Belt Clamp

<br>

**Hardware**

| Type | Item  |  Quantity |
|---|---|---|	
Hex Nut |  M3 | 2
Screw Button Head| M3 8mm | 2

<br>

**Assembly**

<br>


- Glue the hex nuts into the sockets of the belt clamp (Left) to prevent them from falling during installation 
  - Don't worry if the bottom part cracks or breaks. It is not structural, and only meant for ease of assembly

![](Images/Guide/tensioners.JPEG)




<br>

## Y Belt Routing


>[!TIP]
>
>* If you haven't attached the bed carriage yet to the Y axis yet, then it's easier to route the belt thought the extrusion first, and to attach the rear belt clamp (img. 1) **before** mounting the carriage onto the rail cart mounts.


1. Attach the Y belt and rear clamp to the carriage with two M3 8mm Button Head screws.

![](Images/Guide/yclamp.png)


>[!TIP]
>
>* If you have already routed the belt prior to this, then you can insert a narrow piece of tape though the carriage hole and then tape it on both sides of the belt to pull it though.  


![](Images/Log/c_e.jpg)

<br>

2. Route the belt though the back motor mount, under the extrusion, and then out of the front motor mount.

![](Images/Guide/ybeltloop.png)

<br>

## Y Belt Tool

* *The parts for this tool are found in the **Other Parts.3mf***

The **Y Belt Tool** is used for attaching the top tensioning plate on the front belt loop and for securing the nuts in place during the installation. It is also used for pre-tensioning the belt. This is necessary due to the short travel of the tensioning block and the high tension required.

Orientated the opposite way, it helps tensioning the belt with the bed mounted on the printer by guiding the hex key though its channels towards the tensioning screws.

<br>



**Hardware**
| Item                          | Quantity |
|-------------------------------|----------|
| Heat Insert M3 Short 5x4      | 2        |
| Nut Hex M3                    | 5        |
| Magnet 6x3mm                  | 2        |
| Screw Button Head M3 20mm     | 2        |
| Screw Socket Head M3 40mm     | 1        |

<br>



![](Images/Guide/y_tensioner.jpg)

![](Images/Guide/ybelttoolcross.png)

<br>


## Y Belt Tensioner 

**Hardware**

| Type | Item  |  Quantity |
|---|---|---|	
Hex Nut |  M3 | 2 + 2 (placed into the Y Belt Tool)
Screw Button Head | M3 12mm | 2
Screw Countersunk | M3 10mm | 2 (for the Top Tensioner Plate)

<br>

**Assembly**

1. Attach a screw to the hex nut and push it inside the tensioner (right). Some force might be needed and you can use a long screw to guide them in.

![](Images/Guide/screw.png)
 
>[!TIP]
> * A part with larger tolerances ( *AC Y Belt Tensioner - Tolerance ++.stl* ) is included in the default Printer Parts.3mf  project file
>  This can be identified by the dot feature on the side 
> 
> ![](Images/Guide/ytol.png)

<br>

2. Insert the two M3 12mm Button Head screws and make sure their ends are flush with hex nuts on the back side

![](Images/Guide/ytensblock.png)

<br>

## Y Tensioner Installation Procedure


*In the following steps we will be attaching the front belt loop to the carriage, pre-tensioning the belt, and securing the tensioner mechanism.*

<br>

- Loosen the grub screws of the front Y stepper motor pulley
- :exclamation: **Insert the two M3 hex nuts into the Y Belt Tool next to the magnets**
- Slide the Y Belt Tool under the carriage so that the hex nuts align with the screw holes for the tensioning mechanism
    - If it's blocked by the carriage, lift the front of the carriage a bit until it clears it 


https://github.com/lhndo/LH-Stinger/assets/42773937/324c5ab6-8394-41ea-9a4b-53f6daf04f61

<br>

- Pull the belt tight and hold it with one finger on the carriage
- Set the belt onto the tool and loop it though the hole and under the edge of the carriage
- While holding it, attach the top part of the pre-tensioning tool and lock it in place.
- Rotate the tensioning knob until the belt is tight


https://github.com/lhndo/LH-Stinger/assets/42773937/01562589-4b69-44e2-9192-d6355484a628

<br>

- Insert the adjustable belt tensioning block.  
  - :exclamation: Make sure the screws are set inside it and  are flush with hex nuts on the back side!
- Secure the top plate
  - The M3 10mm Countersunk screws have a very small tolerance so you might need to push down hard for them to grab onto the hex nuts underneath the carriage 


https://github.com/lhndo/LH-Stinger/assets/42773937/227d3983-90fa-44c6-971e-ab9281ccc1b5

<br>

- Remove the tensioning tool
- Move the carriage back and adjust the belt tension by using the two screws in adjustable clamp
   - Note: You don't have to use the tensioning like I do in the video. That side of the tool is mainly intended for tensioning with the bed attached.

https://github.com/lhndo/LH-Stinger/assets/42773937/a9d31df6-dd9f-4abd-b3e7-d25a2c7de683

<br>

- Finish by performing a step sync procedure and secure the grub screws of the front pulley.

<br>

>[!TIP]
> * If you have belt slipping issues, then a strip of Kapton tape can be added on top of the tensioner block to ease the movement and apply more pressure.  
> * A strip of PVC tape can also be added on the CF carriage where the back of the belt touches to increase pressure and friction.   
> 
> ![](Images/Guide/tensionkapt.png)
>

<br>

<br>

>[!TIP]
> * Due to the heat proximity of the assembly, it is highly recommended to replace the printed top tensioner plate with a ~1.5mm drilled scrap PCB (FR4) plate, or aluminum. Make sure the screws have enough clearance from the heater, not to damage it and cause a short.
>
> ![](Images/Guide/bed_tens_plate.jpg)
>
> * A custom FR4 PCB Plate design can be found in [User_Mods: Y Tensioner PCB Retailer Plate](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Printer/Y%20Tensioner%20PCB%20Retainer%20Plate%20-%20%40LH) 
>
>![](https://raw.githubusercontent.com/lhndo/LH-Stinger/main/User_Mods/Printer/Y%20Tensioner%20PCB%20Retainer%20Plate%20-%20%40LH/Assets/1.png)

<br>

## Belt Tension

 * The recommended Y belt tension is 118hz
 * Please refer to the **[Tuning Guide](Tuning#Belt-Tension)** for recommendations on the belt tensioning procedure and syncing the Y stepper motors

<br>
