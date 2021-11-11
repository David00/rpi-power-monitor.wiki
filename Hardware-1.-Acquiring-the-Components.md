This page lists all the hardware required to bring this project to life.  Unfortunately, nearly all of the components, including the custom PCB, have a minimum quantity requirement if you order everything yourself.  Please read this page entirely before purchasing hardware - some of the resistor values depend on the specific current transformers you need, which in turn depend on the diameter and current rating of the cables you intend to monitor.

To make things as easy as possible, I've included a bill-of-materials for LCSC.com. Unfortunately, they don't offer the MCP3008, so you'll have to source that separately.  Here is the BOM for LCSC, which you can import directly in their website:
[BOM_Latest.xlsx](https://github.com/David00/rpi-power-monitor/raw/docs/Fabrication/BOM_Latest.xlsx)

While my intention is not to commercialize this project, I feel that it is only necessary that I offer a "kit" which includes only the required quantity of components and the custom PCB. If you don't want to source all the components yourself (or you don't want to be forced to pay for hundreds of extra components), check out my [website](https://power-monitor.dalbrecht.tech/) where you can order a kit and current sensors.

If you'd like to source everything else yourself, grab the [gerber fabrication file](https://github.com/David00/rpi-power-monitor/raw/docs/Fabrication/Gerber_Latest.zip) and use it to submit an order with your favorite PCB manufacturer.

The remaining components are listed below, which you should be able to source easily online:

* Raspberry Pi 4B (2GB) with power supply and at least a 32GB microSD card.
* One Microchip Analog to Digital Converter [MCP3008](https://www.digikey.com/product-detail/en/microchip-technology/MCP3008-I-P/MCP3008-I-P-ND/319422) 
* Up to 6 current transformers
* Bulk UTP cat5e cable to extend the CT leads to your Raspberry Pi (and one shielded RJ45 connector to terminate the cat5e cable).
* [9V AC Transformer](https://power-monitor.dalbrecht.tech/product/9v-ac-transformer-north-america-only/)
* Four M2.5 standoffs to support the custom PCB over top of the Raspberry Pi.
* [Kill-A-Watt energy meter](https://www.amazon.com/P3-P4400-Electricity-Usage-Monitor/dp/B00009MDBU) (or similar)
* [AC clamp meter](https://www.amazon.com/s?k=ac+clamp+meter)
* A high powered [purely-resistive load](https://www.homedepot.com/p/HDX-600-Watt-Halogen-Portable-Work-Light-H600P/307697514) (see the bottom of this page for more details)
* A "light-duty" extension cord (16AWG or smaller)

---

### A note on current transformers...

In the [previous step](https://github.com/David00/rpi-power-monitor/wiki/Getting-Started), you should have identified the specific cables you want to monitor (and their diameters). For my main electrical panels, I used the following sensors:

* For my 100A subpanel: YHDC SCT-013-000 (which has a 13mm opening). 
* For my 200A main panel: PZCT-02 (which has a 16mm opening)

> IMPORTANT: The current transformer should be of the "current output" type. The two CTs listed above are suitable, but if you seek out a different CT, ensure that it outputs a _current_ and not a _voltage_.  Refer to the datasheet of the CT sensor you choose (if it differs from the 2 options I've listed above) to make sure it puts out a current.  All of the CTs available on my [website](https://power-monitor.dalbrecht.tech/) were designed to work specifically with this project.

The value of the resistors used on the board depends on the current transformer that is providing the input data. If you purchase different CTs other than those listed above, you must recalculate the burden resistor value according to the theory [here](https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/interface-with-arduino#calculating-a-suitable-burden-resistor-size). Note: the reference voltage used in the burden resistor calculation is 3.3V, not 5V.  Always round the calculated burden resistance value **down** to the nearest integer to prevent an overvoltage event on the ADC input.

One burden resistor per CT is required. Here are the values used for the sensors I used in my implementation. (These resistor values are already included in the BOM - you will only need to adjust the quantity to match the quantity of CTs you intend to order).

* The YHDC 100A CT (SCT-013-000) requires a burden resistor of 22Ω.
* The PZCT-02 100A CT requires a burden resistor of 10Ω.
* All CTs on my website require a burden resistor of 22Ω.

> The diameter and current capacity of the wires you intend to monitor determine which CT you'll ultimately need. Since both the YHDC and PZCT sensors are suitable for up to 100A, the diameter of your mains will determine which one you should get. If your mains are <= 12mm in diameter (including insulation), go with the YHDC brand. They are a better quality sensor. Also, I would not recommend using a current transformer rated for 100A to measure 15A or 20A circuits. I have current transformers rated for as low as 20A available in [my shop](https://power-monitor.dalbrecht.tech/product-category/current-transformers/), and they include the proper value burden resistor.

For example, if you plan to use three of the YHDC CTs and two of the PZCT CTs, you will need to use three 22Ω resistors and two 10Ω resistors.

---

### Extending the CT cable...

The leads on the YHDC CTs are only about 3ft in length, but they come pre-terminated with a 3.5mm male plug. The leads on the PZCT CTs are much shorter and will need to be extended. OpenEnergyMonitor has thorough documentation about proper ways to extend the CT cable [here](https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/extending-ct-cable), so I won't repeat the information already shared there.  

Instead, I will explain what is required to use the custom PCB.  The custom PCB has a standard RJ45 ethernet jack to accommodate 4 CTs.  The leads of each CT can be wired to a single pair within a cat5e cable. Following a standard TIA-568B ethernet termination, here is how the cat5e colors map out to the analog to digital converter input channels:


| Cat5e Pair Color  | Channel # |
|--------|-----------|
| Orange | Ch. 0     |
| Green  | Ch. 1     |
| Blue   | Ch. 2     |
| Brown  | Ch. 3     |

And here is the previously mentioned TIA-568B cable termination standard:

![](https://raw.githubusercontent.com/David00/rpi-power-monitor/docs/Images/TIA-568B.png)

You should document the channel number associated with each CT _somewhere_ to avoid confusing yourself in the next steps. I labeled the actual CT leads.  Here is my finished CT / cat5e extension.

![](https://raw.githubusercontent.com/David00/rpi-power-monitor/docs/Images/Cat5e%20with%20CTs.jpg)

---

### Purely Resistive Load...

You'll need a device that you can use during the calibration process, and the only type of device suitable for the job is one that is purely resistive.  These are usually devices that put out heat.  Devices with electric fans or digital circuitry should not be used. 

I recommend purchasing a simple halogen work light from your nearest hardware/home-improvement store. They're inexpensive, consume several hundred watts, and perfect for our purposes. Plus, you can always keep it around the house when you need some extra light.

**_Why so specific?_**

Later on in the process, prior to installing the Pi power monitor in your electrical panel, we'll be fine-tuning and calibrating the Pi to improve the accuracy. The Pi needs to be calibrated because the individual components on the custom PCB and the current transformers all have unique variances. 

We need a purely resistive load for one **major** reason: the current and AC voltage wave forms from such a load are in phase with each other.  This means that the power-factor from such a load should be exactly 1.  Don't worry if you don't understand what this means yet. There will be more on this subject in the [Phase Correction](https://github.com/David00/rpi-power-monitor/wiki/Phase-Correction-Theory) section of the Wiki.
