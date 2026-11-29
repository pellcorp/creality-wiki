---
toc_section_depths:
  other-slicers: 3
---

# Slicer Settings

OrcaSlicer is the only slicer we support!  You must verify that your start and end slicer gcode are correct before trying
to print.

!!! note

    We use `START_PRINT` and `END_PRINT`, **not** `PRINT_START` and `PRINT_END`, please verify you are using the correct
    macros in your slicer!

## Start Print

![image](assets/images/slicer.png)

**Machine start G-code**

```
M140 S0
M104 S0
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
```

## End Print

**Machine end G-code**

```
END_PRINT
```

## OrcaSlicer Adaptive Bed Mesh

One of the problems with adaptive bed mesh is it does not take into account things like skirts, brims and purge towers, you can take advantage of the
recently added support for Orca Slicer adaptive mesh.  

This applies to START_PRINT only, and the bed mesh will take into account the skirt, brim and purge towers.

The Line Purge and Smart Park have been updated to respect the mesh parameters from Orca Slicer as well, so that your Line Purge will no longer
collide with your brim or skirt!

### Configure Min and Max mesh in slicer

![image](assets/images/orcaslicer_adaptive_mesh.png)

!!! note

    You can ignore the Probe point distance that is only relevant if you pass `PROBE_POINTS`, which Simple AF does not recommend, as START_PRINT automatically derives that based on the default bed mesh config.

The Bed mesh min and Bed mesh max example matches the loadcells.cfg `[bed_mesh]` config for the K1, yours will likely be different, this makes sure that OrcaSlicer generates
mesh min and max values that won't go out of bounds.

## Changes to Start Print

Append the MESH_MIN and MESH_MAX params to start print in orca slicer

![image](assets/images/mesh_min_max_slicer_settings.png)

!!! note

     It shows MESH_MAX on a new line, this is just because OrcaSlicer wraps automatically.  All the parameters to START_PRINT **must** be on the same line.

For best results define just the `MESH_MIN` and `MESH_MAX` parameters and let Simple AF figure out the rest

```
MESH_MIN={adaptive_bed_mesh_min[0]},{adaptive_bed_mesh_min[1]} MESH_MAX={adaptive_bed_mesh_max[0]},{adaptive_bed_mesh_max[1]}
```

!!! note

     Do not pass `ADAPTIVE=0`, `ADAPTIVE_MARGIN=0`, `ALGORITHM` or `PROBE_COUNT` as Simple AF START_PRINT macro does this, adjusting the probe
     count in the same way that the kalico adaptive bed mesh does.

For more information check out <https://www.orcaslicer.com/wiki/printer_settings/basic%20information/printer_basic_information_adaptive_bed_mesh>

## Custom Start Print

If you want to use a toggle for an adaptive bed mesh you can also do this by defining your own `MY_START_PRINT` macro (call it what you want except for `START_PRINT`)
and a virtual pin:

```
[output_pin Bed_Mesh_Adaptive]
pin: virtual_pin:BED_MESH_ADAPTIVE_pin
value: 1

[gcode_macro MY_START_PRINT]
gcode:
      {% set ADAPTIVE = printer['output_pin Bed_Mesh_Adaptive'].value | int %}
      START_PRINT {rawparams} BED_MESH_ADAPTIVE={ADAPTIVE}
```

!!! warning

    The `| int` is super important, because virtual pins are floats!

Then be sure to change your slicer to specify:

```
MY_START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
```

## Custom Bed Mesh Profile

If you want to select a specific predefined bed mesh profile (which disables adaptive mesh generation), you can pass in an additional `START_PRINT` parameter:

You can either hard code it to a particular model, like `BED_MESH_PROFILE=myprofile` or you can specify a profile based on orca slicer variables, such as `BED_MESH_PROFILE="[curr_bed_type] - [filament_type]"`, but you have to make sure you have all the possible profiles
defined for each of the bed type and filament type combinations.

![image](assets/images/bed_mesh_profile.png)

## Other Slicers

### Creality Print

Creality Print won't be able to see your printer after you have installed Simple AF.  If you want to use Creality Print you will need to print via usb!

### Cura Slicer

Cura Slicer won't work out of the box for configuring START_PRINT variables as below, you need to change the start print EXTRUDER_TEMP and BED_TEMP to pass
in the correct values, but since we don't use Cura Slicer we can't advise on that!
