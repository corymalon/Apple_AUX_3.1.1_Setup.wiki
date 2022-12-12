# Prerequisites
Initial QEMU config must be completed.

## Minimum
* [Gold Image](https://github.com/corymalon/Apple_AUX_3.1.1_Setup/wiki/03-AUX-QEMU-Gold-Image-Setup) creation

## Recommended
* [DEV Image](https://github.com/corymalon/Apple_AUX_3.1.1_Setup/wiki/04-AUX-Dev-Image-Setup) creation

# Running on Real Hardware
QEMU images can be used in conjunction with a ZuluSCSI device (possibly others) to run on your real A/UX supported Macintosh hardware. This has been tested with a Quadra 610 with the stock 68LC040 CPU swapped for a full 68040. LC chips are not supported with A/UX as it requires FPU.

## Transferring Images
__IMPORTANT!__ Naming of the images is critical, otherwise `/opt` will cease to function and you will have to go through the mounting process again.
1. Insert your SD card in to your computer
2. Copy `root.img` and `opt.img` from your desired build directory to the root of you SD card
3. Rename `root.img` to `HD1.img`
4. Rename `opt.img` to `HD2.img`
5. Eject SD card and install in ZuluSCSI device in your Mac and power on

___Optional:___ You can skip renaming of your image files if you create a ZuluSCSI.ini file with the correct parameters. That is not covered in this guide, reference documentation in the [ZuluSCSI](https://github.com/ZuluSCSI/ZuluSCSI-firmware) repo for more information.

## First Boot
Once booted on your real hardware, you will need to reconfigure networking. Choose an IP outside of your DHCP range. (A/UX does not support DHCP)

1. If you would like to change your hostname, do the following, otherwise skip to step 2.
   * `mv /etc/HOSTNAME /etc/HOSTNAME.old`
2. Create a backup of your current IP address configuration
   * `mv /etc/NETADDRS /etc/NETADDRS.old`
3. Create a backup of your DNS configuration
   * `mv /etc/resolv.conf /etc/resolv.conf.old`
4. Run `newconfig` again inputting the relevant information for your network
5. Execute `echo nameserver x.x.x.x > /etc/resolv.conf` where `x.x.x.x` is the IP address of your router
6. Reboot
7. Execute `/usr/etc/route add default x.x.x.x 1` where `x.x.x.x` is the IP address of your router
8. Your machine is ready to use!