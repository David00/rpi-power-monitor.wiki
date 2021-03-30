(This page will continue to receive updates as I identify common issues and questions that come up)

## FAQ

1. [Does it matter which direction the current transformer is installed over a wire?](#does-it-matter-which-direction-the-current-transformer-is-installed-over-a-wire)

1. [My CT is installed over a wire, but I'm not seeing any data. Why?](#my-ct-is-installed-over-a-wire-but-im-not-seeing-any-data-why)

1. [Can this project monitor DC power (batteries and solar panels)?](#can-this-project-monitor-dc-power-batteries-and-solar-panels)



<br>


### Does it matter which direction the current transformer is installed over a wire?

Yes. Some CTs have an arrow stamped or marked on the clamp itself. This arrow is supposed to indicate the direction that current flows from the CT's perspective. However, if you wired the CT to the board yourself, it's possible that the connection was made backwards, so the arrow marking on the CT would be meaningless in this case.

All CT readings for Watts and Current should be positive^ when displayed in "[terminal](https://github.com/David00/rpi-power-monitor/wiki/Software-1.-Post-Installation-Setup#terminal-mode)" mode.

_^ Exception:  If your monitoring implementation has any source of production and you also export power into the grid, it is expected that your mains occasionally report negative readings during times of net production. In this case, the CT should show a positive reading at times of net-consumption and a negative reading at times of net-production._

---

### My CT is installed over a wire, but I'm not seeing any data. Why?

The most likely reason is that you have the CT installed over a _cable_ that has multiple conductors inside. The CT only works when installed over a single conductor. In a standard 120V US electrical system, this would be the black or red "hot" wire.

Power strips and extension cables usually have 3 conductors inside them. To directly measure an extension cable/power strip, you'll need to place the CT over the hot wire only. This may require some cable modification - do so at your own risk, and NEVER work on anything energized!


---

### Can this project monitor DC power (batteries and solar panels)?

The project as currently published is only for AC power monitoring.  (DC support _might_ be coming in the future).

---

## Troubleshooting Common Problems

TBD