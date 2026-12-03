| | |
|---|---|
| **title** | M9OMS eFuse V1.0 |
| **description** | A small standalone eFuse board (Texas Instruments TPS25970L) providing selectable current limit, overvoltage lockout (OVLO) and undervoltage lockout (UVLO) for QRP radios such as the QRP Labs QMX. Designed for use after the M9OMS VLDO V2.1 regulator, or with a USB-C PD supply. |

# M9OMS eFuse V1.0 — Current Limit, Overvoltage and Undervoltage Protection for QRP Radios

The M9OMS eFuse V1.0 is a 34.7 mm × 22.3 mm protection board based on the Texas Instruments TPS25970L eFuse. It provides:

- **Current limit** with three selectable settings (1.47 A, 1.95 A or 2.50 A).
- **Overvoltage lockout (OVLO)** with three selectable settings, matched to the 9 V, 12 V and 13.8 V outputs of the [M9OMS VLDO V2.1](https://github.com/radio-uncensored/qrp-vldo-regulator).
- **Undervoltage lockout (UVLO)** with three selectable settings, which can be left at the lowest setting if not needed.

It adds approximately 13 mV of voltage drop per ampere of load current (measured), so it has little effect on the low dropout performance of the VLDO V2.1.

> **Status: in testing, not yet released.** The board will be released after further tests have been completed. Release news will be posted at [m9oms.com](https://m9oms.com).

---

## Background

The [M9OMS VLDO V2.1](https://github.com/radio-uncensored/qrp-vldo-regulator) is a very low dropout linear regulator for QRP radios. It was designed by M9OMS and tested with the help of CR7BTQ and KC7XE. Its popularity led to questions from users about current limiting.

The QRP Labs QMX manual does not state that a current limit is necessary, except when powering up a new build for the first time. However, some members of the community recommend a current limit to protect the QMX during a fault, or at least to reduce the damage a fault can cause.

The eFuse was designed mainly to provide this overcurrent protection. One design aim was that it must not noticeably affect the low voltage drop and low dropout voltage of the VLDO V2.1. N2VGU identified the Texas Instruments TPS25970L, which has a very low ON resistance (RON, 9.8 mΩ typical), so it adds very little voltage drop.

The OVLO and UVLO settings were chosen to match the three output voltage settings of the VLDO V2.1 (9 V, 12 V and 13.8 V).

The first release is a standalone board. Existing VLDO V2.1 users can add it to their setup, and it can also be used on its own with a USB-C PD supply (see [Applications](#applications)). It may be integrated into a future VLDO revision.

---

## Specifications

All measured values are from one production-representative V1.0 board. See [Oscilloscope Measurements, Part 1](oscilloscope1.md) for the captures and test conditions.

| Parameter | Value | Source |
|---|---|---|
| Device | Texas Instruments TPS25970LRPWR eFuse | — |
| Board size | 34.7 mm × 22.3 mm, 4-layer PCB | — |
| Connections | Solder pads for stranded wire up to 18 AWG: IN +, IN −, OUT +, OUT − | — |
| Input voltage, device rating | 2.7 V to 23 V operating, 28 V absolute maximum | Datasheet |
| Current limit settings (H2) | 1.47 A, 1.95 A, 2.50 A | Calculated; to be measured in a separate document |
| Overcurrent response | Active current limit. In a persistent overload, the power dissipated in the device causes thermal shutdown, which latches the output off until power is cycled. | Datasheet; observed in testing |
| OVLO settings (H3), output turns off at | 9.52 V, 12.33 V, 14.26 V | Measured |
| OVLO settings (H3), output turns on again at | 8.70 V, 11.27 V, 13.00 V | Measured |
| UVLO settings (H4), output turns off at | 6.57 V, 9.91 V, 11.58 V | Measured |
| UVLO settings (H4), output turns on again at | 7.22 V, 10.86 V, 12.71 V | Measured |
| OVLO and UVLO response | Not latched: the output turns on again automatically when VIN returns within the thresholds | Datasheet; measured |
| Voltage drop, VIN to VOUT | Approximately 13 mV per ampere (13.1 mV at 1 A, 26.7 mV at 2 A), measured pad to pad | Measured |
| Continuous current, tested | 2 A at 12 V input for 15 minutes | Measured |
| Output turn-on slew rate | Approximately 0.6 V/ms to 0.7 V/ms | Measured |
| Input current, output on | Approximately 0.45 mA typical (device quiescent current plus threshold dividers) | Calculated |
| Input current, output off (after UVLO) | Approximately 100 µA to 160 µA | Calculated |
| Reverse polarity protection | None. Do not reverse the input connections. | Datasheet (IN absolute minimum −0.3 V) |

After a thermal shutdown, the board restarts quickly once power is cycled. In testing, heat spread from the device into the board's copper planes efficiently, so there was no long cooling wait before restarting.

---

## Jumper settings

Each setting is selected by placing a jumper on header H2, H3 or H4, or by leaving the header open.

> **Note:** the V1.0 silkscreen labels for H2, H3 and H4 show values from before the bill of materials was updated. Use the jumper positions and values in the tables below.

### H2 — current limit

| Jumper position | V1.0 silkscreen label | Current limit (calculated) |
|---|---|---|
| Open | — | 1.47 A |
| Pins 1–2 | 2A | 1.95 A |
| Pins 2–3 | 2.5A | 2.50 A |

### H3 — overvoltage lockout (OVLO)

| Jumper position | V1.0 silkscreen label | Output turns off at (measured) | Output turns on again at (measured) | Matching VLDO V2.1 output |
|---|---|---|---|---|
| Open | — | 9.52 V | 8.70 V | 9 V |
| Pins 1–2 | 12.5 | 12.33 V | 11.27 V | 12 V |
| Pins 2–3 | 14.2 | 14.26 V | 13.00 V | 13.8 V |

### H4 — undervoltage lockout (UVLO)

| Jumper position | V1.0 silkscreen label | Output turns off at (measured) | Output turns on again at (measured) |
|---|---|---|---|
| Open | — | 6.57 V | 7.22 V |
| Pins 1–2 | 10.0 | 9.91 V | 10.86 V |
| Pins 2–3 | 11.5 | 11.58 V | 12.71 V |

**UVLO is optional.** If undervoltage lockout is not needed, leave H4 open (the lowest setting).

---

## Applications

### With the M9OMS VLDO V2.1

Connect the eFuse IN pads to the VLDO V2.1 output, and the eFuse OUT pads to the radio. Set H3 to the OVLO setting that matches the VLDO output voltage (see the H3 table above). OVLO then turns the output off if the regulator output rises above its normal value, for example because of a regulator fault.

### With a USB-C PD supply

The H3 pins 1–2 setting (output turns off at 12.33 V, measured) may also be useful with a 12 V USB-C PD supply.

Some users have reported that a USB-C PD negotiation can occasionally produce a voltage spike above 12.0 V, and that RF interference (RFI) or common-mode currents can affect a PD supply and cause voltage spikes above 12.0 V. The eFuse turns its output off when VIN rises above the OVLO threshold.

Before using it this way, check that the output regulation of your USB-C PD device stays within the measured thresholds. Otherwise, normal variation in the supply voltage could turn the eFuse output off.

---

## Measurements

- [Oscilloscope Measurements, Part 1](oscilloscope1.md): OVLO and UVLO thresholds, output turn-off and turn-on behaviour, preliminary current limit captures and voltage drop.
- The current limit thresholds will be measured more accurately in a separate document.

---

## Acknowledgements

- **N2VGU**, for identifying the Texas Instruments TPS25970L for this design.
- **CR7BTQ** and **KC7XE**, for their help testing the M9OMS VLDO V2.1, which led to this board.

## Availability

The eFuse V1.0 is in testing and not yet available. Release news will be posted at [m9oms.com](https://m9oms.com).
