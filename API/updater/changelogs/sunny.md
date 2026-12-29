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

Learn more at [blog.pixelos.net](https://blog.pixelos.net/)