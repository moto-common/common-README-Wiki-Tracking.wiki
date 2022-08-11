### So you are bringing up a new device or redoing a bringup for a existing device and encountering issues? Your solution may be here...

* Your device immediately restart on the Motorola first stage logo, see example below

Your issue lies within the DTBO or DTB images from your kernel, the bootloader fails to locate, validate or apply the DTBO image on top of the DTB image.

You can check the validity of the DTBO image using the ufdt_apply_overlay program located [here](https://github.com/MotorolaMobilityLLC/readme/raw/master/ufdt_apply_overlay_MMI-QPRS30.80-58-3/ufdt_apply_overlay)

* Your device restarts after around 10-30 seconds on the Motorola first stage logo, see example below

Your issue lies with userspace kernel or Android itself. Something is causing a kernel panic which you can debug by using the pstore logging system.

Immediately after the restart, boot into your build's recovery or a working TWRP image and check the following path `/sys/fs/pstore` for log files. If they are absent make sure pstorefs is mounted like so, `mount -t pstore pstore /sys/fs/pstore` and check again. If still absent, [this](https://github.com/kdrag0n/proton_zf6/commit/8670ac1d4db61dc3ae9a8616ba5495af2f2f74cf) kernel commit may help.

See [here](https://github.com/moto-common/common-README-Wiki-Tracking/wiki/Bringup-Troubleshooting-(Userspace-Bootloop)) for common issues and solutions to these issues.

* Your device hangs on the Motorola first stage logo, see example below

Congratulations, odds are you have reached Android userspace and the Graphics HALs are dead.

Your choices are to check for ADB availability or force a reboot and check pstore. Another method would be to use a logger daemon like this [one](https://github.com/moto-common/common-README-Wiki-Tracking/raw/main/logger.rc)