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
9. Rename your new adapter to TapQemu1
10. Bridge your TAP interface with your network connection. (I had trouble bridging with my WiFi adapter, your mileage may vary there.)