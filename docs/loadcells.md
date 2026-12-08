---
seo_title: "Load Cells on Creality K1 - Setup Guide"
toc_section_depths:
  firmware-requirements: 3
  calibration: 3
---

# Load Cells

This page covers installing SimpleAF using the strain gauges (load cells) already built into the bed of your printer as the probe. There is no extra probe hardware to buy or mount, the nozzle taps the bed and the bed load cells detect the contact.

Looking for Load Cells for Z-Offset? See [Load Cells for Z-Offset](loadcells_zoffset.md).

!!! note

    If you are going to use load cells without another probe you do not need to worry about loadcells for z-offset, thats only relevant if using another probe like a cartographer

New here? See [Getting Started](getting-started.md).

!!! klipper-error "Risk of bed damage"

    The nozzle is pushed onto the bed with a force measured by the load cells, if the load cells are not calibrated properly or something else goes wrong you can damage your printer. Be ready to hit the e-stop button in your UI or GrumpyScreen, or the power button, and never leave your printer unattended while homing, probing or bed meshing.

## Nozzle Wipe

For the [loadcells](loadcells.md) probe and [loadcells for z-offset](loadcells_zoffset.md) Simple AF installs its own nozzle wipe, `loadcells_wipe.cfg`,
based on Creality's stock nozzle wipe.  Before the bed mesh, START_PRINT taps the bed to find its height, then scrapes the nozzle along a short
line on the bed so plastic on the tip doesn't throw off the load cell taps.

!!! note "K1C / K1SE Brush"

    On K1C and K1SE printers, Simple AF will configure the default nozzle wipe to assume a brush is mounted to the back of the build plate. If you are using an
    aftermarket build plate on a K1C or K1SE that does not have this brush, you should disable the brush by setting `variable_k1c_brush` to `False` in
    the `[gcode_macro _LOAD_CELL_WIPE_VARIABLES]` in the `loadcells_wipe.cfg` and Save and Restart.  By the same token if you are not on a K1C or K1SE,
    but are using a K1C / K1SE build plate with a brush, you should set the `variable_k1c_brush` to `True`.

!!! danger "Extruder Collision risk"

    We are aware of at least one user with a K1C with a brush where their extruder motor was colliding at the back of the printer, you should
    check your printer has clearance to y=225, x=87 to 133 (this is the K1C / K1SE brush coordinates) before trying to do a print.

!!! danger "Brush collision risk"

     If you have a non K1C / K1SE build plate with a silicon brush for wiping on your print bed you should remove the Simple AF default wiper by removing the
     `[include loadcells_wipe.cfg]` from your `printer.cfg`, and manually clean your nozzle or use a [third party nozzle wiper](nozzle_wipe.md#third-party-nozzle-wipes).

!!! note

    If you already are using your own nozzle wipe solution, the installer will not add the default nozzle wipe so you can continue to use your own!

## Firmware requirements

--8<-- "snippets/probe/limits_on_x_and_y_microsteps_32.md"

### K1 Series

This guide assumes you have a K1, K1C, K1SE or K1 Max and you are running stock creality firmware 1.3.3.5 or **higher** (The firmware 1.3.3.5 is much older than 1.3.3.46 for example), **or alternately** you can use [our pre-rooted firmware](prerooted_firmware.md).

### Ender 3 V3

This guide assumes you have an Ender 3 V3 that is running stock firmware that is rooted.

The Ender 3 V3 keeps using its physical endstop for homing Z, the load cells are used for probing and bed meshing.

!!! note

    Ender 3 V3 Plus is currently not supported, if you have a Plus and want to use Simple AF, reach out we can likely add support very quickly

### Ender 5 Max

!!! klipper-error "Returning to Stock is not possible"

    We have only just become aware that creality did not ship default firmware for the Ender 5 Max, this mean that you very likely cannot flash back
    to stock after installing Simple AF.   We are investigating whether its possible to build our own stock firmware for the Ender 5 Max but it might not 
    be possible.  This means switch to stock and factory reset hoping to return to stock likely will fail because there is no older MCU firmware to flash.

This guide assumes you are running stock Creality firmware 1.2.0.10 or **higher** on your Ender 5 Max.

The stock firmware comes pre-rooted, with the default root password being `Creality@2024_Wh_464`

Please note that you will need to change the screen orientation to horizontal, here is a model for that <https://www.printables.com/model/1246910-ender-5-max-screen-bracket>

!!! danger

    The OrcaSlicer slicer settings for the Ender 5 Max are wrong, you must change them before using Simple AF, failing to do so can lead to bed or nozzle damage. 
    Refer to [Slicer Settings](slicer_settings.md)

### Ender 3 V3 KE / SE

Using load cells for homing and leveling is not supported on Ender 3 V3 KE or SE

## Installation

!!! warning

    The installation can only be performed on a printer which has been rooted and ssh granted, and you need root access, if you are not already root, then follow the [Enable Root Access](enable-root-access.md) instructions.

If you've installed Guilouz's Helper Script, or installed Fluidd or Mainsail through any other means (such as from Creality directly), you need to [factory reset](factory_reset.md) before continuing.

--8<-- "snippets/probe/clone_the_repo.md"

### Run the installer

```
/usr/data/pellcorp/installer.sh --install loadcells
```

## Post Installation

--8<-- "snippets/probe/mcu_firmware_updates_are_pending.md"

## Calibration

The following calibration steps are required to setup a new printer:

- [Check the Load Cells](#check-the-load-cells)
- [Calibrate the Load Cells](#calibrate-the-load-cells)
- [Probe Accuracy](#probe-accuracy)
- [Test the Probe](#test-the-probe)
- [Manual Bed Tramming](#manual-bed-tramming)
- [Bed Mesh](#bed-mesh)
- [PID Tuning and Input Shaping](#pid-tuning-and-input-shaping)

--8<-- "snippets/probe/manual_bed_tramming.md"

--8<-- "snippets/loadcells/check_the_load_cells.md"

### Calibrate the Load Cells

You need an object of known weight, weigh it on a kitchen scale.

!!! warning

    On the Ender 3 V3 a known weight of ~3 kg (around `3000` grams) strongly recommended for accurate functioning.

    On the K1 a known weight of ~6 kg (around `6000` grams) is strongly recommended for accurate functioning, at a pinch 4.5kg might be ok.

    A lighter weight fails with the `Tare and Calibration readings are less than 1% different!` error, see [Calibration Errors](#calibration-errors).

    Weigh whatever you use on a kitchen scale and enter the real weight, an example can be two house bricks, weigh one at a time on the kitchen scales to get to about 6kg

--steps--

1. Remove everything from the bed
2. Run `LOAD_CELL_CALIBRATE`
3. Run `TARE`
4. Place your object of known weight in the centre of the bed
5. Run `CALIBRATE GRAMS=<weight in grams>` for example `CALIBRATE GRAMS=3000`
6. Run `ACCEPT`
   <br />Upon completion *`SAVE_CONFIG`*
7. Remove the weights from the bed before going any further!

--!steps--

!!! tip

    The `TARE`, `ABORT` and `CALIBRATE GRAMS` commands are **only** available after you start calibration via `LOAD_CELL_CALIBRATE`

You can use `ABORT` to cancel at any time.  Afterwards run `LOAD_CELL_DIAGNOSTIC` again, and `LOAD_CELL_READ` will it will report the force on the bed in grams.

**Source:** <https://github.com/KalicoCrew/kalico/blob/main/docs/Load_Cell.md#calibration>

--8<-- "snippets/loadcells/bottom_out_bed.md"

--8<-- "snippets/loadcells/warning_25kg.md"

--8<-- "snippets/loadcells/calibration_errors.md"

--8<-- "snippets/loadcells/test_the_probe.md"

### Probe Accuracy

Make sure the nozzle is clean and there is no filament oozing from it, and if you are heating the nozzle keep it around 140°C, ooze on the nozzle is the biggest source of bad taps.

--steps--

1. Home All (`G28`)
2. Make sure the nozzle is centred on the bed
3. Run `PROBE_ACCURACY`

--!steps--

### Bed Mesh

--steps--

1. Home All (`G28`)
2. Make sure the nozzle is clean
3. Run `BED_MESH_CALIBRATE`
   <br />Upon completion *`SAVE_CONFIG`*

--!steps--

Watch the first bed mesh, the nozzle taps the bed at each point.

### Pid Tuning and Input Shaping

At least PID tuning (bed and extruder) and input shaping is required for acceptable printing.  If you try and print before any calibration you will most likely have poor quality.

!!! note

    You can use the QUICK_START Macro to complete Bed and Nozzle PID Tuning and Input Shaping Automatically.

--8<-- "snippets/probe/pid_tuning.md"

--8<-- "snippets/probe/input_shaping.md"

## Tuning

The load cell probe settings are in the `[load_cell_probe]` section of `loadcells.cfg`, which you can edit from the config editor in Fluidd or Mainsail.

--8<-- "snippets/loadcells/tap_failures.md"

--8<-- "snippets/loadcells/trigger_force.md"

--8<-- "snippets/loadcells/safety_limits.md"

### Bed Mesh faster?

There are some things that you can do to increase the speed of a bed mesh with load cells, but there is no denying it is much slower than with
an eddy probe like a cartographer, beacon or btt eddy.

The most obvious improvement would be to switch to a eddy probe:

- [Cartographer with LoadCells](cartographer.md#loadcells-for-z-offset)
- [Beacon with LoadCells](beacon.md#loadcells-for-z-offset)
- [BTT Eddy with LoadCells](eddyng.md#loadcells-for-z-offset)

Otherwise you can tweak the `loadcells.cfg` `[bed_mesh]` there are a couple of settings to look at, but do **not** make these changes before you ensure your bed
is correctly trammed, and do at least one mesh without any speed adjustments.  The best bang for your buck changes are to play with the `horizontal_move_z` 
and `horizontal_z_clearance`, doing so at your own risk.

## Switching Back

To go back to a different probe see [Switching Probes](switching_probes.md).

--8<-- "snippets/loadcells/first_print.md"

--8<-- "snippets/probe/other_calibrations.md"

--8<-- "snippets/probe/where_can_i_get_help.md"
