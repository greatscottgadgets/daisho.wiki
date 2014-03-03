# Programming

## Black Magic Probe

The Black Magic Probe firmware requires a patch to support the NXP LPC11U14. Jared has this patch in [his fork of the BMP repo](https://github.com/jboone/blackmagic).

    $ arm-none-eabi-gdbtui
    (gdb) target extended-remote /dev/cu.usbmodemDDE279C1
    (gdb) monitor swdp_scan
    (gdb) attach 1
    (gdb) file main.elf
    (gdb) load
    (gdb) run
