> ### This documentation is for software version 0.2.0 and earlier. [Click here to see this page in the latest docs](https://david00.github.io/rpi-power-monitor/docs/general/create-your-plan.html).

Great, you've decided to get started!  

If you're not planning on installing the power monitor in your main panel, this section isn't as important, but you should still review it so you don't miss any details.  If you intend to monitor your whole home energy situation, you will need to account for all sources of consumption and all sources of production.  Measuring each individual circuit in your panel would be overkill - we can capture all the consumption by simply measuring the main input feed from wherever your power comes from, as long as it's alternating current. Let's outline your specific requirements for energy monitoring by first reviewing mine (for comparison).  

My home's electrical system consists of a 200A main panel and a 100A subpanel. Each one of these panels have two 120V input legs from the local utility, so I needed to measure all 4 of these legs individually to accurately measure my home's total consumption.  Additionally, my solar PV system inverter feeds into my main 200A panel through a 2-pole breaker. I can reasonably expect that my PV system inverter distributes the load fairly evenly over each phase of the 2-pole breaker, so I chose to only monitor one. (The software simply doubles the reading from this sensor).  Therefore, I needed 5 total current transformers (CTs) to measure my total consumption and production.  Here is a diagram of my panels and where I placed the CTs:

![Sample Panel](https://github.com/David00/rpi-power-monitor/blob/docs/_includes/resources/Images/Sample%20Electrical%20Panel%20with%20Solar%20PV%20Input.png?raw=true)

The goal at this step in the process is to identify:
* Which connections you want to monitor
* The diameter of the wire of each connection.  
* The maximum potential current on each connection (breaker rating)

> Note: You should turn the main panel breakers OFF before removing the cover that exposes the wiring.

