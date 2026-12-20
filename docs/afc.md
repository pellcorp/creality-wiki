# AFC

Simple AF is adding full MMU support for AFC, initially this support is documenting how to install AFC and enable MMU panels in grumpyscreen, but we are working on docs and hooks and things to make
this support more streamlined and polished.

For more information head to <https://github.com/AFCProject/AFC-Klipper-Add-On>

!!! note

    For Simple AF for RPI follow the AFC official installation guide instead.

## CFS Support

A community member is working on porting CFS to work with AFC, so far the results are looking promising, check out the issue <https://github.com/pellcorp/creality/issues/1709> to follow our progress.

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

AFC handles filament runout, you must remove the Simple AF filament runout detection otherwise your print will pause every time there is a filament swap, if you
are going to be permanently using AFC with your printer then you should disable the `filament_switch_sensor filament_sensor`, its easy enough to just set
`pause_on_runout: false`

### Temporary

If however you want to use AFC temporarily with your printer by commenting the AFC include and switching back to single filament mode, that is possible
with a custom filament_switch_sensor configuration:

```
[filament_switch_sensor filament_sensor]
pause_on_runout: false
smart: true
runout_gcode:
    {% if 'AFC' not in printer %}
    PAUSE
    _ON_FILAMENT_RUNOUT
    {%endif %}
```

## MMU in GrumpyScreen

![image](assets/images/grumpyscreen_mmu.png)
