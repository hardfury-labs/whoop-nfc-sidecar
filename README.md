# WHOOP NFC Sidecar

A flexible NFC antenna that sticks to the front of a WHOOP. Solder on your own NFC chip, then tap to use it from your wrist.

| On a WHOOP (rendering)                                                                 | Board                                                                       |
| -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| ![Rendering of the board stuck to the front of a WHOOP](whoop-5/whoop-5-on-device.png) | ![3D view of the board with an NFC chip fitted](whoop-5/whoop-5-pcb-3d.png) |

## Supported devices

| Device    | Files              |
| --------- | ------------------ |
| WHOOP 5.0 | [whoop-5](whoop-5) |
| WHOOP MG  | [whoop-5](whoop-5) |

## Supported chips

NFC chip modules in the SOT500-2, SOT500-3 and SOT500-5 packages. The chip is not included.

## Capacitors

C1 and C2 are optional tuning capacitors, wired in parallel with the chip. The coil and the chip's own capacitance need to resonate near 13.56 MHz, the NFC frequency. If the chip's capacitance is too low, C1 and C2 make up the difference.

**Leave both empty by default.** Solder the chip, stick the board on the WHOOP and try a reader. Add capacitors only if it does not read, or only reads at a very short distance.

| Chip input capacitance (see its datasheet) | C1 + C2                                                    |
| ------------------------------------------ | ---------------------------------------------------------- |
| 17 to 27 pF                                | About 30 to 40 pF in total                                 |
| About 50 pF                                | Not needed                                                 |
| Above about 56 pF                          | Do not add any; this coil will not tune well with the chip |

To add them:

1. Use 0402 capacitors, C0G (NP0), 50 V, ±5%. They have no polarity.
2. Solder one on C1 and compare the reading distance with 10, 22, 33 and 47 pF. Keep the best value.
3. Use C2 to fine-tune. The two values add up: 22 pF + 10 pF = 32 pF.

Always test with the board on the WHOOP, because the device shifts the tuning. The values above are calculated, not measured. The 3D view shows both capacitors fitted for reference.

## Files

| File                                                   | Description                                                                                            |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| [whoop-5-gerber.zip](whoop-5/whoop-5-gerber.zip)       | Manufacturing files for the 22 × 22 mm two-layer flexible PCB, including the adhesive tape on the back |
| [whoop-5-pcb-2d.png](whoop-5/whoop-5-pcb-2d.png)       | PCB layout                                                                                             |
| [whoop-5-pcb-3d.png](whoop-5/whoop-5-pcb-3d.png)       | 3D view of the board                                                                                   |
| [whoop-5-on-device.png](whoop-5/whoop-5-on-device.png) | Rendering of the board on a WHOOP                                                                      |
