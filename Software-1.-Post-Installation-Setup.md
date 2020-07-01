Before continuing on this page, make sure you have the following:
* All the hardware components, including a fully assembled custom PCB, at least 1 current transformer, and a [high power resistive load](https://github.com/David00/rpi-power-monitor/wiki/Hardware-Requirements#purely-resistive-load).
* The software installed according to the instructions in the [README](https://github.com/David00/rpi-power-monitor#installation)

This section will walk you through running the software for the first time and introduce the different run modes that will be used during the calibration process.  The [Calibration & Phase Correction](https://github.com/David00/rpi-power-monitor/wiki/calibration-phase-correction) section will provide more of a step by step style instructions for actually applying the information below.

---

## Running software for the first time

Assuming you've established an SSH connection to your Pi, issue the following commands to start the software in `debug` mode.  This will let you see the raw data that the circuitry is measuring, so make sure that you have connected at least the 9V AC transformer to the custom PCB.

    cd ~/rpi-power-monitor/
    python3 power-monitor.py debug "First launch"

The program will take a few seconds to run and then print `file written` to the screen. To view the file, visit your Pi's IP address in a web browser, and you should see the Index listing with a single file titled First_launch.html. If instead you see the "Welcome to nginx!" page, make sure you've setup Nginx properly according to [step #7 of the  README](https://github.com/David00/rpi-power-monitor#installation). Click on the `First_launch.html` link, and you'll see an interactive plot of the raw data. 


#### What am I looking at? 

Hopefully you are looking at a plot with at least one sine wave (representing the AC voltage). If you've connected your CT sensors to the PCB and they have a live conductor flowing through them, you should see a little bit of data on those channels as well. The interactive plot contains a visualization of the raw data that comes out of the analogue to digital converter. 2000 samples are taken from each of the channels.  

This raw data is directly proportionate to the actual current flowing through the CT channels and to the voltage measured from the 9V AC step down transformer.  The actual value of the ADC output isn't that important right now - you just want to make sure that you're seeing data where there should be, and none where there shouldn't be.

Here's an example - I've hidden the traces from each of the CT outputs for simplicity:

![](https://raw.githubusercontent.com/David00/rpi-power-monitor/master/docs/ac-voltage-output.PNG)

---

## Modes of Operation

There are three modes that the software can run in:
* `debug` mode
* `phase` mode
* Regular mode

---

### `debug` Mode

<ins>What it does:</ins> takes one set of 2000 samples per input channel, saves the raw data to a file on disk, builds an interactive plot of the raw data, and prepares an HTML file containing the plot for you to inspect.


<ins>How to use it:</ins> Launch `power-monitor.py` using the `debug` keyword followed by a chart title. Example:

    python3 power-monitor.py debug "Initial Test"

---

### `phase` Mode

<ins>What it does:</ins> reads the previously stored sample data and performs the phase correction on the sampled data, then builds a plot containing the raw sampled data, and the phase corrected data.

<ins>How to use it:</ins> Launch `power-monitor.py` using the `phase` keyword followed by a chart title. Example:

    python3 power-monitor.py phase "phase calibration example"

--- 

## Viewing Plots

To view the reports from `debug` or `phase` mode, visit http://YOUR_PI_IP_ADDRESS and click on the report title. 

Here's how your Raspberry Pi webpage should look:

![](https://raw.githubusercontent.com/David00/rpi-power-monitor/master/docs/webdir-sample.png)

