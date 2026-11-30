# Sensor Interface and PWM Board Study

An Altium schematic reconstruction of a four-channel sensor interface and dual PWM load driver based on a board by Cao Van Kien.

## How It Works

```text
Four sensor inputs → LMV324M stages → OC1–OC4
External PWM signals → LM358 stages → MOSFET load outputs
24 V input → LM2576 stage → downstream supply
```

Each sensor channel conditions an analog signal for an external controller or acquisition device. External PWM commands drive the MOSFET load stages. The reconstructed schematic does not identify the external controller or its algorithm.

### Functional Blocks

- Sensor interface — four matching channels around LMV324M op-amps, with `OC1` through `OC4` outputs.
- Power — 24 V input, LM2576 switching stage and AMS1117 regulator.
- Load control — two PWM inputs, LM358 stages and two AUIRF3205Z MOSFETs.

## Design Files

```text
.
├── README.md
└── schematic/       Reconstructed Altium schematic
```

## Schematic

- [sch_Kien_Tong.SchDoc](schematic/sch_Kien_Tong.SchDoc)

## Schematic Overview

![Reconstructed schematic overview](schematic/P_1.png)

## Board Photo

![Assembled board](schematic/board-photo.jpg)

## Attribution

Original board design by Cao Van Kien. My contribution is board inspection and schematic reconstruction in Altium Designer. The project contains the reconstructed schematic and a photo of the physical board.
