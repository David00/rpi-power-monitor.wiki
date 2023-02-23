## Introduction

The Raspberry Pi Power Monitor is a combination of custom hardware and software that will allow you to monitor your unique power situation in real time (<0.5 second intervals), including consumption, generation, and net-production. The data are stored to a database and displayed in a Grafana dashboard for monitoring and reporting purposes.

This project is derived from and inspired by the resources located at https://learn.openenergymonitor.org. 


---

## What does it do?

This code accompanies DIY circuitry (see the references above) that supports monitoring of up to 6 current transformers and one AC voltage reading. The individual readings are then used in calculations to provide real data on consumption and generation, including the following key metrics:

* Total home consumption
* Total solar PV generation
* Net home consumption
* Net home generation
* Total current, voltage, power, and power factor values
* Individual current transformer readings

---

## Where can I get it?

I am offering DIY kits, presoldered PCBs, and a variety of current transformers to use with my project. 

Please see https://power-monitor.dalbrecht.tech/ for more information.

---

This Wiki serves to document my project in depth so that others can adapt it to meet their own personal needs.  Throughout the Wiki, there are discussions of electrical theory, optional suggestions, and important requirements that must be followed. Before proposing a quick-start path through this project, a disclaimer is required:



***
#### DISCLAIMER:
This project (indirectly) interfaces with high voltage electrical systems and discusses working in and around a main electrical panel.  I would recommend hiring a licensed electrician to install the CTs on your high voltage lines. Any processes outlined in this project are taken at your own risk and I cannot be held liable for personal injury or property damage.

***

## Quick Start / Setup Guide

## Notice: As of February 2023, a major update is under way!  If you are setting up this project for the first time, you should go with v0.3.0 as it is simpler to setup, provides additional features, and will be much easier to update/upgrade in the future.

See the new setup documentation here for details:

https://david00.github.io/rpi-power-monitor/docs/general/create-your-plan.html

---

If you are looking for documentation for v0.2.0 instead, this Wiki is it. You can reference the steps in the following order to setup v0.2.0 of this project. (The sidebar on this page is for reference only and is in no particular order).

1. [Getting Started](wiki/Getting-Started)
2. [Acquire the Hardware](https://github.com/David00/rpi-power-monitor/wiki/Hardware-1.-Acquiring-the-Components)
3. [Install the Software](https://github.com/David00/rpi-power-monitor/wiki/Software-0.-Installation)
4. [Assemble the PCB](https://github.com/David00/rpi-power-monitor/wiki/Hardware-Assembly)
5. [Set voltage and calibrate](https://github.com/David00/rpi-power-monitor/wiki/Calibrating-for-Accuracy)
7. [Setup Services](https://github.com/David00/rpi-power-monitor/wiki/Software-2.-Running-as-a-Service)
8. [Build your Dashboard](https://github.com/David00/rpi-power-monitor/wiki/Software-3.-Building-your-Dashboard)
9. [Install in Your Panel](https://github.com/David00/rpi-power-monitor/wiki/Final-Installation)

Feel free to jump right in to the Getting Started section linked above. The rest of the Introduction is not vitally important.

![Dashboard](https://raw.githubusercontent.com/David00/rpi-power-monitor/docs/Images/Energy%20Dashboard.png)


## Background

I created this project for several reasons. First and foremost, the current data sources I have access to through my local energy utility company and solar PV inverter is not real time.  I wanted something I could watch in real time and see the effects of turning on various appliances/systems.  I was not impressed by any of the commercially available systems' "bang for the buck", and my searches for DIY projects found unanswered question after unanswered question.

I, too, had questions to ask throughout the project, and I was fortunate to stumble upon the OpenEnergyMonitor forum where I received guidance and support from generous electrical engineers.  What was initially a distant and challenging goal of mine at the beginning of 2020 turned into a seemingly huge undertaking that I didn't quite expect. After months of prototyping, tweaking, and _massive_ amounts of learning, I have something I feel comfortable about sharing.  My forum post is [here](https://community.openenergymonitor.org/t/diy-current-monitor-on-raspberry-pi-my-power-calculation-isnt-accurate-help-please/13266) - and I think it serves as a great snapshot in time of the work that went into this project, along with discussions around the theory, design choices, and problems that came up in the process. 

I hope that by sharing my work you will find the same fascination and inspiration that I did.