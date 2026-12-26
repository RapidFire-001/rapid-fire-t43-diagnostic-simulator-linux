# Rapid Fire T43 Diagnostic Simulator
### Linux Desktop Edition · 1.0.0

Review a shift, record a drive and compare runs on a 64-bit Intel or AMD computer. The dashboard works with a mouse or touchscreen. Read-only diagnostics use the OBDX Pro GT. You can explore the supplied Example offline without an adapter.

[**Download Linux Desktop 1.0.0 (ZIP)**](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator-linux/releases/download/v1.0.0/Rapid-Fire-T43-Diagnostic-Simulator-1.0.0-Linux-Desktop-amd64.zip) · [Illustrated owner guide](Owner-Guide.pdf) · [Checksums](SHA256SUMS.txt) · [Release notes](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator-linux/releases/tag/v1.0.0) · [Contact Rapid Fire](mailto:support@rapidfiresoftware.net)

[Application licence](LICENSE.txt) · Free for **personal, private, non-commercial use only**. Business use requires separate written permission from Rapid Fire. Third-party licences and your rights in your own files remain unchanged.

The installer ZIP includes LICENSE.txt. After installation, the same file is in `/usr/share/doc/rapid-fire-t43/`. Use the [current release checksums](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator-linux/releases/download/v1.0.0/SHA256SUMS.txt) for the refreshed installer ZIP.

![Example replay with the six Transmission charts and a saved marker](dashboard.png)

## Choose the installer

One **Linux Desktop** ZIP covers these desktop systems.

| System | Versions |
| --- | --- |
| Ubuntu LTS | 24.04 and 26.04 |
| Linux Mint | 22.x and 27 |
| Linux Mint Debian Edition | 7 |
| Debian | 12 and 13 |

Use the system Python and a regular account with administrator access through sudo. On Ubuntu, enable Universe for the Mono packages. Raspberry Pi and Windows have separate downloads. The Linux installer is unsigned. Check the SHA-256 digest against the release checksums before installing.

## Install

1. In **Releases**, download the Linux Desktop **installer ZIP**. The automatic source archives contain documentation only.
2. Extract the entire folder. Open a terminal in the folder containing `install.sh`. Stay connected to the internet during installation.
3. Run `sh install.sh --check` to check your system and the included files without installing. Then run `sh install.sh` from the same folder.
4. Review the packages and confirm. If you grant serial access, sign out and back in after the group change.
5. Open **Rapid Fire T43** from the application menu. Choose **Example**. Use **Help → Open PDF** for the installed guide. Press **F11** to toggle full screen.

## Connect a GT

![USB connection and adapter check](connection.png)

With the vehicle parked, power the GT and connect it with a USB data cable. Close other tools using the GT. Select **USB → Auto → Refresh → Check GT**. After the app confirms the GT, choose **Connect**. Use **End live session** before switching to another tool. Wireless support depends on adapter and system setup. The guide covers Wi-Fi and Bluetooth Classic serial ports.

## Interpret the readings

![Hybrid and Cross-OS profile search with separate reported and reference fields](profiles.png)

- Keep **Auto** selected for everyday use. For a known cross-OS setup, choose **Hybrid / Cross-OS** and search the 25 reference profiles. The app keeps the reported OS in each drive. A profile lists possible channels. Controller replies determine which ones are available.
- **Selector** shows the selected range. The **TCM gear code** may still show one in Park. Compare the selector with the vehicle display. Treat Unknown as unavailable.
- The **Solenoids** layout displays commands. Actual hydraulic pressure requires an independent measurement. **Shift quality** helps compare changes over time.

## Record and replay

Live drives save automatically to **Documents → Rapid Fire T43 → Drives**. Use **Mark** to flag a shift, then **Open drive** to compare readings at the cursor. Choose speeds from 0.25× to 10×. Older recordings open with their original data. A missing selector is labelled **Not recorded**. Keep personal logs private.

**Example** uses supplied simulated readings. **Simulated car** needs your own compatible 2 MiB T43 image. Firmware is excluded. This application has no flashing or controller-write functions. Use the controls while parked or have a passenger operate them.

To update, close the app and run the latest extracted installer. To remove the application, run `sudo apt remove rapid-fire-t43`. Save your own backup of recorded drives.

Copyright © 2026 Rapid Fire. All rights reserved. [Support](mailto:support@rapidfiresoftware.net)

