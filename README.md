# SafeStep: 3D-Printed Smart Blind Cane

![SafeStep title image](images/SafeStepTitleImage.png)
![SafeStep folded image](images/SafeStepFoldedImage.jpeg)

SafeStep is a battery-powered handle for a folding blind cane. It houses a camera, an ultrasonic sensor, a single-board computer and a vibration motor, and it takes the place of the cane's original handle while still letting the cane fold.

The ultrasonic sensor points forward and upward to detect obstacles in front of the user, including head-height hazards such as branches and signs. The camera points forward and down at the walking path, and was originally used to detect stairs and curbs. When a hazard is detected, the vibration motor in the handle alerts the user. A rechargeable 21700 battery powers the device and charges over USB-C.

SafeStep was a senior design project at Temple University and won 1st place in the Fall 2026 competition.

This repository contains the hardware only. No software is included.

> [!WARNING]
> This project is a flawed prototype and is no longer being developed. It is not a tested or certified mobility aid and should not be relied on as one. Read the "Limitations and Shortcomings" section inside of the [assembly guide](Assembly_Guide.pdf) before building.

## What's in this repository
- [Assembly_Guide.pdf](Assembly_Guide.pdf) contains the parts list, print settings, heat-set insert and bolt locations, assembly instructions, wiring, pin connections and known limitations.
- STEP/ contains the STEP files for the 8 parts, and an additional STEP file for the full assembly in 1 file.
- STL/ contains the STL files for the 8 parts.

## License
Created by Nathan Pervin. The hardware design files and assembly guide are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See [`LICENSE`](LICENSE).
