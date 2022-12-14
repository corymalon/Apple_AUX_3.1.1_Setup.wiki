# IMPORTANT!
There are some steps that will be changing soon in this procedure.


# Prerequisites
1. You have followed the [Gold Image](https://github.com/corymalon/Apple_AUX_3.1.1_Setup/wiki/03-AUX-QEMU-Gold-Image-Setup) creation process
2. You have copied everything in `AUXGold` to `%userprofile%\Documents\AUX_Dev\QEMU\Builds\AUXDev` and have renamed `gold.bat` to `dev.bat`.

# Setting up your Dev Environment
1. Edit `dev.bat`
2. Update the config as follows
```
..\..\qemu-system-m68k.exe ^
-m 128 ^
-M q800 ^
-display sdl ^
-serial stdio ^
-nic tap,model=dp83932,mac=08:00:07:12:34:56,ifname=TapQemu1 ^
-bios ..\..\ROM\Quadra800.rom ^
-g 800x600x8 ^
-drive file=pram.img,format=raw,if=mtd ^
-device scsi-hd,scsi-id=1,drive=hd0 ^
-drive file=root.img,media=disk,format=raw,if=none,id=hd0 ^
-device scsi-hd,scsi-id=2,drive=hd1 ^
-drive file=opt.img,media=disk,format=raw,if=none,id=hd1 ^
-device scsi-hd,scsi-id=3,drive=hd2 ^
-drive file=..\..\ISO\Jagubox.img,media=disk,format=raw,if=none,id=hd2 ^
-device scsi-hd,scsi-id=4,drive=hd3 ^
-drive file=..\..\ISO\Nleymann.img,media=disk,format=raw,if=none,id=hd3
```
3. Launch `dev.bat`
4. Once booted and logged in, launch __CommandShell__ and create some directories
   * `mkdir /opt/jagubox`
   * `mkdir /opt/nleymann`
5. Using __Finder__, copy the contents of the Jagubox and Nleymann disks to `/opt/jagubox` and `/opt/nleymann` respectively.
6. After copying is complete, shutdown the machine
7. Edit `dev.bat` and update the config as follows
```
..\..\qemu-system-m68k.exe ^
-m 128 ^
-M q800 ^
-display sdl ^
-serial stdio ^
-nic tap,model=dp83932,mac=08:00:07:12:34:56,ifname=TapQemu1 ^
-bios ..\..\ROM\Quadra800.rom ^
-g 800x600x8 ^
-drive file=pram.img,format=raw,if=mtd ^
-device scsi-hd,scsi-id=1,drive=hd0 ^
-drive file=root.img,media=disk,format=raw,if=none,id=hd0 ^
-device scsi-hd,scsi-id=2,drive=hd1 ^
-drive file=opt.img,media=disk,format=raw,if=none,id=hd1 
```
8. Create a checkpoint using the `createCheckpoint.ps1` script
9. Use your Dev environment!