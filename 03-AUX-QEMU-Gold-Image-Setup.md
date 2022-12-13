# Prerequisites
1. You have configured QEMU per the [Build Environment Configuration](https://github.com/corymalon/Apple_AUX_3.1.1_Setup/wiki/02-Build-Environment-Configuration) guide.

# Creating a Gold Image

## Creating Disks
1. Launch `cmd` in `%userprofile%\Documents\AUX_Dev\QEMU`
2. Execute `qemu-img.exe create -f raw -o size=2G .\Builds\AUXGold\root.img`
3. Execute: `qemu-img.exe create -f raw -o size=2G .\Builds\AUXGold\opt.img`
4. Execute: `qemu-img.exe create -f raw .\Builds\AUXGold\pram.img 256b`

## Create Batch Config
1. Navigate to `%userprofile%Documents\AUX_Dev\QEMU\Builds\AUXGold`
2. Create `gold.bat`
3. Edit `gold.bat`
4. Input the following configuration, save and close:
```
..\..\qemu-system-m68k.exe ^
-m 128 ^
-M q800 ^
-display sdl ^
-serial stdio ^
-bios ..\..\ROM\Quadra800.rom ^
-g 800x600x8 ^
-drive file=pram.img,format=raw,if=mtd ^
-device scsi-hd,scsi-id=0,drive=fd0 ^
-drive file=..\..\ISO\AUXBootfloppy.img,media=disk,format=raw,if=none,id=fd0 ^
-device scsi-hd,scsi-id=1,drive=hd0 ^
-drive file=root.img,media=disk,format=raw,if=none,id=hd0 ^
-device scsi-hd,scsi-id=2,drive=hd1 ^
-drive file=opt.img,media=disk,format=raw,if=none,id=hd1 ^
-device scsi-cd,scsi-id=3,drive=cd0 ^
-drive file=..\..\ISO\AUX301.iso,format=raw,media=cdrom,if=none,id=cd0  
```

## Install A/UX 3.0.1
1. Execute `gold.bat`
2. Navigate to __Custom Install...__

![image](https://user-images.githubusercontent.com/96668487/207035639-4e860156-54f2-4400-997e-61ed75d8a5b0.png)

3. Choose __Disk Setup...__

![image](https://user-images.githubusercontent.com/96668487/207035682-0e9e7656-cb31-4b1a-a786-19d5a9505f1f.png)

4. Choose __Next__

![image](https://user-images.githubusercontent.com/96668487/207035724-6ca04c8c-d667-4df1-bfd2-6bf19e937a39.png)

5. Ensure you are on __Device: 1 on Bus: 1__ then choose __Initialize__

![image](https://user-images.githubusercontent.com/96668487/207035757-f5be1fd0-e880-4bf8-b714-66797c3016bb.png)

6. Choose __Init__ and then wait. (This takes a long time)

![image](https://user-images.githubusercontent.com/96668487/207035793-2ea3cfc6-6b98-480c-bc25-6797d3a62b3d.png)

7. Name the disk

![image](https://user-images.githubusercontent.com/96668487/207035829-e2933f88-2799-4493-a020-ca287ae1dc92.png)

8. Choose __Partition...__

![image](https://user-images.githubusercontent.com/96668487/207035881-e6e1de54-d72a-4ec3-882a-ced44283ed12.png)

9. Choose __Custom__

![image](https://user-images.githubusercontent.com/96668487/207035927-c073502c-8a7e-4735-8cb1-ff9512f641dc.png)

10. Reference [aux-penelope](https://www.aux-penelope.com/aux_3.0.htm) for partitioning guidance. In this case the final destination is a Quadra 610 with a ZuluSCSI device and 68MB of RAM. Once happy with your partition map, choose done.

![image](https://user-images.githubusercontent.com/96668487/207035982-646c35bf-4ecd-4191-8527-4eb3752e3968.png)

11. Choose __Next__ and ensure you are on __Device: 2 on Bus: 1__ then choose __Initialize__

![image](https://user-images.githubusercontent.com/96668487/207036035-def7074f-07b3-4c24-b4fe-583d719523f0.png)

12. Choose __Init__ and then wait. (This takes a long time)

![image](https://user-images.githubusercontent.com/96668487/207036071-a5f284fa-7bc4-4f31-920b-f8ea09ac746a.png)

13. Name the disk

![image](https://user-images.githubusercontent.com/96668487/207036094-60449bd6-cbfe-48dc-a2dc-1eadaf234499.png)

14. Choose __Partition...__

![image](https://user-images.githubusercontent.com/96668487/207036120-b3864b08-1167-444e-b870-549008359ec0.png)

15. Choose __Custom__

![image](https://user-images.githubusercontent.com/96668487/207036166-df636e2e-5f3d-4f8e-b2a0-67032329366b.png)

16. Delete `opt` partition and create a Free UNIX Partition spanning the remainder of the disk, accepting the suggested slice number, then choose done.

![image](https://user-images.githubusercontent.com/96668487/207036206-73afcbc7-e362-45e8-b211-c91f8837ffa8.png)

17. Choose __Done__

![image](https://user-images.githubusercontent.com/96668487/207036234-5100a4fb-c306-41c1-a926-d6718b0f43bc.png)

18. Choose __Install Startup...__

![image](https://user-images.githubusercontent.com/96668487/207036398-62c8ef0f-6f56-411d-8405-5fd2fafedae6.png)

19. Choose __Switch Disk__ until you are on __Macintosh SD (SCSI device 1)__ and then choose __Install__

![image](https://user-images.githubusercontent.com/96668487/207036449-036b9bfc-8651-4ba7-b6d3-e8c9b63654b3.png)

20. Once complete, choose __Install Software...__

![image](https://user-images.githubusercontent.com/96668487/207036476-34687360-d5ae-4cc8-b694-5b0708e9072e.png)

21. Make sure you are on __1 bus 1 : /__, select everything, then choose __Install__

![image](https://user-images.githubusercontent.com/96668487/207036500-38adc124-e89c-49ff-8bac-5610d02e82de.png)

22. Once installation is complete, choose __OK__ and then close QEMU

![image](https://user-images.githubusercontent.com/96668487/207036552-f45c1c8d-74e5-40b6-a7d5-994e863c9f1e.png)

## Updating QEMU Config for Updating and Patching
1. Edit __gold.bat__
2. Update the config file as follows in order to boot, install 3.1 update and transfer the 040 System Enabler
```
..\..\qemu-system-m68k.exe ^
-m 128 ^
-M q800 ^
-display sdl ^
-serial stdio ^
-bios ..\..\ROM\Quadra800.rom ^
-g 800x600x8 ^
-drive file=pram.img,format=raw,if=mtd ^
-device scsi-hd,scsi-id=0,drive=hd3 ^
-drive file=..\..\ISO\Patches.img,media=disk,format=raw,if=none,id=hd3 ^
-device scsi-hd,scsi-id=1,drive=hd0 ^
-drive file=root.img,media=disk,format=raw,if=none,id=hd0 ^
-device scsi-hd,scsi-id=2,drive=hd1 ^
-drive file=opt.img,media=disk,format=raw,if=none,id=hd1 ^
-device scsi-hd,scsi-id=4,drive=hd4 ^
-drive file=..\..\ISO\TuneUp.img,media=disk,format=raw,if=none,id=hd4 ^
-device scsi-cd,scsi-id=3,drive=cd0 ^
-drive file=..\..\ISO\AUX_3.1_Update.iso,format=raw,media=cdrom,if=none,id=cd0 
```
3. Launch __gold.bat__
4. Reboot when prompted. This will likely crash QEMU, just close QEMU and relaunch __gold.bat__
5. Copy __System Enabler 040__ from __Initial Patches > System Enabler__ to the __System Folder__ on __Machintosh SD__ to upgrade from version 1.0 to version 1.1

![image](https://user-images.githubusercontent.com/96668487/207036635-622fb7a3-6cd8-4cc5-86d0-5a25efc21c44.png)

6. Open the __AWS 95 Software Upgrade__ CD-ROM and launch __AWS 95 Upgrade Installer__

![image](https://user-images.githubusercontent.com/96668487/207036668-0bf9c822-3ed1-45bc-b309-ada717d83537.png)

7. Choose __Switch Disk__ until you are on __A/UX Volume /__ and then choose __Install__

![image](https://user-images.githubusercontent.com/96668487/207036704-983267de-c881-4c73-9c65-8ff043e352e2.png)

8. Once complete, choose restart, again QEMU will likely crash, close QEMU

![image](https://user-images.githubusercontent.com/96668487/207036736-0b80f6af-503e-41b6-ab62-c3857a2d2e70.png)

9. Launch __gold.bat__
10. Launch __AWS 95 Tune-Up Installer__ from disk __AWS 95 Tune-Up__

![image](https://user-images.githubusercontent.com/96668487/207166877-66800c8e-3762-4e8c-80e1-4ee78b164337.png)

11. Choose __Switch Disk__ until you are on __A/UX Volume /__ and then choose __Install__

![image](https://user-images.githubusercontent.com/96668487/207166913-ad9fee4d-cfdf-4d97-8e80-1dccf51c802e.png)

12. Once complete, choose restart, again QEMU will likely crash, close QEMU

![image](https://user-images.githubusercontent.com/96668487/207036829-5ad56fdb-23d7-4ba2-892f-8e8a68770174.png)


## Update QEMU Config for Standard Runtime
1. Edit __gold.bat__
2. Update the config file as follows in for standard booting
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
3. Launch __Command Shell__
4. Execute `mkdir /opt`
5. Temporarily mount the second disk. `mount -v /dev/dsk/c2d0s3 /opt`
6. Test the file system (5-33 or p. 179 of Local System Administration Guide)
   * `cp /etc/passwd /opt/mount.test`
   * `cat /opt/mount.test`
   * `rm /opt/mount.test`
7. Mount the file system permanently (5-37 or p. 183 of Local System Administration Guide)
   * `fsentry -t 4.2 /dev/dsk/c2d0s3 /opt`
8. Change root password
   * `passwd`
9. Disable autologon
   * `mv /mac/sys/Login\ System\ Folder/Preferences/Autologin /mac/sys/Login\ System\ Folder/Preferences/Autologin.disabled`
10. Configure IP address - Select an address outside of your DHCP range. You will need to know your network submask (typically 255.255.255.0 for bog standard home configs), your gateway address, and nameserver address for DNS. These two items are typically your home router's IP address. Replace `x.x.x.x` with the appropriate addresses for your network.
```
newconfig
y
aux

x.x.x.x
x.x.x.x
y
```
11. Reboot
12. Set default route
`/usr/etc/route add default x.x.x.x 1`
13. Set DNS
   * `echo nameserver x.x.x.x > /etc/resolv.conf`
14. Update /etc/inittab (shown through the UI, vi is not for the faint of heart)
   * Update keys as described on aux-penelope
```
nfs0:2:wait:/etc/portmap	#Set to "wait" for networking
net9:2:respawn:/etc/inetd	#Set to "respawn" for networking
net6:2:wait:/etc/syslogd	#Set to "wait" to run a syslog daemon
```
15. Shutdown and proceed to copying everything AUXGold to `%userprofile%\Documents\AUX_Dev\QEMU\Builds\AUXDev` and then rename `gold.bat` to `dev.bat` so if you mess up the dev environment, you don't have to rebuild.