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
-device scsi-hd,scsi-id=4,drive=hd2 ^
-drive file=..\..\ISO\optsw.img,media=disk,format=raw,if=none,id=hd2  
```
3. Launch `dev.bat`
4. Once booted and logged in, launch __CommandShell__ and create a directory for the mountpoint
   * `mkdir /mnt/optsw`
5. Mount the disk
   * `mount -v /dev/dsk/c4d0s4`
6. Copy directories to /opt
   * `cp -r /mnt/optsw/jagubox /opt`
   * `cp -r /mnt/optsw/nleymann /opt`
7. Unmount the disk
   * `umount -v /mnt/optsw`
8. Remove the mountpoint directory
   * rmdir /mnt/optsw
9. Edit `dev.bat` and update the config as follows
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
10. Create a checkpoint using the `createCheckpoint.ps1` script
11. Use your Dev environment!