# PixelOS Installation Guide

> [!WARNING]
> This process will wipe all your data. Back up everything before proceeding.
> Your bootloader must be unlocked using the DeepTest utility.
> You are flashing at your own risk.

## 1. Download Required Files

Download all required `.img` files and the ROM `.zip` file.

## 2. Flash Boot Images

Reboot into Bootloader Mode by pressing **Power + Volume Down**.

On your PC, run the following commands, replacing the filenames to match the downloaded files:

```bash
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash init_boot init_boot.img
fastboot flash vbmeta vbmeta.img
fastboot flash vendor_boot vendor_boot.img
```

## 3. Flash Recovery & Wipe Super

Reboot into the bootloader again:

```bash
fastboot reboot bootloader
```

Then run:

```bash
fastboot flash recovery recovery.img
fastboot wipe-super super_empty.img
```

## 4. Boot into Recovery & Factory Reset

1. While in Fastboot Mode, use the Volume buttons to cycle through the available modes until **Recovery Mode** appears.
2. Press the Power button to boot into recovery.
3. Select **Factory Reset** and confirm.

## 5. Install PixelOS

In recovery, select **Apply Update → Apply from ADB**.

On your PC, run:

```bash
adb sideload PixelOS_XXX.zip
```

Replace `PixelOS_XXX.zip` with the actual ROM filename.

## 6. Reboot

Once the installation finishes, select **Reboot System Now**.

Your device should now boot into PixelOS.
