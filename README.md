# AP3915i OpenWrt Setup

A Windows app that converts an **Extreme Networks AP3915i** access point from its Extreme firmware to
**OpenWrt 25.12.6** and sets it up as a Wi-Fi access point, unattended, in about 15 minutes.

- One click: **Start setup**. A step bar shows all 15 steps; hover over a step for its full description.
- Light or dark: the window opens in dark mode. Untick **Dark mode** at the top right for the light look. Nothing on the AP or the PC changes.
- Safe by design: every AP is **backed up first**, and the AP's own Extreme firmware is **test-started from
  the PC before anything is written**, so the unit can always be recovered.
- Resumable: a run that stops (power cut, cable pulled, Stop button) continues from wherever the AP is.
- Installer or portable: one `.exe` app, no internet needed. Settings and backups are kept next to the app.

> **Not affiliated with Extreme Networks or the OpenWrt project.** Replacing an AP's firmware voids any
> warranty and is done at your own risk. See [Disclaimer](#disclaimer).

## Download

From the [latest release](../../releases/latest), pick one:

| Package | For |
|---------|-----|
| `AP3915i-OpenWrt-Setup-<version>-Installer.exe` | Installs for your Windows user (no admin needed to install) with a Start menu entry. Uninstall from Windows Settings > Apps. |
| `AP3915i-OpenWrt-Setup-<version>-Portable.zip` | Nothing installed: unzip anywhere (for example a USB stick) and run `AP3915i Setup.exe`. |

Either way the app keeps its settings (`setup.ini`) and the per-AP `backups` folder next to `AP3915i Setup.exe`.
Uninstalling removes the app and `setup.ini` but leaves `backups` in place.

The files are not code-signed, so Windows will probably show *"Windows protected your PC"* the first time.
Check the file's SHA-256 against the release's `SHA256SUMS.txt`, then choose **More info > Run anyway**.

## Requirements

- Windows 10 or 11 (64-bit), administrator rights.
- An Ethernet port on the PC (built-in or USB) and a cable; a PoE injector if the AP is not powered otherwise.
- The AP: Extreme Networks **AP3915i** (OpenWrt profile `extreme-networks_ws-ap391x`). Tested on Extreme
  firmware 10.51.20.0003 and 10.51.14.0005; the tool checks the model and flash layout before any change.

## How to use it

1. **Factory reset the AP first.** APs from another network can keep settings (for example a management
   VLAN) that make them ignore the PC. Power the AP on, wait for its LEDs to settle, then **hold the reset pin
   for at least 10 seconds** until the LEDs change. A shorter press only restarts it.
2. **Connect it** directly to the PC: AP port **LAN1 / GE1** - *not* the Console port (on the AP3915i the
   Console port is usually the yellow one). With a PoE injector: PC to *Data/LAN*, AP to *PoE/Out*.
3. **Run `AP3915i Setup.exe`** and allow it to run as administrator.
4. Fill in the device name, admin password, Wi-Fi name(s), Wi-Fi password, channels and country. New settings start
   with OpenWrt's default Wi-Fi name **OpenWrt**. OpenWrt has no default Wi-Fi or admin password, so enter
   your own (Wi-Fi 8-63 characters, admin 8-128).
   Leave *AP MAC* and *AP's current password* blank.
5. Choose the wired adapter and press **Start setup**. Do not remove the AP's power while it says **WRITING**.
6. When it says **COMPLETE**, move the AP to its place. It gets its address from your router (DHCP).

The **Help** button in the app has the full instructions and troubleshooting.

### Channel planning

For APs near each other: 2.4 GHz use **1, 6, 11**; 5 GHz at 40 MHz use **36, 44**. Put APs that share a
channel as far apart as possible.

## What it does

| # | Step | |
|---|------|---|
| 1 | Offline checks | Verifies the bundled OpenWrt images against pinned SHA-256 fingerprints |
| 2 | Prepare the cable adapter | Temporary 192.168.1.2 address and firewall rules on the wired adapter only (undone afterwards) |
| 3 | Find the AP | Listens for the AP's address request; identifies it by MAC address |
| 4 | Start the helper services | DHCP (answers only that MAC, 192.168.1.11) and TFTP (boot image) |
| 5 | Detect the AP's state | Extreme firmware, OpenWrt in RAM or installed OpenWrt - and resumes from there |
| 6 | Verify the device | Model, MAC, flash layout and boot commands |
| 7 | Back up the flash | All 10 flash sections plus the unit's own Extreme image, with checksums |
| 8 | Start OpenWrt from the network | Bootloader network boot; OpenWrt runs from RAM (no flash writes yet) |
| 9 | Prove recovery works | Boots the unit's own Extreme image from the PC |
| 10 | Install OpenWrt | Writes OpenWrt 25.12.6 to the primary flash slot (second slot is never written) |
| 11 | Switch to start from flash | Verifies the flash, clears Extreme's watchdog values, sets flash boot last |
| 12 | Confirm it starts on its own | OpenWrt boots from flash without the PC |
| 13 | Apply your settings | Name, passwords, Wi-Fi, channels, country and time zone, DHCP client; checks both radios |
| 14 | Final check | Restart, then login, radios and DHCP verified |
| 15 | Clean up | Helper services stopped, adapter changes undone; backups and report kept |

Backups for each AP are saved in `backups\<date-time-MAC>\` next to the app. See
`RESTORE AND RECOVERY.txt` for going back or recovering an interrupted unit.

## Disclaimer

This project is not affiliated with, endorsed by or supported by Extreme Networks or the OpenWrt project.
"Extreme Networks" and "AP3915i" are used only to identify compatible hardware. Flashing third-party
firmware voids warranties and can make a device unusable; the tool includes safeguards and recovery steps,
but you use it at your own risk. The software is provided "as is", without warranty of any kind
(see [LICENSE](LICENSE)).

## Licence and credits

Created by **Shane Clarke** (2026) - swclarke@gmail.com.

The app is **free to download and use**. It is not open source: copying, modifying, reverse engineering
or redistributing it is not allowed - see [LICENSE](LICENSE). To share it, share the link to this page.
Bundled third-party components (OpenWrt firmware images, Python packages) keep their own licences - see
[NOTICE.md](NOTICE.md).

## Support

Found a problem? Open an [issue](../../issues) with the app version, what the log said and which step
it stopped at. Never post your passwords or your `setup.ini`.
