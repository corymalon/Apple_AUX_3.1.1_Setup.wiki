# Basic Requirements
* Windows 10 machine

# Environment Setup
1. Get QEMU - https://www.emaculation.com/doku.php/m68k-qemu-on-windows
2. Place Unzipped QEMU files in %userprofile%\Documents\AUX_Dev\QEMU
3. In QEMU directory create the following folders:
   - Builds
      - AUXDev
      - AUXGold
      - Zulu
   - ISO
   - ROM
4. Place `Quadra800.ROM` in ROM folder
5. Place the following items in the ISO folder:
   - AUX_3.1_Update.iso
   - AUX301.iso
   - AUXBootfloppy.img
   - Jagubox.img
   - Nleymann.img
   - Patches.img
   - TuneUp.img
6. Get the latest stable version of OpenVPN from: https://openvpn.net/community-downloads/
7. Launch the installer and do a custom install
8. Mark everything as not being installed ___EXCEPT___ for TAP-Windows6

![image](https://user-images.githubusercontent.com/96668487/207415969-ffa94715-e80f-4b3b-92ec-53822a45928b.png)

9. Rename your new adapter to TapQemu1

![image](https://user-images.githubusercontent.com/96668487/207415996-2a3d9906-fb49-45fd-bf73-9d44f84a3cb9.png)

10. Bridge your TAP interface with your network connection. (I had trouble bridging with my WiFi adapter, your mileage may vary there.)

![image](https://user-images.githubusercontent.com/96668487/207416053-0cc8a42a-be8c-427a-9b0b-9f962be7c3be.png)

# Note on TAP networking with A/UX
Doing remote login for administration appears to work ok. File services like FTP and NFS running in A/UX appear to crash QEMU when pushing bulk data up to the machine. Not sure why this is at this time.