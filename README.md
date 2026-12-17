| | |
|---|---|
| **title** | M9OMS eFuse V1.0 |
| **description** | A small standalone eFuse board (Texas Instruments TPS25970L) providing selectable current limit, overvoltage lockout (OVLO) and undervoltage lockout (UVLO) for QRP radios such as the QRP Labs QMX. Designed for use after a regulator such as the M9OMS VLDO V2.1. |

# M9OMS eFuse V1.0 — Current Limit, Overvoltage and Undervoltage Protection for QRP Radios

The M9OMS eFuse V1.0 is a 34.7 mm × 22.3 mm protection board based on the Texas Instruments TPS25970L eFuse. It provides a selectable current limit (1.47 A, 1.95 A or 2.50 A), overvoltage lockout (OVLO) and undervoltage lockout (UVLO). The OVLO and UVLO settings match the 9 V, 12 V and 13.8 V outputs of the [M9OMS VLDO V2.1](https://github.com/radio-uncensored/qrp-vldo-regulator). Measured voltage drop is approximately 13 mV per ampere.

> **Status: in testing, not released.** Release will be announced on Groups.io and [m9oms.com](https://m9oms.com).

---

## Background

The [M9OMS VLDO V2.1](https://github.com/radio-uncensored/qrp-vldo-regulator) is a very low dropout linear regulator for QRP radios. Users of the VLDO V2.1 asked for current limiting. The QRP Labs QMX manual does not state that a current limit is necessary, except when powering up a new build for the first time, but some members of the community requested one to protect the QMX during a fault, or to reduce the damage a fault can cause.

The eFuse was designed mainly to provide this overcurrent protection without noticeably affecting the voltage drop and dropout voltage of the VLDO V2.1. Don, N2VGU, identified the TPS25970L, which has an ON resistance of 9.8 mΩ typical.

The first release will be a standalone board, so existing VLDO V2.1 users can add it. It may be integrated into a future VLDO V3.

---

## Specifications

Measured values are from one production-representative V1.0 board. See [Oscilloscope Measurements, Part 1](oscilloscope1.md) for captures and test conditions.

| Parameter | Value | Source |
|---|---|---|
| Device | Texas Instruments TPS25970LRPWR eFuse | — |
| Board size | 34.7 mm × 22.3 mm, 4-layer PCB | — |
| Connections | Solder pads for stranded wire up to 18 AWG: IN +, IN −, OUT +, OUT − | — |
| Input voltage, device rating | 2.7 V to 23 V operating, 28 V absolute maximum | Datasheet |
| Current limit settings (H2) | 1.47 A, 1.95 A, 2.50 A | Calculated; to be measured |
| Overcurrent response | Active current limit. In a persistent overload, the power dissipated in the device causes thermal shutdown, which latches the output off until power is cycled. | Datasheet; observed in testing |
| OVLO settings (H3), output turns off at | 9.52 V, 12.33 V, 14.26 V | Measured |
| OVLO settings (H3), output turns on again at | 8.70 V, 11.27 V, 13.00 V | Measured |
| UVLO settings (H4), output turns off at | 6.57 V, 9.91 V, 11.58 V | Measured |
| UVLO settings (H4), output turns on again at | 7.22 V, 10.86 V, 12.71 V | Measured |
| OVLO and UVLO response | Not latched: the output turns on again automatically when VIN returns within the thresholds | Datasheet; measured |
| Voltage drop, VIN to VOUT | Approximately 13 mV per ampere (13.1 mV at 1 A, 26.7 mV at 2 A), measured pad to pad | Measured |
| Continuous current, tested | 2 A at 12 V input for 15 minutes | Measured |
| Output turn-on slew rate | Approximately 0.6 V/ms to 0.7 V/ms | Measured |
| Input current, output on | Approximately 0.45 mA typical | Calculated |
| Input current, output off (after UVLO) | Approximately 100 µA to 160 µA | Calculated |
| Reverse polarity protection | None. Do not reverse the input connections. | Datasheet (IN absolute minimum −0.3 V) |

OVLO and UVLO thresholds were measured with a slowly ramped input voltage. The response to fast input transients has not yet been characterised.

After a thermal shutdown, the board restarts soon after power is cycled; long cooling periods were not needed during testing.

---

## Jumper settings

Each setting is selected with a jumper on H2, H3 or H4, or by leaving the header open.

> **Note:** the V1.0 silkscreen labels for H2, H3 and H4 show values from before the bill of materials was updated. Use the tables below.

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

UVLO is optional. If it is not needed, leave H4 open (the lowest setting).

---

## Use with the M9OMS VLDO V2.1

Connect the eFuse IN pads to the VLDO V2.1 output and the eFuse OUT pads to the radio. Set H3 to the OVLO setting that matches the VLDO output voltage. OVLO then turns the output off if the regulator output rises above its set point.

---

## Important: USB-C PD supplies

The eFuse has primarily been designed to complement the VLDO V2.1. Regardless, it was tested with USB-C PD at 12 V - due to the popularity of this method of powering the QMX. Preliminary bench tests show that USB-C PD power banks cannot be treated as a reliable supply for a QMX with this eFuse prototype. In one test, QMX start-up with a USB-C PD supply caused a voltage overshoot, damaging the eFuse.

### QMX start-up with a USB-C PD supply:

- **Conditions:** USB-C PD power bank at 12 V. Load: QMX at start-up. H3 pins 1–2 (OVLO 12.33 V), H4 pins 1–2 (UVLO 9.91 V), H2 open (current limit 1.47 A). Oscilloscope and probes as in [Part 1](oscilloscope1.md#test-setup-and-conditions): CH1 (yellow) = VOUT, CH2 (blue) = VIN, 2 V/div, 1 µs/div, trigger CH1 rising at 12.20 V.
- **Result:** the eFuse failed short, with a resistance of approximately 3.5 Ω between IN and OUT.
- **Capture:** the image below is a frame from a video recording of the oscilloscope screen.

[![QMX start-up on a USB-C PD supply: VIN and VOUT fall from 12 V to approximately 1 V, then spike above 14 V; eFuse damaged](captures/PDQMXSTART_PHOTO0.png)](captures/PDQMXSTART_PHOTO0.png)

Observations (approximate, read from the graticule):

- VIN and VOUT fall together from 12 V to approximately 1–3 V in under 1 µs.
- VIN then rises above the top of the screen. VOUT also exceeds the top of the screen: the Vmax (CH1) reading of 14.062 V is limited by the vertical scale, so the actual peaks of VIN and VOUT are not known.
- The VIN fall rate is approximately 14 V/µs to 16 V/µs. The datasheet absolute maximum input voltage falling slew rate (SR_IN(F)) is 10 V/µs.

The cause of the failure is under investigation.

**UPDATE 17/12/26:** The QFN package was removed from the PCB, confirming a short in the TPS25970L. The PCB and other components had not failed. The overshoot likely exceeded the component's AML.

### Load release on USB-C PD power banks

- **Test conditions:** two different USB-C power banks, a USB-C PD trigger cable set to 12 V, OVLO set to H3 pins 1–2 (12.33 V), and an electronic load.
- **Result:** on every load release > 900 mA, the supply voltage overshot and OVLO turned the output off. OVLO responded in under 1 µs, but the recorded Vmax was consistently above 13 V.
- **With a capacitor added** at the output of the trigger cable, the overshoot reduced to approximately 12.6 V.
- The electronic load itself may introduce a transient on load release, though this did not trip OVLO when using a bench power supply.

### Summary

USB-C PD power banks did not perform as well as the bench power supply in this test. The load-release captures and capacitor values have not been published because these were preliminary bench tests.

Whether to modify the eFuse to mitigate the behaviour of USB-C charging devices is under consideration - the prototype has been designed around the VLDO V2.1, which has good regulation.

---


## Measurements so far

- [Oscilloscope Measurements, Part 1](oscilloscope1.md): OVLO and UVLO thresholds (slowly ramped input), output turn-off and turn-on, preliminary current limit captures and voltage drop.
- USB-C PD power bank load-release tests: preliminary, not published (see [Important: USB-C PD supplies](#important-usb-c-pd-supplies)).
- QMX start-up on a USB-C PD supply: eFuse damaged; one video frame of the oscilloscope screen published above.

## Future work

- Measure the current limit thresholds accurately (separate document).
- Characterise OVLO and UVLO response to fast input transients.
- Repeat the captures that show ringing on VIN with a different bench power supply.
- Update the H2, H3 and H4 silkscreen labels.
- Investigate the cause of the eFuse failure at QMX start-up on a USB-C PD supply.
- Decide whether to modify the board to accommodate USB-C PD - this may require a dedicated board to mitigate loose regulation.

---

## Acknowledgements

- **N2VGU**, for identifying the Texas Instruments TPS25970L for this design.
