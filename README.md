# Facility 99

Explore a reactor hall and its connecting corridors in a first-person raycasting demo for the **TI-99/4A**. Walk, strafe and turn freely. The TMS9900 calculates the wall perspective as you move.

**[Download for MAME (.rpk)](Facility-99-Fast-Color.rpk?raw=1)** · [Raw ROM (.bin)](https://raw.githubusercontent.com/Distortions81/Facility-99-ROM/main/Facility-99-Fast-Color.bin) · Requires 32 KiB expansion RAM

<p align="center">
  <img src="docs/facility-99.gif" width="768" alt="Walking through the reactor hall and turning past brightly patterned walls in Facility 99">
  <br>
  <em>Fast-color replay in the 3 MHz development emulator · 12.46 FPS averaged over this route</em>
</p>

## Play in MAME

Tested in **stock MAME 0.264** on the US TI-99/4A with the 32 KiB memory expansion. Walking, strafing and turning all work.

1. Make sure MAME can start the `ti99_4a` system with your own console ROMs.
2. Download the `.rpk` and leave it packed. From the directory containing the file, run

   ```sh
   mame ti99_4a -ioport peb -ioport:peb:slot2 32kmem -cart Facility-99-Fast-Color.rpk
   ```

3. At the TI title screen, press **Space**, then **2** for **FACILITY 99**. Allow about three seconds for the first view to appear.

## Controls

| Keys | Action |
| --- | --- |
| W / S | Walk forward / backward |
| A / D | Strafe left / right |
| Q / E | Turn left / right |

## Cartridge compatibility

The MAME package contains the same 2 MiB ROM as the raw download, plus a [cartridge layout](https://www.ninermame.org/setup/newrpkcarts) that selects the `paged377` mapper. For emulators that accept raw binaries, select **256 ascending banks of 8 KiB each**.

Writing to `>6000 + 2 × bank` selects the bank visible at `>6000–>7FFF`. For example, a write to `>6002` selects bank 1 and a write to `>61FE` selects bank 255. No cartridge GROM or SAMS expansion is required. Physical cartridge operation and performance remain unverified.

## How it runs

The renderer casts 32 rays and samples four texture positions per ray to produce a 128 × 80 view. The cartridge holds 4,630 precomputed drawing routines. The CPU selects a routine for each projected wall section and writes the result directly to the video chip.

## SHA-256 checksums

```text
cc417a3c12417eca6d8b121eddabff30f3a6bfd638549c03ef0931dfb8b72123  Facility-99-Fast-Color.rpk
38d60fc3edfa256e5a3d94e1a1ac3fa63c9d08b64cf8d5b0cbf22b623fdb0088  Facility-99-Fast-Color.bin
```

[MIT License](LICENSE) · Copyright © 2026 Distortions81
