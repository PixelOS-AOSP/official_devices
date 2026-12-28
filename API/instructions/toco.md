# Keep in mind...
- DO NOT change the kernel 
- System is Read-Only due to EROFS (restricts making changes to overlays, system APKs, etc. directly. However, you can replace stuff with Magisk)
- You MUST use the latest PixelOS recovery for clean flashing!
- YOU MUST CLEAN FLASH if you are coming from any other ROM or MIUI

# Clean flash:
Prerequisite: Ensure you are on the latest MIUI 13.0.4.0 firmware
- Download ROM and PixelOS recovery from the links above
- Install the recovery via fastboot
- Reboot into PixelOS recovery
- Flash ROM zip
- Format DATA
- Reboot and voila!

# Updating to a newer build (dirty flash):
- Update via OTA Updater, or
- Flash ROM zip (sideload or USB-OTG) via PixelOS recovery
- Reboot and voila!
