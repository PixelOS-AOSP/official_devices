**Anti-rollback warning:** This release bundles firmware from Motorola’s Android 17 stock release `A171WAAH.31-9-17` (RETIN). Do not downgrade to an older stock or custom ROM unless compatibility has been confirmed. An incompatible downgrade can leave the phone unable to boot.

## 1. Prepare your PC and verify the device

1. Download and extract [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools). On Windows, install the [Motorola USB driver](https://developer.android.com/studio/run/oem-usb#Drivers) if your PC does not detect the phone.
2. If your bootloader is still locked, tap **Build number** seven times in Settings to enable **Developer options**, then turn on **OEM unlocking**.
3. Power off the phone, hold **Volume Down + Power** to enter Bootloader mode, and connect it to your PC. Run:

   ```sh
   fastboot devices
   fastboot getvar product
   ```

   You should see one device and `product: mumba`. If not, stop here.

## 2. Unlock the bootloader

If your bootloader is already unlocked, skip to the next section.

1. Run `fastboot oem get_unlock_data`. Join only the lines containing unlock data into a single string without spaces, line breaks, or `(bootloader)` prefixes.
2. Paste the string into the [Motorola bootloader unlock portal](https://en-us.support.motorola.com/app/standalone/bootloader/unlock-your-device-b), check eligibility, and request your unlock key.
3. Replace `YOUR_UNLOCK_KEY` with the key from Motorola’s email and run:

   ```sh
   fastboot oem unlock YOUR_UNLOCK_KEY
   ```

   If the bootloader asks you to repeat the command to confirm, run it again with the same key.

## 3. Flash the additional partitions and recovery

Download the official PixelOS ZIP for `mumba` from [PixelOS Downloads](https://pixelos.net/download) and get the `.img` files listed below **from the same release**. The ROM ZIP is for `adb sideload`, not `fastboot update`.

If the phone restarted after unlocking, return to **Bootloader mode**. Open a terminal in the folder containing the images and run these commands one at a time in **Bootloader mode**, not `fastbootd`. **Stop if any command fails.**

```sh
fastboot flash boot boot.img
fastboot flash init_boot init_boot.img
fastboot flash dtbo dtbo.img
fastboot flash recovery recovery.img
fastboot flash vendor_boot vendor_boot.img
```

If `fastboot` cannot find an image, check the filename or pass the full path in quotes.

In the bootloader menu, use the volume buttons to highlight **Recovery mode**, then press **Power** to select it. Make sure PixelOS Recovery opens before continuing.

## 4. Make sure both slots have consistent firmware

**Do this once per device, during the first installation and before formatting data.** The inactive slot may be empty or contain older firmware. The copy-partitions package copies firmware from the active slot to the inactive slot. It does not upgrade the firmware version.

1. Use the copy-partitions ZIP specified for your PixelOS release. If the release specifies the upstream package, download [`copy-partitions-20261011-signed.zip`](https://mirrorbits.lineageos.org/tools/copy-partitions-20261011-signed.zip).
2. In PixelOS Recovery, select **Apply update → Apply from ADB**. On your PC, run the following, substituting the filename if your release provides a different ZIP:

   ```sh
   adb -d sideload copy-partitions-20261011-signed.zip
   ```

3. Wait for recovery to report success. If verification or installation fails, stop before formatting data.
4. Return to the recovery main menu and select **Advanced → Reboot to recovery**.

## 5. Format data and install PixelOS

1. In recovery, select **Factory reset → Format data/factory reset** and confirm.
2. Return to the main menu and select **Apply update → Apply from ADB**. On your PC, run the following, replacing the example filename with the name of your downloaded ZIP:

   ```sh
   adb sideload PixelOS_mumba-17.0-YYYYMMDD-HHMM.zip
   ```

   > **Signature verification:** If recovery reports a signature verification failure, stop. The ZIP may be corrupted or may not be an official PixelOS build. Download a fresh copy from [PixelOS Downloads](https://pixelos.net/download) and make sure you’re using the matching recovery.
   >
   > **Sideload progress:** ADB normally reports `Total xfer: 1.00x`, but it may stop at 47% and display `adb: failed to read command: Success`, `adb: failed to read command: No error`, or `adb: failed to read command: Undefined error: 0`. These messages are fine **as long as recovery reports that installation succeeded**.

3. Once recovery confirms the installation succeeded, select **Reboot system now**. Do not relock the bootloader while PixelOS is installed.

> **First boot:** The first boot usually takes no longer than 15 minutes. If it takes longer, double-check the installation steps. If you still need help, ask in the [PixelOS Telegram chat](https://t.me/pixeloschat).

Have fun with your shiny new PixelOS installation!

## 6. Update to a newer build

**Do not format data or repeat the copy-partitions step for routine updates between official PixelOS builds.**

- **Built-in Updater:** Open **Updater**, check for updates, then download and install the new build. If you already downloaded the official ZIP to your phone, choose **Local update** and select it instead. Reboot when prompted.
- **Recovery sideload:** Download the newer official ZIP for `mumba` to your PC. Power off the phone, hold **Volume Down + Power**, and select **Recovery mode**. Choose **Apply update → Apply from ADB**, run `adb sideload` with the new ZIP, and reboot once recovery reports success.