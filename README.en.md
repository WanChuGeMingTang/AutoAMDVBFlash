# AutoAMDVBFlash

[中文](README.md) | **English**

> Made by WanChuGeMingTang - the warmer guide to retro digital fun

A Windows batch tool for AMD Navi GPUs: double-click to back up the VBIOS, drop a `.rom` onto the script to force-flash it, and keep whatever `amdvbflash` build you have in the folder.

![English build: a full run - backup taken, the flasher refuses the identical image, the script asks for Y](docs/en-main-window.png)

*A full run of `AutoAMDVBFlash-EN.bat`: it lists every `amdvbflash` build in the folder, picks one automatically,
saves the VBIOS into `vbios_backups\`, then reports the flasher's own refusal message and asks what to do*

## What it solves

- **No hard-coded flasher** - any `amdvbflash*.exe` in the folder works; the highest version in the file name wins
- **The folder can be renamed or moved anywhere** - spaces, parentheses and non-ASCII paths are tested; the UAC relaunch no longer depends on a `.lnk`
- **Drop the `.rom` from anywhere** - Chinese names, spaces and `&` all work
- **Cross-model and downgrade flashing** - when the flasher refuses the image over the PartNumber or the IFWI version, the script prints its exact message, asks for `Y`, then retries with `-fv -fp`. A cross-brand (SSID) mismatch is no longer bypassed: the confirmed retry is still refused
- **Re-flash the same image** - on `Same IFWI image already flashed` it asks for `Y` and re-flashes with `-fa`, which is how the second SPIROM partition gets written
- **Two builds** - `AutoAMDVBFlash.bat` (Chinese, GBK) and `AutoAMDVBFlash-EN.bat` (English, pure ASCII, runs on any code page)

## What's new in V1.03

- **Multi-GPU / iGPU setups** - pick the target card from the `amdvbflash -i` list instead of hard-coding adapter 0
- **Recovery flash** - if the backup fails but a ROM was dropped, the script warns and continues flashing instead of stopping
- **Run logs** - `logs\` records the ROM path, adapter selection and the flasher output
- **One-click bug report** - `反馈错误.bat` / `Report-Error.bat` packs the logs for feedback

## Folder layout

```
AutoAMDVBFlash\
├─ AutoAMDVBFlash.bat        main script (Chinese)
├─ AutoAMDVBFlash-EN.bat     main script (English, pure ASCII)
├─ 选择刷写器.bat             version picker (Chinese prompts)
├─ Choose-Flasher.bat        version picker (English prompts)
├─ 反馈错误.bat               log packer for bug reports (Chinese prompts)
├─ Report-Error.bat          log packer for bug reports (English prompts)
├─ Software\                 put amdvbflash*.exe here        <- bring your own
├─ driver\                   AmdTools driver + loader scripts <- bring your own
├─ vbios_backups\            output (created on first run)
└─ logs\                     run logs (created on first run)
```

> **This repository contains scripts only.** `amdvbflash*.exe` is AMD's closed-source tool and the
> `driver\` folder holds AMD's signed driver, so neither is redistributed here. Take them from the AMD
> package, from a portable package you already have, or from your own backup, and put them into
> `Software\` and `driver\`.

## Before you flash (RX 7000 / 9000)

**Two SPIROM partitions - each needs one pass.** RX 7000 / 9000 cards have two SPIROM partitions. Seeing `Please REBOOT the System` after one pass is **normal** - **reboot and flash once more; both SPIROM partitions need one pass each**. A single pass writes only one partition; the other stays old.

Two passes with a reboot in between is routine, not a failure.

**If something goes wrong**: if the flasher keeps reporting a version or partition mismatch, or the flash does not take effect, you may need **amdvbflash V5.0.905 or newer** and **two passes (rebooting in between)** to rewrite both SPIROM partitions. Use `Choose-Flasher.bat` to pin version 905 or newer.

**Setup tips** (the script itself handles non-ASCII paths and spaces, but AMD's flasher is pickier - following these is safest):

- Put the tool in the **root of a non-system drive**, e.g. `D:\AutoAMDVBFlash\`
- **Avoid Chinese characters in folder names** - rename the folder even if your ready-to-run package unpacked with a Chinese name
- **Avoid spaces in the `.rom` file name**
- Seat the card in the motherboard's **first PCI-e slot**; otherwise it may not be detected

## Quick start

1. Put your `amdvbflash*.exe` into `Software\` (any 5.x build, several are fine)
2. Put the `driver\` files in place (`amdtools.inf`, `AmdTools64.sys`, `Amdtools.cat`, `devcon64.exe`, `admin_*.bat`)
3. Double-click `AutoAMDVBFlash.bat` - the VBIOS is backed up into `vbios_backups\`
4. To flash: drop a `.rom` onto the `AutoAMDVBFlash.bat` icon

![Drop the .rom onto the script icon](docs/drag-drop.png)

*Backup = double-click. Flash = drag a `.rom` from any folder onto the script icon and release on "Open".*

## Usage

### Backup

Double-click the script, or run it from an already elevated console. Backup files are named like
`Navi23_<time>_bus03_pn<BIOS P/N>.S02.rom`, and `flasher_out.log` keeps the raw output of the flasher.

![Backups in the vbios_backups folder](docs/en-backups.png)

*Every run leaves a 1 MB VBIOS image plus `flasher_out.log` in `vbios_backups\`*

### Force flash

Drop the `.rom` onto the script: it backs up first, then flashes. When the flasher refuses the image,
the script repeats the flasher's own wording, explains the risk and waits for a confirmation:

![Typing Y at the confirmation prompt](docs/en-confirm-y.png)

*Typing `Y` starts the forced flash; anything else aborts and the card is left untouched*

### Choosing a flasher version

Run `Choose-Flasher.bat` (English) or `选择刷写器.bat` (Chinese). Both list every `amdvbflash*.exe` found in the
three folders; type the index to pin it into `flasher.txt`, or `0` to go back to automatic (highest version).

![Version picker listing every flasher found, with the automatic one marked](docs/version-picker-en.png)

### Search order

① script folder → ② `.\Software` → ③ `..\Software`. The first folder that contains a flasher wins.

## FAQ

| Symptom | Meaning / action |
|---|---|
| `0xA00003FF PartNumber mismatch` | cross-model image; the script asks for `Y` and retries with `-fp` |
| `0xA00003FE SSID mismatch` | cross-brand image; `-fs` is not passed, so the confirmed retry is still refused - use an image for this brand |
| `0xA00003FC Same IFWI image already flashed` | the image equals the one on the card; `Y` re-flashes with `-fa` (second partition) |
| `The AMD Special Tools Driver ... not installed` | `driver\` is missing or failed to load; the script loads it automatically, check the window |
| `Please REBOOT ...` after flashing | normal. **Reboot and flash once more** - both SPIROM partitions need one pass each |

**Do I need Safe Mode?** Not for normal flashing. The tool has supported flashing with the AMD driver installed since 5.0.572.
But after a **bricked** flash, use Safe Mode to write the firmware back - see "Bricked card - recovery" below.

## Bricked card - recovery

If the card no longer lights up, Device Manager shows an error, or the script says `no AMD GPU/APU detected`
(the flasher lists no adapter at all):

1. Reboot into **Safe Mode** (display on the iGPU or another working card) and run this script to flash the
   firmware back. After a brick the AMD driver interferes with detection; only in Safe Mode can the flasher
   reach the SPIROM directly.
2. For recovery prefer `amdvbflash_5.0.879_mod_v2.1` or `amdvbflash_5.0.905_mod_v2` (pin the build with
   `Choose-Flasher.bat` / `选择刷写器.bat`).
3. After flashing back, reboot, confirm the card works, then **flash once more** as usual
   (two SPIROM partitions, one pass each).

## Disclaimer

Flashing a GPU BIOS can **brick the card**, especially when mixing brands or models. The author takes no
responsibility for any damage. Make sure you have an iGPU or a second GPU for recovery, and keep a copy of
the original VBIOS. Every forced flash in this script requires an explicit `Y`.

## License

MIT, see [LICENSE](LICENSE).
