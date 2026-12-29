# 29-Dec-2026
- Bump kernel BPF version override to 5.15.208.
- Expose depth and bokeh cameras in MiuiCamera.
- Disable MALLOC_SVELTE in MiuiCamera.
- Fix lens dirty and AI scene detection in MiuiCamera without MALLOC_SVELTE.
- Implement DeviceAsWebcam support.
- Implement AOSP HBM support (HBM works through auto brightness now).
- Limit the time spent in HBM by allowing HBM for 5 minutes in every 30 minutes.
- Use the sRGB calibration for the default sRGB mode to fix oversaturated colors.
- Drop the HBM toggle in DisplayFeatures as we have AOSP HBM now.
- Bring back DCI-P3 color mode.
- Fixed an issue where WallpaperPicker and PhotosPicker lose their buttons and names in DCI-P3 mode.
- Implement toggles to disable noise reduction and sharpening in MiuiCamera.
- Kernel state at r18a5.

# 09-Dec-2026
- platform upstream (read blog)

# 13-Nov-2026
- Switch to Xiaomi AIDL face unlock HAL.
- Fixed an issue where auto brightness adjustment was jumping instead of ramping due to MiuiCamera's temporary auto brightness adjustment.
- Fixed an issue where the macro camera lens is not picked for the macro option in MiuiCamera.

# 28-Oct-2026
- Migrate to USB HAL 1.3.
- Move usage of USB MTP/PTP functionality to USB F_FS driver.
- Migrate to QTI USB Gadget AIDL HAL.
- Ship MiuiCamera from V14.0.9.0.SKGMIXM.
- Kernel:
  - Backport sys_clone3() syscall fixes.
  - Disable legacy OTG support to fix wired Android Auto.

# 30-Sep-2026
- Drop --dtb mkbootimg arg as we ship dtb in vendor_boot.
- Drop recovery AVB flags as we don't have a standalone recovery partition.

# 27-Aug-2026
- Bump to FCM 7.
- Bump kernel BPF version override to 5.10.239.
- Kernel:
  - Backport support for modern statx attributes from android12-5.10.
  - Backport fixes for CVE-2026-43038, CVE-2026-52943, CVE-2025-38617, CVE-2026-31504, CVE-2026-43037.
  - Backport BPF from android12-5.10.
  - Backport sys_clone3() syscall from android-4.19-stable.
  - Backport CAP_CHECKPOINT_RESTORE capability from android12-5.10.
  - Enable NFLOG target for netfilter.

