# AFC

AFC is the underlying software Simple AF uses to run your MMU.

For more information head to <https://github.com/AFCProject/AFC-Klipper-Add-On>

!!! note

    For Simple AF for RPI follow the [AFC official installation guide](https://www.afcproject.dev/installation/getting-started.html) instead.

## Install

!!! danger 
    
    You must clone to /usr/data/AFC-Klipper-Add-On, do NOT clone it to /root (or run git clone without the second argument), this can very easily brick your printer if /root fills up!

```
git clone https://github.com/AFCProject/AFC-Klipper-Add-On.git  /usr/data/AFC-Klipper-Add-On
ln -s /usr/data/AFC-Klipper-Add-On /root
cd /root/AFC-Klipper-Add-On
./install-afc.sh -k /usr/data/klipper -m /usr/data/printer_data/config/moonraker.conf -y /usr/share/klippy-env/bin -p /usr/data/printer_data/config
```

## Filament runout

AFC handles filament runout, you must remove the Simple AF filament runout detection otherwise your print will pause every time there is a filament swap

- You must remove the `[filament_switch_sensor filament_sensor]` from printer.cfg
- You must set `start_end.cfg` `[gcode_macro _CLIENT_VARIABLE]` `variable_runout_sensor` to ""

## MMU in GrumpyScreen

![image](assets/images/grumpyscreen_mmu.png)
