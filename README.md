# Altium PCB portfolio

**M.Dharani Teja** · Electronics and Communication Engineering · IIITDM Kurnool

Three two-layer boards exploring voltage monitoring, linear regulation and analog waveform generation. Select a preview to inspect its routing or open the component placement drawing.

[Open the Altium project files, schematics and PCB layouts](https://github.com/Dharaniteja19/Altium-PCB-Designs)

[Download the interactive portfolio](https://github.com/Dharaniteja19/Altium-PCB-Portfolio/raw/refs/heads/main/index.html) and open it in a browser to switch layers and enlarge the boards.

[Battery monitor](#battery-monitor) · [Adjustable DC supply](#adjustable-dc-supply) · [Triangle-wave generator](#triangle-wave-generator)

## Battery monitor

**LM339N** · 136.91 × 79.88 mm · 56 drill locations

Four comparator channels and four LED indicators make battery voltage visible at a glance. Each trimmer provides an adjustment point for a switching threshold.

| Front · copper and legend | Back · mirrored copper |
|:---:|:---:|
| [![Battery monitor front](battery-top.svg)](battery-top.svg) | [![Battery monitor back](battery-bot.svg)](battery-bot.svg) |

[Component placement](battery-assembly.svg) · [Front](battery-top.svg) · [Back](battery-bot.svg)

On the front, follow the indicator connections and the resistor network. Flip the board to see the copper pour and its clearances.

Saved Altium design rule check (07-10-2026, DD-MM-YYYY) · **0 detected, 0 waived**.

## Adjustable DC supply

**LM317KCS** · 52.20 × 20.07 mm · 28 drill locations

A single adjustable regulator with a feedback network, a protection diode and terminal connections. The design combines surface-mount and through-hole footprints.

| Front · copper and legend | Back · mirrored copper |
|:---:|:---:|
| [![Adjustable DC supply front](supply-top.svg)](supply-top.svg) | [![Adjustable DC supply back](supply-bot.svg)](supply-bot.svg) |

[Component placement](supply-assembly.svg) · [Front](supply-top.svg) · [Back](supply-bot.svg)

Compare the surface-mount pads on the front with the through-hole connections on the back. The four holes near the terminal blocks are unplated.

Saved Altium design rule check (11-11-2026, DD-MM-YYYY) · **0 detected, 0 waived**.

## Triangle-wave generator

**LM741** · 75.95 × 52.45 mm · 34 drill locations

An analog waveform generator using a switching stage and an integrator. The switching stage reverses the direction of the voltage ramp at each threshold.

| Front · copper and legend | Back · mirrored copper |
|:---:|:---:|
| [![Triangle-wave generator front](triangle-top.svg)](triangle-top.svg) | [![Triangle-wave generator back](triangle-bot.svg)](triangle-bot.svg) |

[Component placement](triangle-assembly.svg) · [Front](triangle-top.svg) · [Back](triangle-bot.svg)

Look for the two eight-pin op-amp footprints. The return-side copper sits around the routed connections.

Saved Altium design rule check (13-10-2026, DD-MM-YYYY) · **0 detected, 0 waived**.

## Reading the previews

These illustrations use selected layers from Altium exports. Gold indicates pads. Drill locations appear dark. Board dimensions are approximate bounding boxes of the exported profiles. The drawings simplify outlines, pad shapes and layer colors.

These are design studies. The saved rule checks do not establish electrical performance or manufacturing readiness. Original Altium projects and manufacturing data are kept separate from these previews.
