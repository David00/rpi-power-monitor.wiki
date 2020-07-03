## Phase Correction Theory

Oh great, it's theory time! If the title hasn't scared you away, you might actually find this section quite helpful! Towards the end of the [Hardware 1 page](https://github.com/David00/rpi-power-monitor/wiki/Hardware-1.-Acquiring-the-Components#purely-resistive-load), I said that you'll need a purely resistive load. What the heck is a purely resistive load?

Simply put, it's a device that consumes **all** of the energy that goes to it. It has **no motors** and **no capacitors**. Resistors dissipate energy in the form of heat, so a purely resistive load is one that puts out heat. But wait! Not all devices that put out heat are purely resistive. Electric heaters often have motors (fans), and other devices that get hot might have some sort of digital temperature selection. Your best bet for this project is going to be a device that puts out a lot of heat and does so very, very steadily. I highly recommend you acquire a halogen work lamp. The higher power consumption it has, the better. I personally used [this one](https://www.homedepot.com/p/HDX-600-Watt-Halogen-Portable-Work-Light-H600P/307697514) from Home Depot.

### Phase (Explained)
Consider the following diagrams of resistive, inductive, and capacitive loads:

![](https://raw.githubusercontent.com/David00/rpi-power-monitor/master/docs/power-factor.png)

These hypothetical plots show how the voltage and current wave-forms of the three different types of loads relate to each other. You can see that for a resistive load, the voltage and current waves line up on top of each perfectly. Their _amplitude_ may not match, but their peaks, troughs, and zeroes do.  These waves are said to be _in phase_ with each other. In the inductive and capacitive loads, there is some difference between the voltage and current wave forms. This difference means that these two loads are out of phase. The amount that the current and voltage wave forms are out of phase is called Phi (Φ), and it's measured in degrees. Since power is equal to Voltage x Current, any difference in phase **when there isn't supposed to be one** will introduce a measurement error in the calculations.

Consider the instantaneous power at any given moment in time. Instantaneous power is the instantaneous current * the instantaneous voltage, as shown below:
![](https://raw.githubusercontent.com/David00/rpi-power-monitor/master/docs/power-factor-annotated.png)

If our _measured_ current wave is slightly out of phase when compared to the voltage wave, our power calculation will not be accurate. Please note that I am talking specifically about **resistive** loads and not capacitive or inductive loads. Capacitive and Inductive loads will always have a phase difference between the voltage and current waves. However, with our purely resistive load, we can assume that the voltage and current wave form are supposed to be in phase with each other. 

### Where Does Phase Error Come From?

Now that we've reviewed the characteristics of a purely resistive load... imagine that you are the Raspberry Pi. Here are the instructions that you send to the analog to digital converter (ADC):

  1. Change ADC channel to the A/C voltage channel
  2. Read a single instantaneous voltage value 
  3. Change ADC channel to the CT0 input channel
  4. Read CT0's instantaneous current value
  5. Change ADC channel to the CT1 input channel
  6. Read CT1's instantaneous current value
  7. Change ADC channel to the CT2 input channel
  8. Read CT2's instantaneous current value
  9. Etc... all the way through CT5.

Sending these instructions takes TIME. A very, very, very small amount of time, but one that is measurable and calculable nonetheless. In fact, I have calculated that on my Raspberry Pi 3B+, it takes about 32µs to switch ADC channels and read the value. The difference in time between reading the voltage and current inputs is our biggest source of phase error.

It follows that our largest phase error will come from the measurement that takes the longest amount of time between current and voltage readings. We can reduce the error as much as possible by simply reducing the amount of time between current and voltage readings - not by speeding the processor up, but by changing the order in which current and voltage are sampled. Instead of reading the voltage first, then all the current sensors, I sample the voltage wave in the middle of all the current samples. [Here (lines 75 through 82) is the part of the code that specifies the order in which samples are read.](https://github.com/David00/rpi-power-monitor/blob/master/power-monitor.py#L75)

From the code above, you can see that the order of sampling is ct0, ct4, ct1, VOLTAGE, ct2, ct3, ct5.  Therefore, ct0 and ct5 will have the largest amount of phase error since they are the furthest away _in time_ from the voltage sample, whereas ct1 and ct2 will have the smallest amount of phase error).

Here is exactly what it looks like using real data from my board. First, CT5, with the largest phase error:
![](https://raw.githubusercontent.com/David00/rpi-power-monitor/master/docs/CT5-phase-error.png)

And here is CT2 with the smallest phase error:
![](https://raw.githubusercontent.com/David00/rpi-power-monitor/master/docs/CT2-phase-error.png)