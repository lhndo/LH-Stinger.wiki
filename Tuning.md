- [Extruder Tension](#extruder-tension)
  - [Z Offset](#z-offset)
  - [Bed Tramming](#bed-tramming)
  - [Printing](#printing)

# Extruder Tension

![Extrusion Test](Images/Guide/extrusion_test.png)

For this step we will use an in-air max flow test.  

***Adjusting extruder tension***

* Use PLA and heat your hotend to 235C
* Tension your extruder screw at maximum, then back off a turn
* Start increasing the extrusion feed rate until you find the exact point where the motor start skipping
* Start backing off the screw the tension, and find the point where the motor stops skipping and starts slipping filament. You should be able to hear the grinding
* Increase the tension a just tiny bit to be back into motor skipping zone
 Note that you might have to increase the feed rate as you lower the extruder tension  

<br>

## Z Offset

![Z Offset](Images/Guide/offset.png)

I prefer to using the following workflow for setting up the Z Offset:

#### Babystepping

* Home the printer and dock the probe
* Run the "**PARKCENTER**" macro to position the nozzle in the center of the bed
* Increase the Z-Offset a few times( use +0.05 ) with the dashboard controls above
* Lower the toolhead to Z: 2mm using the main Toolhead controls
* Place a paper under the nozzle and lower Z further to 0. If it touches at 0, increase the Z-Offset more.
* Start lowering the Z-Offset until you feel the nozzle scraping the paper
* Click the Save button

<br>

#### Live Adjust

* Start printing a single large flat layer
* Babystep the Z-Offset while printing to fine adjust your Z-Offset
* Remember to save your setting when reaching the desired result

<br>

Note: When printing with higher nozzle temperatures, reaching 300C, you will have remember to increase the Z-Offset to compensate for the nozzle thermal expansion.  

<br>

## Bed Tramming

While the Z Tilt procedure takes care of the X bed to gantry alignment (to a certain point), the bed requires to be trammed on the Y axis for optimal bed flatness. This will ensure alignment between the bed plate and the direction of motion.  

This procedure will require shimming the bed screws with washers, paper, or other materials that not creep under heat. Just ensure that the diameter of the shim is small enough not to damage the PI heater.

* Run a home and tilt process by using the "**QD HOME TILT**" macro
* Generate a bed mesh

![Extrusion Test](Images/Guide/tram.png)

* Looking from the Y axis, take note of the Z values of the points marked above (hover the mouse cursor over the points to read the values).
* You would want for the A1 and A2 point to match, same as with B1 and B2.
* In case they are different, for example: **B1 Z:0.5**, and **B2 Z:-0.5**, you need to shim and raise the B2 screw location by 1mm to get have both points in the same plane.
* After inserting the shims and tensioning the screws with the same torque, repeat the procedure above.
* A caliper will help you measure the shim thickness during this process.

<br>

Make sure to evaluate the final result by running "**QD HOME TILT**" macro again and generating a new bed mesh.  

If the bed tilt is not satisfactory on the X axis (left to right), the you might need to adjust the **[z_tilt]** point locations in the quickdrawprobe.cfg file. It is possible that the points sampled for Z Tilt are not idea and are in an area that is not flat.  

Note: Sometimes under extreme pressure, or due to the order the bed screws are tightened, the bed mighty bow. You can compensate for this by tightening the screws progressively in sequence.  

⚠️ Do not remove the washers or spacers from the initial printer setup. You can risk damaging the PI bed heater if it comes in contact with the screws under the bed, resulting in a potential fire risk. It is always recommended to increase the bed to carriage spacing instead.

![Bed flatness](Images/Guide/flatness.png)

The final results can be deceiving based on the color visualization and Z-max scale.  
Always observe the Range value. A range between 0.1 and 0.2 will give good results.  

Putting some effort into this process can give good results. The CF plate assembly can be very forgiving to tramming, and maintains the same flatness during heat cycles due to the very low thermal expansion of the CFRP characteristics.

Do not get carried away with this process right after setting up the printer. Parts need to settle down and you might have to do other adjustments that might require removing the bed plate. Aim for something satisfactory and come back and redo this process later on.  

<br>

**Before**
![Bed Tram Before](Images/Guide/tram_before.jpg)
**After**
![Bed Tram After](Images/Guide/tram_after.jpg)
*Images by @abstractFlo*

<br>

## Printing

The following calibrations stay valid as long as the extruder/hotend/nozzle setup remains the same.  

Per filament:

* Pressure Advance
* Flow ratio

Per filament type:

* Max volumetric speed
* Temperatures
* Cooling  
  