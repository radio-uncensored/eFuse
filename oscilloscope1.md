| | |
|---|---|
| **title** | M9OMS eFuse V1.0 — Oscilloscope Measurements |
| **description** | Oscilloscope captures of the M9OMS eFuse V1.0 (Texas Instruments TPS25970L): overvoltage lockout (OVLO) and undervoltage lockout (UVLO) rising and falling thresholds, output turn-off and turn-on behaviour, preliminary current limit (ILIM) captures and VIN to VOUT voltage drop. |

# M9OMS eFuse V1.0 — Oscilloscope Measurements (Overvoltage Lockout, Undervoltage Lockout, Current Limit and Voltage Drop)

This page presents oscilloscope captures of the M9OMS eFuse V1.0. It covers the overvoltage lockout (OVLO) rising and falling thresholds, the undervoltage lockout (UVLO) falling and rising thresholds, preliminary current limit (ILIM) captures, and the voltage drop from VIN to VOUT at three load currents. Each measured threshold is listed next to the value calculated from the divider resistors and the typical thresholds in the TPS2597 datasheet.

The current limit thresholds are not characterised on this page. They will be measured more accurately in a separate document.

All OVLO and UVLO thresholds on this page were measured with a slowly ramped input voltage. The response to fast input transients will differ and has not yet been characterised.

> All captures were taken on one production-representative V1.0 board, fitted with the production bill of materials (see the [README](README.md)). The OVLO and UVLO resistor values may change in a later revision, based on feedback.

---

## Test setup and conditions

- **Board:** M9OMS eFuse V1.0, one production-representative board, fitted with the production bill of materials (see the [README](README.md)).
- **Device:** Texas Instruments TPS25970LRPWR eFuse.
- **Input:** QJE PS3005 bench power supply. VIN was raised or lowered slowly with the supply's fine control to find each threshold.
- **Load:** low-cost electronic load (make and model not recorded), constant-current (CC) mode. The load current is stated for each capture.
- **Measurement points:** VIN and VOUT pads on the eFuse board.
- **Header settings:** the V1.0 silkscreen labels for H2, H3 and H4 show values from before the bill of materials was updated. This page refers to each setting by its jumper position (open, pins 1–2 or pins 2–3) and its calculated value.
- **Oscilloscope:** Rigol DHO804.
- **Bandwidth limit:** none enabled (full instrument bandwidth).
- **Probes:** 10x passive probes with hook tips and the long probe ground lead. Two probes were connected to the board at the same time, so ground springs could not be used.
- **Channels:** CH1 (yellow) = VOUT. CH2 (blue) = VIN.
- **Coupling:** DC coupling on both channels.
- **Vertical and horizontal scales:** adjusted for each capture to show the event clearly. Read the scale settings shown on each capture.
- **Measurements shown on the captures:** Vmax (CH1) is the oscilloscope's automatic maximum voltage measurement of VOUT. Time intervals are given only where cursors were used. All other times on this page are approximations read from the graticule.

---

## 1. Overvoltage lockout (OVLO)

The TPS25970L turns its output off when VIN rises above the **OVLO rising threshold**. It turns the output on again when VIN falls below the **OVLO falling threshold**. The OVLO setting is selected with header H3.

### Summary of OVLO thresholds

| H3 jumper position | File name prefix | Rising threshold, measured | Rising threshold, calculated (typical) | Falling threshold, measured | Falling threshold, calculated (typical) |
|---|---|---|---|---|---|
| Open | OVLO9 | **9.52 V** | 9.49 V | **8.70 V** | 8.70 V |
| Pins 1–2 | OVLO12 | **12.33 V** | 12.31 V | **11.27 V** | 11.29 V |
| Pins 2–3 | OVLO14 | **14.26 V** | 14.19 V | **13.00 V** | 13.01 V |

The measured rising thresholds are the Vmax (CH1) readings at a load current of 0.1 A. At this current, VOUT is within approximately 2 mV of VIN (see [section 4](#4-voltage-drop-vin-to-vout)). The measured falling thresholds are the Vmax (CH1) readings after the output had turned on again with no load, when VOUT equals VIN. The calculated values use the datasheet typical thresholds of 1.2 V (rising) and 1.1 V (falling). All measured values are within the range calculated from the datasheet minimum and maximum thresholds.

### 1.1 OVLO rising threshold (output turn-off)

- **Load current:** 0.1 A, the typical receive current of the QRP Labs QMX.
- **Method:** VIN was raised slowly with the bench power supply's fine control until the output turned off.
- **Trigger:** CH1, falling edge, at 8.00 V, 11.50 V and 13.00 V respectively.

The datasheet gives a typical overvoltage lockout response time (tOVLO) of 1.2 µs. It also states that the output fall time depends on the RC time constant of the load capacitance and load resistance. The VOUT fall times in these captures therefore show the output discharging into the load, not the response time of the device.

#### OVLO9TRIP0 — rising threshold, H3 open, 0.1 A load

[![OVLO rising threshold capture, H3 open, 0.1 A load, VOUT turns off at 9.52 V](captures/OVLO9TRIP0.png)](captures/OVLO9TRIP0.png)

VOUT turns off at **9.52 V** (Vmax, CH1). VOUT reaches its final level approximately 135 µs after the trigger point. VIN shows brief ringing at the moment of turn-off. VOUT appears clean at this resolution.

#### OVLO12TRIP0 — rising threshold, H3 pins 1–2, 0.1 A load

[![OVLO rising threshold capture, H3 pins 1–2, 0.1 A load, VOUT turns off at 12.33 V](captures/OVLO12TRIP0.png)](captures/OVLO12TRIP0.png)

VOUT turns off at **12.33 V** (Vmax, CH1). VOUT reaches its final level approximately 150 µs after the trigger point. VIN shows brief ringing at the moment of turn-off. VOUT appears clean at this resolution.

#### OVLO14TRIP0 — rising threshold, H3 pins 2–3, 0.1 A load

[![OVLO rising threshold capture, H3 pins 2–3, 0.1 A load, VOUT turns off at 14.26 V](captures/OVLO14TRIP0.png)](captures/OVLO14TRIP0.png)

VOUT turns off at **14.26 V** (Vmax, CH1). VOUT reaches its final level approximately 165 µs after the trigger point.

### 1.2 OVLO falling threshold (output turn-on)

- **Load current:** 0 A. While the output is off, the load draws no current, so the output turns on again without load.
- **Method:** VIN was lowered slowly with the bench power supply's fine control until the output turned on again.
- **Trigger:** CH1, rising edge, at 1.00 V.

The output rising slew rate is set by the capacitor on the dVdt pin (C9, 4.7 nF). Datasheet Equation 4 gives a calculated slew rate of approximately 0.70 V/ms with this capacitor. In these captures, VOUT rises at approximately 0.6 V/ms to 0.7 V/ms. Before turn-on, VOUT sits at approximately 0.5 V with no load connected.

#### OVLO9RECOVER0 — falling threshold, H3 open, no load

[![OVLO falling threshold capture, H3 open, no load, VOUT turns on again at 8.70 V](captures/OVLO9RECOVER0.png)](captures/OVLO9RECOVER0.png)

The output turns on again at **8.70 V** (Vmax, CH1). VOUT rises to VIN in approximately 13 ms.

#### OVLO12RECOVER0 — falling threshold, H3 pins 1–2, no load

[![OVLO falling threshold capture, H3 pins 1–2, no load, VOUT turns on again at 11.27 V](captures/OVLO12RECOVER0.png)](captures/OVLO12RECOVER0.png)

The output turns on again at **11.27 V** (Vmax, CH1). VOUT is still rising at the right-hand edge of the capture. At the measured slope, VOUT reaches VIN in approximately 16 ms.

#### OVLO12RECOVERDIST0 — falling threshold, H3 pins 1–2, no load, with a disturbance on VIN

[![OVLO falling threshold capture, H3 pins 1–2, no load, showing ringing on VIN and VOUT shortly after turn-on](captures/OVLO12RECOVERDIST0.png)](captures/OVLO12RECOVERDIST0.png)

A repeat of the capture above. The output turns on again at **11.24 V** (Vmax, CH1). Approximately 0.4 ms after the trigger point, VIN shows a burst of ringing, and a smaller disturbance appears on VOUT at the same time. The source of this ringing has not been identified. It will be captured again with a different bench power supply, to determine whether an improved power supply eliminates it.

#### OVLO14RECOVER0 — falling threshold, H3 pins 2–3, no load

[![OVLO falling threshold capture, H3 pins 2–3, no load, VOUT turns on again at 13.00 V](captures/OVLO14RECOVER0.png)](captures/OVLO14RECOVER0.png)

The output turns on again at **13.00 V** (Vmax, CH1). VOUT rises to VIN in approximately 18 ms.

---

## 2. Undervoltage lockout (UVLO)

The TPS25970L turns its output off when VIN falls below the **UVLO falling threshold**. It turns the output on again when VIN rises above the **UVLO rising threshold**. The UVLO setting is selected with header H4.

### Summary of UVLO thresholds

| H4 jumper position | File name prefix | Falling threshold, measured (0.1 A) | Falling threshold, measured (1.0 A) | Falling threshold, calculated (typical) | Rising threshold, measured | Rising threshold, calculated (typical) |
|---|---|---|---|---|---|---|
| Open | UVLO9 | **6.57 V** | **6.59 V** | 6.60 V | **7.22 V** | 7.20 V |
| Pins 1–2 | UVLO12 | **9.91 V** | **9.91 V** | 9.93 V | **10.86 V** | 10.84 V |
| Pins 2–3 | UVLO14 | **11.58 V** | not captured | 11.60 V | **12.71 V** | 12.65 V |

The measured falling thresholds are the Vmax (CH1) readings at the stated load current. At 1.0 A, VOUT is approximately 13 mV below VIN (see [section 4](#4-voltage-drop-vin-to-vout)). The measured rising thresholds are the Vmax (CH1) readings after the output had turned on again with no load. The calculated values use the datasheet typical thresholds of 1.1 V (falling) and 1.2 V (rising). All measured values are within the range calculated from the datasheet minimum and maximum thresholds.

### 2.1 UVLO falling threshold (output turn-off)

- **Load current:** 0.1 A and 1.0 A, to find whether the load current affects how quickly VOUT falls.
- **Method:** VIN was lowered slowly with the bench power supply's fine control until the output turned off.
- **Trigger:** CH1, falling edge, at 6.00 V, 9.00 V and 11.00 V respectively.

VOUT falls faster at 1.0 A than at 0.1 A: approximately 35 µs to 40 µs compared with approximately 120 µs to 155 µs. This matches the datasheet, which states that the output fall time depends on the RC time constant of the load capacitance and load resistance. A higher load current discharges the output capacitance faster.

At 1.0 A, VIN shows large ringing at the moment of turn-off. The datasheet (section 8.4.1) states that when the device interrupts current flow, the input inductance generates a positive voltage spike on the input. The captures with CH1 only show VOUT without the VIN trace, and VOUT appears clean at this resolution. The ringing amplitude may also depend on the bench power supply, so these captures will be repeated with a different supply.

#### UVLO9TRIP0.10 — falling threshold, H4 open, 0.1 A load

[![UVLO falling threshold capture, H4 open, 0.1 A load, VOUT turns off at 6.57 V](captures/UVLO9TRIP0.10.png)](captures/UVLO9TRIP0.10.png)

VOUT turns off at **6.57 V** (Vmax, CH1). VOUT reaches its final level approximately 120 µs after the trigger point. VIN shows brief ringing at the moment of turn-off. VOUT appears clean at this resolution.

#### UVLO9TRIP1.00 — falling threshold, H4 open, 1.0 A load

[![UVLO falling threshold capture, H4 open, 1.0 A load, VOUT turns off at 6.59 V, with ringing on VIN](captures/UVLO9TRIP1.00.png)](captures/UVLO9TRIP1.00.png)

VOUT turns off at **6.59 V** (Vmax, CH1). VOUT reaches its final level approximately 35 µs after the trigger point. At turn-off, VIN rings with a peak of approximately 10 V. This is below the 28 V absolute maximum rating of the IN pin.

#### UVLO9TRIP1.0A0 — falling threshold, H4 open, 1.0 A load, CH1 only

[![UVLO falling threshold capture, H4 open, 1.0 A load, VOUT only](captures/UVLO9TRIP1.0A0.png)](captures/UVLO9TRIP1.0A0.png)

The same event as the capture above, with CH1 (VOUT) only. VOUT appears clean at this resolution, demonstrating that the positive voltage spike on the input did not appear at the output during turn-off.

#### UVLO12TRIP0.10 — falling threshold, H4 pins 1–2, 0.1 A load

[![UVLO falling threshold capture, H4 pins 1–2, 0.1 A load, VOUT turns off at 9.91 V](captures/UVLO12TRIP0.10.png)](captures/UVLO12TRIP0.10.png)

VOUT turns off at **9.91 V** (Vmax, CH1). VOUT reaches its final level approximately 145 µs after the trigger point. VIN shows brief ringing at the moment of turn-off. VOUT appears clean at this resolution.

#### UVLO12TRIP1.00 — falling threshold, H4 pins 1–2, 1.0 A load

[![UVLO falling threshold capture, H4 pins 1–2, 1.0 A load, VOUT turns off at 9.91 V, with ringing on VIN](captures/UVLO12TRIP1.00.png)](captures/UVLO12TRIP1.00.png)

VOUT turns off at **9.91 V** (Vmax, CH1). VOUT reaches its final level approximately 40 µs after the trigger point. At turn-off, VIN rings with a peak of approximately 12.7 V.

#### UVLO12TRIP1.0A0 — falling threshold, H4 pins 1–2, 1.0 A load, CH1 only

[![UVLO falling threshold capture, H4 pins 1–2, 1.0 A load, VOUT only](captures/UVLO12TRIP1.0A0.png)](captures/UVLO12TRIP1.0A0.png)

The same event as the capture above, with CH1 (VOUT) only. VOUT appears clean at this resolution, again demonstrating that the positive voltage spike on the input did not appear at the output during turn-off.

#### UVLO14TRIP0 — falling threshold, H4 pins 2–3, 0.1 A load

[![UVLO falling threshold capture, H4 pins 2–3, 0.1 A load, VOUT turns off at 11.58 V](captures/UVLO14TRIP0.png)](captures/UVLO14TRIP0.png)

VOUT turns off at **11.58 V** (Vmax, CH1). VOUT reaches its final level approximately 155 µs after the trigger point. VIN shows brief ringing at the moment of turn-off. VOUT appears clean at this resolution.

### 2.2 UVLO rising threshold (output turn-on)

- **Load current:** 0 A. While the output is off, the load draws no current, so the output turns on again without load.
- **Method:** VIN was raised slowly with the bench power supply's fine control until the output turned on again.
- **Trigger:** CH1, rising edge, at 1.00 V.

As in section 1.2, VOUT rises at approximately 0.6 V/ms to 0.7 V/ms, set by the dVdt capacitor (C9, 4.7 nF). Before turn-on, VOUT sits at approximately 0.5 V with no load connected.

#### UVLO9RECOVER0 — rising threshold, H4 open, no load

[![UVLO rising threshold capture, H4 open, no load, VOUT turns on again at 7.22 V](captures/UVLO9RECOVER0.png)](captures/UVLO9RECOVER0.png)

The output turns on again at **7.22 V** (Vmax, CH1). VOUT rises to VIN in approximately 12 ms.

#### UVLO12RECOVER0 — rising threshold, H4 pins 1–2, no load

[![UVLO rising threshold capture, H4 pins 1–2, no load, VOUT turns on again at 10.86 V](captures/UVLO12RECOVER0.png)](captures/UVLO12RECOVER0.png)

The output turns on again at **10.86 V** (Vmax, CH1). VOUT is still rising at the right-hand edge of the capture. At the measured slope, VOUT reaches VIN in approximately 16 ms.

#### UVLO14RECOVER0 — rising threshold, H4 pins 2–3, no load

[![UVLO rising threshold capture, H4 pins 2–3, no load, VOUT turns on again at 12.71 V](captures/UVLO14RECOVER0.png)](captures/UVLO14RECOVER0.png)

The output turns on again at **12.71 V** (Vmax, CH1). VOUT rises to VIN in approximately 19 ms.

---

## 3. Current limit (ILIM) — preliminary

These captures show the eFuse output response when the load current is set above the current limit (ILIM). They do not measure the current limit thresholds. The electronic load's current setting accuracy has not been verified, so **the current limit thresholds will be measured more accurately in a separate document.**

- **VIN:** 12 V.
- **Load current:** set 0.1 A above the nominal current limit (captures with "A" in the file name) or 0.5 A above it (captures with "B" in the file name). The calculated current limit is from datasheet Equation 7 and the fitted ILM resistors.
- **Trigger:** CH1, falling edge, at 11.00 V.
- **Captures:** for each condition, one capture shows CH1 and CH2, one shows CH1 only, and one shows CH1 with cursors.

### Summary of ILIM captures

| H2 jumper position | Nominal current limit | Calculated current limit | Load current | VOUT fall time, measured with cursors | VOUT final level (cursor BY) |
|---|---|---|---|---|---|
| Open | 1.5 A | 1.47 A | 1.6 A | 1.985 ms | 625 mV |
| Open | 1.5 A | 1.47 A | 2.0 A | 1.6 ms | 625 mV |
| Pins 1–2 | 2.0 A | 1.95 A | 2.5 A | 1.675 ms | 750 mV |
| Pins 2–3 | 2.5 A | 2.50 A | 3.0 A | 1.54 ms | 906.2 mV |

The fall time is the cursor interval ΔX, from the start of the VOUT fall (cursor AX, 11.78 V) to the point where VOUT reaches its final level (cursor BX). With the load still drawing current, VOUT settles at approximately 0.6 V to 0.9 V rather than 0 V. This interval is not the overcurrent blanking interval (tITIMER) or the current limit response time (tLIM) given in the datasheet. The start of the overload is not shown on these captures, so those times cannot be measured from them.

### 3.1 H2 open (nominal current limit 1.5 A)

#### ILIM12V1.5A0 — load current 1.6 A, CH1 and CH2

[![Current limit capture, 1.5 A nominal setting, 1.6 A load, VOUT and VIN](captures/ILIM12V1.5A0.png)](captures/ILIM12V1.5A0.png)

#### ILIM12V1.5ACURSOR0 — load current 1.6 A, CH1 with cursors

[![Current limit capture, 1.5 A nominal setting, 1.6 A load, VOUT with cursors, fall time 1.985 ms](captures/ILIM12V1.5ACURSOR0.png)](captures/ILIM12V1.5ACURSOR0.png)

VOUT falls from 11.78 V to 625 mV in **1.985 ms** (cursor ΔX).

#### ILIM12V1.5B0 — load current 2.0 A, CH1 and CH2

[![Current limit capture, 1.5 A nominal setting, 2.0 A load, VOUT and VIN](captures/ILIM12V1.5B0.png)](captures/ILIM12V1.5B0.png)

#### ILIM12V1.5B1 — load current 2.0 A, CH1 only

[![Current limit capture, 1.5 A nominal setting, 2.0 A load, VOUT only](captures/ILIM12V1.5B1.png)](captures/ILIM12V1.5B1.png)

#### ILIM12V1.5BCURSOR0 — load current 2.0 A, CH1 with cursors

[![Current limit capture, 1.5 A nominal setting, 2.0 A load, VOUT with cursors, fall time 1.6 ms](captures/ILIM12V1.5BCURSOR0.png)](captures/ILIM12V1.5BCURSOR0.png)

VOUT falls from 11.78 V to 625 mV in **1.6 ms** (cursor ΔX).

### 3.2 H2 pins 1–2 (nominal current limit 2.0 A)

#### ILIM12V2.0B0 — load current 2.5 A, CH1 and CH2

[![Current limit capture, 2.0 A nominal setting, 2.5 A load, VOUT and VIN, with noise on VIN](captures/ILIM12V2.0B0.png)](captures/ILIM12V2.0B0.png)

VIN shows noise while VOUT falls. The noise amplitude reduces once VOUT reaches its final level.

#### ILIM12V2.0B1 — load current 2.5 A, CH1 only

[![Current limit capture, 2.0 A nominal setting, 2.5 A load, VOUT only](captures/ILIM12V2.0B1.png)](captures/ILIM12V2.0B1.png)

#### ILIM12V2.0BCURSOR0 — load current 2.5 A, CH1 with cursors

[![Current limit capture, 2.0 A nominal setting, 2.5 A load, VOUT with cursors, fall time 1.675 ms](captures/ILIM12V2.0BCURSOR0.png)](captures/ILIM12V2.0BCURSOR0.png)

VOUT falls from 11.78 V to 750 mV in **1.675 ms** (cursor ΔX).

### 3.3 H2 pins 2–3 (nominal current limit 2.5 A)

#### ILIM12V2.5B0 — load current 3.0 A, CH1 and CH2

[![Current limit capture, 2.5 A nominal setting, 3.0 A load, VOUT and VIN, with noise on VIN](captures/ILIM12V2.5B0.png)](captures/ILIM12V2.5B0.png)

VIN shows noise throughout the capture. Its amplitude is larger than at the 1.5 A and 2.0 A nominal settings.

#### ILIM12V2.5B1 — load current 3.0 A, CH1 only

[![Current limit capture, 2.5 A nominal setting, 3.0 A load, VOUT only](captures/ILIM12V2.5B1.png)](captures/ILIM12V2.5B1.png)

With the VIN trace removed, VOUT also shows more trace noise at this setting than at the 1.5 A nominal setting.

#### ILIM12V2.5B2 — load current 3.0 A, CH1 with cursors

[![Current limit capture, 2.5 A nominal setting, 3.0 A load, VOUT with cursors, fall time 1.54 ms](captures/ILIM12V2.5B2.png)](captures/ILIM12V2.5B2.png)

VOUT falls from 11.78 V to 906.2 mV in **1.54 ms** (cursor ΔX).

---

## 4. Voltage drop (VIN to VOUT)

The voltage drop across the eFuse was measured with the oscilloscope math function M1 = CH2 − CH1 (VIN − VOUT), using the average value of M1 (Vavg). VIN was 12 V.

| Load current | Vavg (M1), measured | Voltage drop with the 0 A reading subtracted |
|---|---|---|
| 0 A | 3.6 mV | 0 mV (reference) |
| 1 A | 16.7 mV | 13.1 mV |
| 2 A | 30.3 mV | 26.7 mV |

At 0 A no current flows, so the 3.6 mV reading is a measurement offset between the two channels. With this offset subtracted, the voltage drop is approximately 13 mV per ampere (calculated). This figure is measured pad to pad, so it includes the board copper as well as the device. The datasheet ON resistance (RON) of the TPS25970 is 9.8 mΩ typical and 18.3 mΩ maximum, at VIN from 4 V to 23 V, IOUT = 3 A and TJ = 25 °C.

#### VDROP0A0 — no load

[![Voltage drop capture, no load, M1 average 3.6 mV](captures/VDROP0A0.png)](captures/VDROP0A0.png)

Vavg (M1) = **3.6 mV**.

#### VDROP1A0 — 1 A load

[![Voltage drop capture, 1 A load, M1 average 16.666 mV](captures/VDROP1A0.png)](captures/VDROP1A0.png)

Vavg (M1) = **16.666 mV**.

#### VDROP2A0 — 2 A load

[![Voltage drop capture, 2 A load, M1 average 30.266 mV, with noise on VIN](captures/VDROP2A0.png)](captures/VDROP2A0.png)

Vavg (M1) = **30.266 mV**. VIN shows noise at this load current, and the M1 trace shows more variation than at 0 A and 1 A.

---

## Observations

- **OVLO and UVLO thresholds:** all measured thresholds are within 0.07 V of the calculated typical values, and within the range calculated from the datasheet minimum and maximum thresholds.
- **Effect of load current on turn-off:** load current does not measurably change the UVLO falling threshold (6.57 V at 0.1 A and 6.59 V at 1.0 A; 9.91 V at both currents). It does change how quickly VOUT falls after turn-off: approximately 35 µs to 40 µs at 1.0 A compared with approximately 120 µs to 155 µs at 0.1 A. This is consistent with the datasheet statement that fall time depends on the load capacitance and load resistance.
- **Output turn-on:** VOUT rises at approximately 0.6 V/ms to 0.7 V/ms after every OVLO and UVLO turn-on. The value calculated from datasheet Equation 4 is 0.70 V/ms.
- **Ringing and noise on VIN:** VIN shows ringing at turn-off, which is largest at 1.0 A load, though ringing does not appear on VOUT in the vast majority of captures. It also shows noise during current limit and at 2 A steady load. The noise is likely due to a low-cost bench power supply. Ringing (likely worsened by the power supply) has not yet been fully investigated.
- **Current limit:** VOUT falls to approximately 0.6 V to 0.9 V in approximately 1.5 ms to 2.0 ms (measured with cursors) when the load current is set above the nominal current limit. The thresholds will be characterised in a separate document.

## Measurement limitations

- **Single board:** all captures were taken on one production-representative V1.0 board. Results from other boards may differ within component tolerances.
- **Threshold readings:** the measured thresholds are Vmax (CH1) readings. Vmax includes trace noise, so each reading is approximate. The step size of the bench power supply's fine control was not recorded.
- **Bench power supply:** the QJE PS3005 output shows ringing in several captures. **Captures with visible ringing on VIN will be repeated with a different bench power supply**, to find whether the ringing comes from the supply or from the eFuse. Increased noise at higher currents is a known characteristic of this power supply - repeating a few additional measurements will help to confirm this power supply as the source.
- **Electronic load:** the low-cost electronic load's current setting accuracy has not been verified. This is why the current limit thresholds will be measured again in a separate document. In the OVLO and UVLO captures, the load did not visibly affect the VOUT trace at the vertical scales used.
- **Probe grounding:** the long probe ground lead adds inductance to the measurement, which can add ringing to fast edges.
- **Approximate times:** apart from the ILIM cursor measurements, all times on this page are approximations read from the graticule. The point at which VOUT "reaches its final level" is a visual judgement.
- **Voltage drop:** the voltage drop readings are a few millivolts on channels set to 2 V/div, and include a 3.6 mV offset between the channels. They are approximate. The 2 A reading is also affected by noise on VIN.
- **Bandwidth:** no bandwidth limit was enabled, so the traces include noise across the full instrument bandwidth.
- **Input edge rate:** the OVLO and UVLO thresholds were measured with a slowly ramped VIN. Results with fast input transients will differ; these require separate testing.

## References

- Texas Instruments, *TPS2597xx 2.7V–23V, 7A, 9.8mΩ eFuse With Accurate Current Monitor and Transient Overcurrent Blanking*, datasheet SLVSGG5D, revised May 2025: [ti.com/lit/ds/symlink/tps2597.pdf](https://www.ti.com/lit/ds/symlink/tps2597.pdf)
- [README](README.md): board overview and design notes.
