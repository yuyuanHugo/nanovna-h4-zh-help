# NanoVNA-H4 Chinese firmware · Help

Your NanoVNA-H4 is running the **Chinese edition of DipStick** (DT-1.16-zh).
Chinese help: [README.md](README.md)

The device's help page only shows a QR code and link to this repository (the ? beside every title opens it). The full manual up to
date is the [DipStick User Manual (PDF)](https://github.com/HamRadioDude/NanoVNA-DipStick/blob/main/doc/DipStick-User-Manual.pdf).

---

## Controls

- **Jog**: roll to move / change a value; push to open; push and hold to go back
- **Left / right keys** (up / down on the jog): move the selection; hold to keep going
- **Touch**: tap list rows and the bottom keys; tap the `?` beside a title to open this help page
- **Soft keys** at the bottom change per screen; the last one is usually MENU or BACK

## Main menu

| Item | What it does |
|---|---|
| **Antenna Check** | Big SWR at your target, rating + five squares, best SWR and where it is, 2:1 width, band-edge SWR, and a shorten / lengthen hint |
| **Multi-band Scan** | Sweeps every band of a group and shows the best SWR in each |
| **Tune Mode** | One frequency, live: SWR, impedance, series L or C — for adjusting a tuner, a whip or a matching network |
| **SWR Chart** | SWR across the band with a marker; also Smith chart and R + jX chart |
| **Cable Check** | Coax length, loss and far-end state (open / short) for a chosen cable type |
| **Saved Results** | Readings you saved in Antenna Check; lay one over a live sweep to compare |
| **Calibrate** | OPEN → SHORT → LOAD calibration on PORT 1 |
| **Advanced** | Smith chart, R + jX chart and Coax Test |
| **Settings** | Theme, brightness, screen orientation, touch calibration, reference impedance, ITU region, firmware update |

## Calibration (do this first)

1. Main menu → **Calibrate** → pick a range (HF all bands / VHF/UHF / LoRa / one band)
2. Screw the **OPEN** onto PORT 1 and press **MEASURE**
3. Swap in the **SHORT** and press **MEASURE**
4. Swap in the **LOAD** (50 ohm) and press **MEASURE**
5. You should see "Calibrated"; the calibration then covers every band in that range

The calibration is saved in the unit and survives power-off. One calibration per
range is all you need. If the status bar says "Not calibrated", readings are rough.

## Reading Antenna Check

- **Big number**: SWR at your target, rated GOOD / OK / HIGH with up to five squares
- **Best SWR**: lowest SWR in the sweep and its frequency
- **Z at target**: resistance and reactance at the target
- **2:1 width**: span where SWR ≤ 2
- **Band edges**: SWR at the low and high band edge
- **Trim hint**: SHORTEN (dip below target), LENGTHEN (dip above target) or ON TARGET
- **Mode**: MODE moves the target to the middle of the CW / DIGITAL / SSB / AM / FM segment of the band plan for your ITU region

## Multi-band Scan

- **GROUP**: HF / VHF-UHF / LoRa / other services
- **SCAN**: sweep each band of the group, then pick one to open in Antenna Check

## Tune Mode

- Measures one frequency over and over for fast feedback
- **STEP** sets the step; `-` / `+` or the jog move by the step
- **FREQ** opens a number pad for an exact frequency (e.g. 14.074 MHz)
- The white line on the meter is the best SWR seen since you opened the screen

## Charts

- **CHART** switches between SWR, Smith and R + jX; the jog moves the marker; tap to jump
- Green dashed line = SWR 2:1; on the Smith chart the green circle is SWR 2:1 (inside is under 2)

## Cable Check

1. Connect the coax to PORT 1, far end **open** (nothing on it)
2. **COAX** picks the cable type, **CUSTOM** lets you type the velocity factor
3. **MEASURE** shows length and far-end state; **TABLE** lists loss per band
- Needs the HF calibration (and VHF/UHF for short cables)
- If the far end reads as a SHORT, the length is the distance to that short
- High loss on short cables is normal

## Coax Test

Measures a cable's impedance Z0 without knowing its length:

1. Far end open → **MEASURE**
2. Far end shorted → **MEASURE**
3. Z0 = sqrt(Z open × Z short); with the real length it also works out the velocity factor
4. **USE VF** saves that VF as Cable Check's custom VF

## Saved Results

- In Antenna Check press **SAVE** to keep a reading (newest 10 are kept)
- Select one and press **COMPARE** to draw it under a live sweep of the same band
- **DELETE** removes the selected one

## Settings

- **Theme**, **Brightness**
- **Screen**: switch between the two portrait orientations (ports on top is the normal one)
- **Jog direction**: reverse the left/right keys
- **Touch calibration**: use a stylus or fingernail
- **Reference**: 50 or 75 ohm (75 for TV coax and 75 ohm antennas)
- **ITU region**: 1 Europe/Africa, 2 Americas, 3 Asia-Pacific
- **Generator chip**: must match the actual chip (Si5351 / MS5351); wrong gives bad readings above 300 MHz
- **Back up to SD / Restore from SD**: calibration files in the card's DIPSTICK folder
- **Firmware update**: press twice for DFU mode (dark screen), flash over USB

## FAQ

- **"Not calibrated"?** Run Calibrate once.
- **Wild readings?** Check the port, the test lead and that you calibrated the right range.
- **Flashing / going back to stock**: see [flash-guide.md](flash-guide.md) (Chinese).
- **How the Chinese version was made**: see [flash-guide.md](flash-guide.md).

---

*Chinese help page · scanning the QR on the device opens this repository*
