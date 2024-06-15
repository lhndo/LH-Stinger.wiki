## Parts

The following parts are required to match the component configuration of the **FYSETC** kit:

* **Toolhead:**   
    [**Toolhead Dragon UHF + Sherpa Mini**](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Toolhead/Toolhead%20Dragon%20UHF%20%2B%20Sherpa%20%20Mini%20-%20%40LH)  

* **Aux Fan:**  
[**Flap UHF x2**](https://github.com/lhndo/LH-Stinger/blob/main/STL/Printer/Aux%20Fan/Flap%20UHF%20x2.stl)  
_Included in [STL/Aux Fan Parts.3mf](https://github.com/lhndo/LH-Stinger/tree/main/STL) (Plate: Optional UHF )_


* **Ebox:**  
[**FYSETC Spider Mount**](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/Ebox/FYSETC%20Spider%20V3%20Mount%20-%20%40MakerMylo)  


* **LHS Breakbeat - Breakout Box:**  
[**Breakout Box**](https://github.com/lhndo/LH-Stinger/tree/main/STL/Printer/Breakout%20Box)  
_Included in [STL/Breakout Box Parts.3mf](https://github.com/lhndo/LH-Stinger/tree/main/STL)_


<br>
<br>

## Issues

<br>



Issue 1001:

<hr>

**An error was found in the **Breakbeat Wiring Harness specifications V1.0**, which had the 2 Pin JST HX Fan connectors polarity flipped.**

**Fix:**

**"Sensor" Wiring Harness:**  
* De-pin the 2 Pin JST XH connectors with the following labels and flip the wires to match the orientation in the image below:  
 **Fan H**  ,  **Fan P**  

![image](https://github.com/lhndo/LH-Stinger/assets/42773937/b4f359d0-967a-408b-a955-0721f141788a)

* If using a 4 Pin Fan with internal PWM control, then separate the PWM Pin from the RGB connector, and wire it to a 2 Pin XH that goes into the -Pin of a Fan port.

![image](https://github.com/lhndo/LH-Stinger/assets/42773937/fd5f84e8-b703-4834-b14f-0858abb34db1)


<br>
<br>

Issue 1002:

<hr>

**The QuickDraw Probe microswitch is soldered to the wire**

_The probe microswitch is meant to be installed inside the printed QuickDraw probe, while the wire will be later attached to the toolhead making contact with the toolhead dock magnets._  

![](Images/Guide/microwire.png)


**Fix:**
* Desolder the probe from the cable

<br>

<br>

Issue 1003:

<hr>

**AGND jumper is missing from the LHS Breakbeat board**

_The AGDN pins provide ground to the thermistors. It is an optional input that allows bringing a filtered analog ground to the sensors. If that is not provided, then the pins should be bridged._  

![](Images/Guide/agnd.png)


**Fix:**
* Install a jumper to bridge the two AGND pins

<br>


<br>

