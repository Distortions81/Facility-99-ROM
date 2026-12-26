# Facility 99

Explore a reactor hall and its connecting corridors in a first-person raycasting demo for the **TI-99/4A**. Walk, strafe and turn freely. The TMS9900 calculates the wall perspective as you move.

**[Download the fast-color ROM](https://raw.githubusercontent.com/Distortions81/Facility-99-ROM/main/Facility-99-Fast-Color.bin)** · 2 MiB · Requires 32 KiB expansion RAM

<p align="center">
  <img src="docs/facility-99.gif" width="768" alt="Walking through the reactor hall and turning past brightly patterned walls in Facility 99">
  <br>
  <em>Fast-color replay in a 3 MHz emulator · 12.46 FPS averaged over this route</em>
</p>

## Play

Enable 32 KiB expansion RAM and load the binary as a **2 MiB ascending-bank cartridge**. At the TI title screen, press a key and select **FACILITY 99**.

| Keys | Action |
| --- | --- |
| W / S | Walk forward / backward |
| A / D | Strafe left / right |
| Q / E | Turn left / right |

## Cartridge compatibility

This is a raw CPU ROM with 256 banks of 8 KiB each. Writing to `>6000 + 2 × bank` selects the bank visible at `>6000–>7FFF`. For example, a write to `>6002` selects bank 1 and a write to `>61FE` selects bank 255. No GROM or SAMS expansion is required.

The demo was tested in a 3 MHz TMS9900 emulator with a custom bank-switching handler. Physical cartridge operation and performance remain unverified.

## How it runs

The renderer casts 32 rays and samples four texture positions per ray to produce a 128 × 80 view. The cartridge holds 4,630 precomputed drawing routines. The CPU selects a routine for each projected wall section and writes the result directly to the video chip.

## Verify the download

SHA-256 for `Facility-99-Fast-Color.bin`

```text
38d60fc3edfa256e5a3d94e1a1ac3fa63c9d08b64cf8d5b0cbf22b623fdb0088
```

[MIT License](LICENSE) · Copyright © 2026 Distortions81
