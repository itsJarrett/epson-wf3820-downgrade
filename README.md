# epson-wf3820-downgrade

Install an older **official** Epson firmware on a WorkForce Pro **WF-3820** over
**Wi-Fi/LAN (macOS, Windows, Linux)** or **Linux over USB**, in normal operating mode.
You don't need recovery mode, Windows, or a paid key.

Tested on WF-3820 units:
- USB (October 2026): `04.65.SI22Q6` → `04.51.SI09K9` → `04.52.SI13LC` and back.
- Wi-Fi HTTP (December 2026): `04.65.SI28Q9` → `04.65.SI22Q6` from macOS (all four
  third-party 822/822XL cartridges immediately read normally afterward).

Other models that use the same update protocol may work, but none have been tested.

> **Status:** both the USB path (`info`/`extract`/`flash`) and the Wi-Fi HTTP path
> (`netinfo`/`netflash`) are verified on real WF-3820 hardware.
> This is an **incremental** tool: USB `.rcx` flashing already exists in
> [`abrasive/epson-reversing`](https://github.com/abrasive/epson-reversing)'s `epsflasher`; the new
> bits here are the credit-handling fix, the version-skip behaviour, the HTTP network flash path,
> and a dependency-free rewrite.

> **Use at your own risk.** Flashing firmware can leave a printer unusable. Only use
> unmodified firmware published by Epson, for your model. This project does not
> distribute firmware.

## Why

From 2022 on, Epson firmware updates for the WF-3820 stopped some third-party and
remanufactured cartridges from working. The usual rollback guides need Epson's Windows
updater and a hidden touch-panel combination that boots the printer into recovery mode.
On current firmware that combination is unreliable; it never worked on the unit tested here.

## Findings

* **The printer accepts older firmware in normal mode.** The printer doesn't check the
  version when the `EPSON-CTRL` command `gm 1` (enter update mode) is sent over USB; Epson's
  Windows updater does that check itself. After `gm 1` the panel shows *"Preparing for firmware
  update"* and the printer waits for the image on the `EPSON-DATA` channel.
* **Send credit has to be requested in small amounts.** In IEEE 1284.4, the printer has to
  grant credit before the host can send each packet. The WF-3820 allows at most 4 credits
  outstanding and answers **0** to a request for 256 (`0x100`). The existing open-source
  flasher [`abrasive/epson-reversing`](https://github.com/abrasive/epson-reversing)
  (`epsflasher`) asks for 256, so it stalls until the printer times out and reboots.
  Asking for 1–4 at a time fixes it.
* **The printer skips a same-version write.** If the image's version equals the running
  version, the printer accepts the transfer but no-ops the write (finishes in ~1 min instead
  of ~5, and `vi` is unchanged) — it compares the firmware's own version, not the `.rcx`
  header. To reflash the *same* version, first flash a different version, then flash the one
  you want (e.g. SI09K9 → SI13LC). Downgrades and upgrades both write; only equal versions skip.
* **Wi-Fi/LAN flashing works over HTTP (not SNMP `gm 1`).** Sending `gm 1` over SNMP (Epson OID
  `1.3.6.1.4.1.1248.1.2.2.44.1.1.2.1`) causes the printer to leave Wi-Fi. However, Epson's
  network update path uses plain HTTP on port 80: `GET /FIRMWAREUPDATE` puts the printer into
  *"Preparing for firmware update"* while keeping Wi-Fi connected, and
  `POST /DOWN/FIRMWAREUPDATE/ROM1` uploads the raw `.rcx` body (the printer replies
  `204 No Content`, writes flash for ~3.5–4 minutes, and reboots). Calling `GET /FIRMWAREUPDATE`
  a second time while already in update mode returns `500 Internal Server Error` (use
  `--skip-connect` if the panel already says *"Preparing for firmware update"*).
* **SI09K9 broke the scanner on the tested unit.** It caused error `E02 100016` ("Scanner
  error"; Web Config: "Scanner is out of order"). **SI13LC** fixed it. If you get 100016
  after a downgrade, try SI13LC.
* **The update servers are `epsonpfu.ebz.epson.net` (SI13LC) and `epsonpfu.ebz.net` (SI22Q6).**
  In `04.65.SI22Q6`, the firmware checks `https://epsonpfu.ebz.net/FY20SI0/UPDATE.INF`.

## Firmware

Download the Windows updater from Epson. The tool reads the `.exe` directly; you don't run
it.

| Version | Date | File | SHA-256 |
|---|---|---|---|
| SI22Q6 | 2026-06 | [`FWCJ07TL_SI22Q6.exe`](https://ftp.epson.com/drivers/FWCJ07TL_SI22Q6.exe) (Epson) | `262394b77d3cea8e2e141a4e476e2fa0d09bfb4d3799258345403e2493bbcd24` |
| SI13LC | 2021-12 | [`FWCJ07TL_SI13LC.exe`](https://ftp.epson.com/drivers/FWCJ07TL_SI13LC.exe) (Epson) | `4dcc4efb7e494fee888cc090c8c120e10a2bf8cdc8cd8bb9199c9a026a19775d` |
| SI09K9 | 2020-09 | not on Epson's current servers — locate a copy and **verify the SHA-256** | `a84de3432101c20808dc5f28c4543f7e2e66a623cb9b9948e8ba211d0679ceb8` (`.exe` inside the zip) |

Which versions accept which third-party cartridges depends on the cartridge chip. On one
tested unit (`04.65.SI22Q6`), SI13LC was needed; on another (`04.65.SI28Q9`), rolling back
one step to SI22Q6 restored all four cartridges. Reports elsewhere conflict.

## Usage

Requires Python 3.8+ with no third-party dependencies.

### Over Wi-Fi / LAN (macOS, Windows, Linux)

```sh
./epsonfw.py netinfo 192.168.1.86                           # read current firmware over SNMP
./epsonfw.py netflash 192.168.1.86 FWCJ07TL_SI13LC.exe --dry-run
./epsonfw.py netflash 192.168.1.86 FWCJ07TL_SI13LC.exe      # asks for confirmation, then flashes
```

The upload takes about 15–60 s over Wi-Fi; the printer then shows *"Updating Firmware... Do not
turn the power off"*, writes flash for about 4 minutes, and restarts by itself. **Don't power the
printer off during this.**

### Over USB (Linux)

Requires Linux with the `usblp` driver (`/dev/usb/lp0`).

Give your user access to the printer's USB device (or use the `lp` group):

```sh
echo 'SUBSYSTEM=="usbmisc", ATTRS{idVendor}=="04b8", ATTRS{idProduct}=="117a", MODE="0666"' \
  | sudo tee /etc/udev/rules.d/99-epson-flash.rules
sudo udevadm control --reload && sudo udevadm trigger --subsystem-match=usbmisc
```

Then:

```sh
./epsonfw.py info                        # firmware version, status, ink readings
./epsonfw.py flash FWCJ07TL_SI13LC.exe   # asks for confirmation, then flashes
```

The printer must be on, idle, and connected by USB; an ink error on screen is fine.
The image takes about 90 s to send. The printer then shows *"Updating Firmware... Do not turn
the power off"*, writes the image for about 4 minutes, and restarts by itself. The tool waits
and prints the new version. **Don't power the printer off during this.**

Other commands: `netinfo HOST` (version over SNMP), `extract FW.exe -o FW.rcx`.

Remove the udev rule when done: `sudo rm /etc/udev/rules.d/99-epson-flash.rules`.

## Keeping it from updating again

* Panel: **Settings → General Settings → Firmware Update → Notification: Off**.
* Don't install Epson Software Updater; it can update the printer over USB or the network.
* To block it on the network, block `epsonpfu.ebz.epson.net` and `epsonpfu.ebz.net` in your DNS
  (e.g. Pi-hole), block outbound WAN access for the printer on your router, or set the printer's
  DNS to an address that doesn't answer (Web Config → Network → Basic → DNS: Manual, e.g.
  `192.0.2.1`). Local printing and scanning still work; Epson Connect and cloud features stop.

## Protocol notes

* HTTP (Wi-Fi/LAN): `GET /FIRMWAREUPDATE` enters update staging mode (returns `200 OK`; returns
  `500` if already in update mode); `POST /DOWN/FIRMWAREUPDATE/ROM1` uploads the raw `.rcx` body
  as `multipart/form-data` (`boundary=---------------------------EPSONOP2HANAOKAGROUP1999`,
  `name="fname"; filename="DUMMY.DAT"`, boundary used verbatim in both header and body without an
  extra `--` prefix) and returns `204 No Content` when accepted.
* USB: IEEE 1284.4 (Dot4), entered with `ESC 01 @EJL 1284.4`. Services `EPSON-CTRL`
  (commands) and `EPSON-DATA` (image).
* `EPSON-CTRL` commands are two ASCII letters, a u16le length, and arguments.
  `vi 04` → version; `st 01` → status (`@BDC ST2`); `fl 01`, `gm 01` → enter update mode;
  `gm 03` → finish (`fl:03:OK`).
* Image: the `.exe` is a zip containing `FWCJ07TL.efu`, itself a zip containing `FWCJ07TL.rcx`.
  The `.rcx` has an INI-style header ending in `0x0C`; send only the body after the header.

## Credits & legal

Protocol knowledge builds on [abrasive/epson-reversing](https://github.com/abrasive/epson-reversing).
This repository contains no code from it and no Epson software. All code here is an independent
implementation for interoperability with a device you own. "Epson" and "WorkForce" are trademarks of
Seiko Epson Corporation; this project is not affiliated with Epson.

This tool installs **only official, unmodified, Epson-signed firmware** using Epson's own
update commands; it changes which version is installed and performs **no circumvention** of
any technological protection measure, signing check, or cartridge/DRM mechanism. It
redistributes no firmware (download links and SHA-256 only). Intended for repair and
interoperability of hardware you own.

License: MIT.
