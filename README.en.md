# AutoAMDVBFlash

[中文](README.md) | **English**

> Made by WanChuGeMingTang - the warmer guide to retro digital fun

A Windows batch tool for AMD Navi GPUs: double-click to back up the VBIOS, drop a `.rom` onto the script to force-flash it, and keep whatever `amdvbflash` build you have in the folder.

![English build: a full run - backup taken, the flasher refuses the identical image, the script asks for Y](docs/en-main-window.png)

*A full run of `AutoAMDVBFlash-EN.bat`: it lists every `amdvbflash` build in the folder, picks one automatically,
saves the VBIOS into `vbios_backups\`, then reports the flasher's own refusal message and asks what to do*

## What it solves

The original portable package hard-coded one flasher build and broke as soon as the folder was renamed. This script removes those limits:

- **No hard-coded flasher** - any `amdvbflash*.exe` in the folder works; the highest version in the file name wins
- **The folder can be renamed or moved anywhere** - spaces, parentheses and non-ASCII paths are tested; the UAC relaunch no longer depends on a `.lnk`
- **Drop the `.rom` from anywhere** - Chinese names, spaces and `&` all work
- **Cross-model and downgrade flashing** - when the flasher refuses the image over the PartNumber or the IFWI version, the script prints its exact message, asks for `Y`, then retries with `-fv -fp`. A cross-brand (SSID) mismatch is no longer bypassed: the confirmed retry is still refused
- **Re-flash the same image** - on `Same IFWI image already flashed` it asks for `Y` and re-flashes with `-fa`, which is how the second SPIROM partition gets written
- **Two builds** - `AutoAMDVBFlash.bat` (Chinese, GBK) and `AutoAMDVBFlash-EN.bat` (English, pure ASCII, runs on any code page)

## Folder layout

```
AutoAMDVBFlash\
├─ AutoAMDVBFlash.bat        main script (Chinese)
├─ AutoAMDVBFlash-EN.bat     main script (English, pure ASCII)
├─ 选择刷写器.bat             version picker (Chinese prompts)
├─ Choose-Flasher.bat        version picker (English prompts)
├─ Software\                 put amdvbflash*.exe here        <- bring your own
├─ driver\                   AmdTools driver + loader scripts <- bring your own
└─ vbios_backups\            output (created on first run)
```

> **This repository contains scripts only.** `amdvbflash*.exe` is AMD's closed-source tool and the
> `driver\` folder holds AMD's signed driver, so neither is redistributed here. Take them from the AMD
> package, from a portable package you already have, or from your own backup, and put them into
> `Software\` and `driver\`.
