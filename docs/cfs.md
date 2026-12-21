# CFS

The Simple AF installer can install AFC and set it up for a K1, K1C, K1 SE or K1 Max fitted with the CFS Upgrade Kit, with the CFS box or any other AFC unit.

!!! klipper-error "Experimental"

    THIS IS EXPERIMENTAL AND ASSUMES YOU HAVE THE K1 CFS UPGRADE KIT

!!! klipper-error "Warning"

    This was made and tested with load cells. If your toolhead cannot reach the cutter, your printer is not compatible. Rear mounted probes are not supported.

## Firmware requirements

### K1 Series

This guide assumes you have a K1, K1C, K1SE or K1 Max and you are running stock creality firmware 1.3.3.5 or **higher** (The firmware 1.3.3.5 is much older than 1.3.3.46 for example), **or alternately** you can use [our pre-rooted firmware](prerooted_firmware.md).

## What you need

- The CFS Upgrade Kit
- An AFC unit, such as the CFS box or an HTLF
- Load cells or a side mounted probe. The front mounted SkeletorMK7 mount, and the Klicky mount on a K1 Max, are not supported because the toolhead cannot reach the purge position.

## Installation

### Run the installer

On a printer which already has Simple AF:

```
~/pellcorp/k1/install-cfs.sh
```

On a new install, add `--afc` to your install command:

```
~/pellcorp/installer.sh --install loadcells --afc
```

If AFC is not set up yet its installer opens:

1. Press `I` for Install New System.
2. Enter the number of your unit, such as Creality CFS.
3. Check the options and press `I` to install.
4. Press `Q` to quit.

Simple AF then applies its settings and restarts Klipper.

## What the setup changes

- The toolhead sensor, load distances, cutter, purge chute, brush and park settings in your AFC config.
- Adds a macro in `AFC/custom.cfg` which moves the toolhead out of the purge chute after an unload.
- Raises `[stepper_y]` `position_max` from 226 or 227 to 227.5, or from 306 to 307.5 on a K1 Max, as Creality's CFS firmware does.
- Moves the load cell bed wipe to the kit's brush, if you have it.
- Adds the settings for your unit, if a pre-made one exists.

## Post Installation

### Slicer settings

These are for OrcaSlicer, and add to the Simple AF [slicer settings](slicer_settings.md). In the printer settings, under Machine G-code, set **Machine start G-code** to:

```
M140 S0
M104 S0
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single] TOOL={initial_tool}
```

`TOOL` loads the first filament of the print. Keep any other parameters you already pass on the `START_PRINT` line.

Set **Machine end G-code** to:

```
END_PRINT
```

Set **Change filament G-code** to the below, and remove anything else there:

```
T[next_extruder] PURGE_LENGTH=[flush_length]
; FLUSH_START
; EXTERNAL_PURGE {flush_length}
; FLUSH_END
```

Under Multimaterial:

- Turn on **Single Extruder Multi Material**
- Set **Wipe tower type** to Type 2
- Turn off **Purge in prime tower** and **Enable filament ramming**
- Set **Cooling tube position**, **Cooling tube length**, **Filament parking position** and **Extra loading distance** to 0

Under Extruder, set both **Retraction when switching material** values to 0.

Add a filament for each lane of your unit. In each filament's Multimaterial settings, set the loading, unloading and cooling move speeds to 0, and the total ramming time in **Ramming settings** to 0.

### Calibration

See AFC's [calibration guide](https://www.afcproject.dev/installation/calibration.html) for your unit.

## After a reinstall

A reinstall removes AFC from Klipper, so run `~/pellcorp/k1/install-cfs.sh` again. When AFC asks about files which already exist, choose `s` to keep yours.

!!! note

    Every run of the AFC setup puts the Simple AF settings back and replaces `AFC/custom.cfg`, so redo any of your own changes to those.

## Settings for your unit

Each file in [k1/patches/units](https://github.com/pellcorp/creality/tree/main/k1/patches/units) holds the settings for one type of unit, and is named after the unit's section, so `[AFC_CFS CFS_1]` uses `AFC_CFS.cfg`. To add settings for your unit, open a pull request with that file. It can only change settings in the sections which AFC creates, using the same section names.
