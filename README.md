<p align="center"><b>English</b> · <a href="README.de.md">Deutsch</a></p>

<h1 align="center"><img src="bilder/en/titel.webp" width="100%" alt="FilMaNH – Always know what’s left on the spool. Filament management for 3D printers."></h1>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Mac.dmg"><img src="https://img.shields.io/badge/macOS-Download-2A59D6?style=for-the-badge" alt="Download for macOS"></a>
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Windows.exe"><img src="https://img.shields.io/badge/Windows-Download-2A59D6?style=for-the-badge" alt="Download for Windows"></a>
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Android.apk"><img src="https://img.shields.io/badge/Android-Download-2A59D6?style=for-the-badge" alt="Download for Android"></a>
  <a href="https://github.com/NikolausH76/FilMaNH-Station"><img src="https://img.shields.io/badge/Raspberry_Pi-Station-2A59D6?style=for-the-badge" alt="FilMaNH Station for the Raspberry Pi"></a>
</p>

<p align="center">▶ <a href="https://nikolaush76.github.io/FilMaNH-Demo/?lang=en"><b>Try it in your browser</b></a> – with sample data, no installation and no sign-up.</p>

<p align="center">
  Free · no account · no cloud · in 7 languages<br>
  <a href="handbook/README.md">User guide</a> · <a href="FEATURES.md">All features</a> · <a href="https://github.com/NikolausH76/FilMaNH/releases">What’s new</a> · <a href="https://ko-fi.com/filmanh">Support</a>
</p>

FilMaNH follows your printers on your home network. When a print is finished, it takes the usage off the right spool,
including the purge when changing colours. You see what’s loaded where, how much is left and what the print cost.

## Watch your print grow

<img src="bilder/druckansicht.webp" width="100%" alt="3D view: the print grows layer by layer, the current layer glows">

The running print in 3D, from your print file: the layer being printed glows, the rest is shown as an outline. Now and
then the camera flies right up to the nozzle. Drag to turn the model yourself.

## All your spools at a glance

<img src="bilder/en/spulen.webp" width="100%" alt="Spools in their real colour with remaining amount">

Every spool in its colour and as full as it really is. Add new spools from a catalog with more than 7,000 filaments, by
EAN scan or with the link to the shop. Plus labels with QR codes and NFC tags.

## Know what’s in the AMS

<img src="bilder/en/drucker.webp" width="100%" alt="Printer with AMS 2 Pro and AMS HT, spools in their real colour">

Printers and AMS as they look, with remaining amount, humidity and drying. If the wrong material is loaded or the spool
won’t last, FilMaNH tells you when the print starts. The camera’s live view is one click away.

## Know what comes next

<img src="bilder/en/plan.webp" width="100%" alt="Print plan: next print for each printer and a timeline for all printers">

Drag in your print files, set quantity and deadline, and FilMaNH assigns them to the matching printers. Long prints run
overnight, and you see beforehand whether there is enough filament. You still start prints in the slicer or at the printer.

## All your models in one place

<img src="bilder/en/modelle.webp" width="100%" alt="Model catalog with collections, in front a rubber duck before and after the repair">

Drop in a folder, and your 3MF, STL, STEP and OBJ files appear in the catalog with a picture. For sliced files you see right
away how long the print takes and whether there is enough filament. If a model has holes, FilMaNH repairs it right on your
computer.

## What a print really costs

<img src="bilder/en/kosten.webp" width="100%" alt="Statistics with cost and filament per month">

Material, electricity and machine time, for every print and every month. You also see what purge waste and failed prints
cost and what you need to buy soon.

## On your phone, too

<img src="bilder/en/handy.webp" width="100%" alt="Phone app: spools, printers and print plan">

Scan a spool, put it in the slot, done. The app shows running prints as a widget and lets you know when one is finished.
Get it for **Android** [here](handbook/android.md#1-installing); the **iPhone** app is coming soon to the App Store.

## Right next to the printer

<a href="https://github.com/NikolausH76/FilMaNH-Station"><img src="bilder/en/station.webp" width="100%" alt="FilMaNH Station in its printed case"></a>

The [FilMaNH Station](https://github.com/NikolausH76/FilMaNH-Station) to build yourself: a Raspberry Pi with a touch display, optionally with a scale and a label
printer. It works together with your computer or entirely on its own.

## If you sell your prints

<img src="bilder/en/verkauf.webp" width="100%" alt="Invoices with status">

Quotes, orders and invoices on your own letterhead, every invoice also as an e-invoice. Plus payments, reminders and the
figures for your taxes. For businesses in Germany and Austria; if you don’t sell, you won’t see any of it.

## Finished prints on the shelf

<img src="bilder/en/artikel.webp" width="100%" alt="Item with stock, storage place and history, in front its label">

How many are left, and where are they? Finished prints go into stock by themselves, delivery notes and invoices take them out
again. When stock runs low, FilMaNH suggests a reprint. Scan the label on the shelf with your phone.

## Which printers work?

| Printer | Status |
|---|---|
| **Bambu Lab** A1 mini, P2S, H2C | tested on the device |
| **Snapmaker** U1 | tested on the device |
| **Bambu Lab** other models | supported, some features not yet tested |
| **Klipper, Creality, Prusa, Anycubic, Elegoo, Flashforge** | experimental, not yet tested on a real device |

Models and settings for the other brands are under [Other printers](handbook/README.md#other-printers-experimental),
everything untested under [Built in, but not yet tested](FEATURES.md#built-in-but-not-yet-tested).

> [!NOTE]
> FilMaNH reads from the printers. Bambu Lab and the Snapmaker U1 need neither LAN-only mode nor developer mode;
> Anycubic, the Elegoo Centauri Carbon 2 and usually Flashforge only work in LAN mode. On the printer it only switches
> the chamber light, on click or as you set it, and on some printers the camera for the live view. It deletes files on
> the printer's storage only when you confirm.

## Download

| System | File |
|---|---|
| **macOS** · Apple Silicon and Intel, notarized by Apple | [`FilMaNH-Mac.dmg`](https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Mac.dmg) |
| **Windows** · 10 and 11, 64-bit | [`FilMaNH-Windows.exe`](https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Windows.exe) |
| **Android** · Android 9 or later | [`FilMaNH-Android.apk`](https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Android.apk) · [How to install](handbook/android.md#1-installing) |
| **Raspberry Pi** | [FilMaNH Station](https://github.com/NikolausH76/FilMaNH-Station) |
| **iPhone** | coming soon to the App Store |

The program on your computer announces new versions itself and installs them with one click. App and help are available in
Deutsch, English, Español, Français, Italiano, Nederlands and Polski.

**User guide:** [online](handbook/README.md) · in the program with F1

## Your data stays with you

All data stays on your computer – no account, no ads, no analytics. FilMaNH only goes online for updates and the
filament catalog (both on GitHub), for a shop link you paste or scan with your phone and, on click, for
checking a VAT ID with the EU. It only connects to Spoolman if you set that up. More:
[privacy statement](DATENSCHUTZ.md)

## Help out

Something doesn’t work or is missing? Open an [issue](https://github.com/NikolausH76/FilMaNH/issues). Reports on printers
that haven’t been tested yet are especially helpful.

FilMaNH is free and will stay free. The first goal has been reached: the Apple developer account for Mac and iPhone is paid
for. Thank you all! Next up is a printer for testing, so that more brands work reliably. If you like, help with a coffee on
[Ko-fi](https://ko-fi.com/filmanh).

---

© 2026 N. Hass. Free to use, all rights reserved; the source code is not public.
*Kostenlos nutzbar, alle Rechte vorbehalten; der Quellcode ist nicht öffentlich.* ([License / Lizenz](LICENSE.txt))

FilMaNH is an independent project and not affiliated with any printer manufacturer. It uses the printers’ local
interfaces, for Bambu Lab the unofficial local protocol. *FilMaNH ist ein unabhängiges Projekt und mit keinem
Druckerhersteller verbunden. Es nutzt die lokalen Schnittstellen der Drucker, bei Bambu Lab das inoffizielle lokale
Protokoll.*
