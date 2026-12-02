# Install FX4 on an M-VAVE FM-1

Use this package with the **M-VAVE FM-1**. The original FX4 sound engine and factory settings were tested on a physical FM-1 with a UC25HQ80 flash chip and a stock bootloader. The public build adds the licensed Stallion icons and an About credit. SMK-37 keyboards require their own firmware.

The downloadable package booted in the FM-1 emulator with both supported flash chips, **UC25HQ80** and **P25Q80**. On each, three RUBBER notes played over emulated DIN produced the same 450,485 stereo sample frames as the FX4 build used on the physical unit.

## Download and back up

1. Download **clipper-fm1-linnstrument-fx4.fwsc** and the M-Flasher app for your operating system. The file you install ends in `.fwsc`. [FX4 firmware](https://github.com/KuwaMashine/clipper-fm1-linnstrument-edition/releases/download/v1.3.1-fx4/clipper-fm1-linnstrument-fx4.fwsc) · [M-Flasher v0.12.1](https://github.com/jvitkauskas/m-flasher/releases/tag/v0.12.1)
2. Save your current project on the instrument. Close any editor or DAW using its MIDI ports. Power the FM-1 and connect it directly to the computer with a USB **data** cable. Open M-Flasher.
3. On stock FM-1 015 firmware, choose **DOWNLOAD MODE** when M-Flasher finds the unit. If Clipper is already running, stop playback and hold **OCT−** and **OCT+** together for five seconds until **UBOOT** appears. Wait for M-Flasher to identify the device as **FM-1**. [M-Flasher user guide](https://github.com/jvitkauskas/m-flasher/blob/v0.12.1/docs/usage.md)
4. Choose **Back up the whole flash**. Save the 1 MiB `.bin` and its accompanying `.json` together on your computer. This backup is your way back to the firmware, projects and settings you have now.

## Install and check

1. In M-Flasher, choose **Install firmware (.fwsc)** and select **clipper-fm1-linnstrument-fx4.fwsc**. This action keeps the unit’s bootloader. Keep the USB connection and power in place until writing and verification finish.
2. Once M-Flasher reports success, restart the FM-1. You can disconnect and power-cycle it after verification. Hold **HOME**, turn **SELECT** to **SYS**, turn **PRESETS** to **ABOUT**, and press **OCT+**. Look for **CLIPPER 1.3.1FX4** and **Eberon Limited (John Gorman)** at the bottom.
3. Select **ACID → RUBBER** and play a low note. For LinnStrument, set the FM-1’s MPE range to **48 ST** and enable **Timbre/Y → Relative** on the playing split. The DIN guide includes the cable, MIDI channels, velocity sensitivity, CC74 and channel pressure. [LinnStrument setup](../README.md#linnstrument-over-din) · [Hear the RUBBER comparison](https://kuwamashine.github.io/clipper-fm1-linnstrument-edition/)

## Restore your previous setup

Enter download mode again. Choose **Restore a backup** in M-Flasher, select the `.bin` from your own FM-1, allow verification to finish and restart. This restores the saved state from the time of the backup. [M-Flasher restore guide](https://github.com/jvitkauskas/m-flasher/blob/v0.12.1/docs/usage.md)

## Verify the download

The package is **610,105 bytes**. Its SHA-256 is `bb8ec420e6183c3f49e21112a4eb84eef5e62fc0c66942efae8606d13592bab8`. On Windows, run this in the folder containing the download.

```powershell
Get-FileHash .\clipper-fm1-linnstrument-fx4.fwsc -Algorithm SHA256
```

The release also includes the corresponding source and licence notices. [Source for this build](https://github.com/KuwaMashine/clipper-fm1-linnstrument-edition/tree/v1.3.1-fx4-public.1) · [Firmware asset licences](../LICENSING.md)
