<p align="center">
  <img src="handbuch/bilder/logo.png" width="104" alt="FilMaNH logo">
</p>

<h1 align="center">FilMaNH</h1>

<p align="center">
  <b>Filament and spool manager for Bambu Lab printers and the Snapmaker U1 – experimental support for Klipper, Creality, Prusa, Anycubic, Elegoo and Flashforge</b><br>
  What's in the AMS, how much is left on the spool, what did the print cost?<br>
  Runs locally on your computer, no cloud.<br>
  Plus the <a href="https://github.com/NikolausH76/FilMaNH-Station/blob/main/README.en.md"><b>FilMaNH Station</b></a>: a Raspberry Pi with touch display, scale and label printer right at the printer.
</p>

<p align="center">
  🌐 <b>English · Deutsch · Español · Français · Italiano · Nederlands · Polski</b><br>
  <sub>App, phone apps and built-in help in 7 languages</sub>
</p>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest"><img src="https://img.shields.io/github/v/release/NikolausH76/FilMaNH?label=Version&color=2A59D6" alt="Latest version"></a>
</p>

<p align="center"><a href="README.md">Deutsch</a> · <b>English</b></p>

<p align="center">
  <img src="handbook/images/05-spulen.png" width="900" alt="FilMaNH: all spools with remaining amount">
</p>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest"><img src="https://img.shields.io/badge/macOS-Download-2A59D6?style=for-the-badge" alt="Download for macOS"></a>
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest"><img src="https://img.shields.io/badge/Windows-Download-2A59D6?style=for-the-badge" alt="Download for Windows"></a>
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Android.apk"><img src="https://img.shields.io/badge/Android-Download-2A59D6?style=for-the-badge" alt="Download for Android"></a>
  <a href="https://github.com/NikolausH76/FilMaNH-Station/blob/main/README.en.md"><img src="https://img.shields.io/badge/Raspberry_Pi-FilMaNH_Station-2A59D6?style=for-the-badge" alt="FilMaNH Station for the Raspberry Pi"></a>
  <img src="https://img.shields.io/badge/iPhone-soon_on_the_App_Store-555?style=for-the-badge" alt="iPhone: soon on the App Store">
</p>

<p align="center">
  <a href="https://ko-fi.com/filmanh"><img src="https://img.shields.io/badge/Support_FilMaNH-Ko--fi-FF5E5B?style=for-the-badge" alt="Support FilMaNH on Ko-fi"></a>
</p>

## What it's for

With several spools and an AMS it's easy to lose track: What's loaded where? How much is left? Is it enough for the
next print? FilMaNH follows your printers on your home network and, after every print, books the usage off the right
spool – from the print file, including the purge when changing colours. Your stock stays right without entering
anything after each print.

## How it works

1. **Add spools** – from the catalog with more than 7,000 filaments, by EAN scan or with the link to the product page.
   FilMaNH recognises Bambu spools with RFID and Snapmaker spools with a chip by itself when you load them.
2. **Print a label and load the spool** – every spool gets a number and a label with a QR code. When it's in the AMS,
   FilMaNH asks once which spool it is.
3. **Print** – at the end of every print, FilMaNH books the usage per spool. If the computer was off, it catches up on
   the next start.
4. **Keep track** – printers and AMS as they look, with live view, remaining amounts, cost per print, notices for the
   wrong material or filament left open too long, statistics and a shopping list.

> [!NOTE]
> FilMaNH reads from the printers. Bambu Lab and the Snapmaker U1 need neither LAN-only mode nor developer mode;
> Anycubic, the Elegoo Centauri Carbon 2 and usually Flashforge only work in LAN mode. On the printer it only switches
> the chamber light, on click or as you set it, and on some printers the camera for the live view. It deletes files on
> the printer's storage only when you confirm.

## Features

<table>
<tr>
<td width="50%" valign="top">

<img src="handbook/images/01-uebersicht.png" alt="Overview">

### Overview and notices

- All printers with the current print, time left and print hours – with their AMS as a picture, spools in their colour
- **Live view** of the printer camera on click
- Notices with the matching action: wrong material or different colour in a slot (assign right away or add a new
  spool), unassigned spool, filament open too long, spools almost empty, maintenance due
- Recent prints, with cost

</td>
<td width="50%" valign="top">

<img src="handbook/images/11-drucker-ams.png" alt="Printer with AMS">

### Printers and AMS

- Find printers on the network, take the access code from Bambu Studio or OrcaSlicer
- **Snapmaker U1:** the four toolheads with their spools, no access code needed; if the U1 switches to another head by
  itself when a spool runs out, the usage is deducted from both spools
- AMS, AMS 2 Pro and AMS HT as a picture: spools in their real colour, material, humidity, temperature, drying with time
  left
- **Snapmaker U1 with Extended firmware (paxx12):** smooth live view, Spoolman spool per toolhead, assign spools to
  the toolheads via NFC tags
- **Experimental:** Klipper printers via Moonraker (e.g. Qidi, Sovol, Voron – also with Happy Hare, AFC or QIDI Box),
  Creality (K1, K2 with CFS, Hi, Ender-3 V3, K3), Prusa via PrusaLink (MK4/MK4S, MK3.5/3.9, MINI, XL, CORE One),
  Anycubic (Kobra 3, 4, S1 and X with ACE), Elegoo (Centauri Carbon and Centauri Carbon 2 with Canvas) and Flashforge
  (Adventurer 5M, AD5X, Creator 5, Guider 4)
- Live view: video on H2, X1 and P2S, continuous still images on P1 and A1; smooth on the Snapmaker U1 with Extended
  firmware, otherwise still images
- Pop out the live view: its own window without a title bar, freely resizable, optionally always on top
- Humidity history of the last 7 days, total print hours per printer
- H2C and H2D with two nozzles: AMS and external spools per nozzle
- At print start: wrong material, different colour, spool won't last, abrasive filament on a soft nozzle
- Maintenance plan per printer by print hours or time
- Switch the chamber light, optionally off automatically after the print
- Printer storage: view and clean up camera recordings, timelapses and print files

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="handbook/images/06-spule.png" alt="Spool">

### Spools

- Remaining amount, price, shop, location, rating and history for every spool
- Weighing makes the stock exact – FilMaNH learns the deviation per filament from it
- **USB scale** on the computer (e.g. Dymo M5): the weight is filled in when weighing and for new spools
- Notice when filament has been open too long (PETG after 30 days, TPU after 14, PA and PC after 7)
- Filter by state, material, brand and location; sort by fill level, name, brand and more
- Catalog with the newest Bambu Studio profiles and your own filament presets from Bambu Studio and OrcaSlicer
- More than 80 filament colours to choose from, also multicolour and gradient

</td>
<td width="50%" valign="top">

<img src="handbook/images/15-druck.png" alt="Print with cost">

### Prints and cost

- Usage per slot from the print file, with purge waste (prime tower included); for a cancelled print only up to the
  layer reached
- Cost per print, net and gross: material, electricity and machine time (from purchase price and service life);
  12 currencies, VAT preset per country
- Projects: group prints per job, with a selling price from costs, labour and markup
- History with image, 3D view, timelapse and your own photos – also per project
- Keep the print file and open it in the slicer; models with all prints, cost and success rate

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="handbook/images/09-etiketten.png" alt="Labels">

### Labels

- Number, colour, brand, date opened and QR code; optionally print temperature, location, purchase date, price
- Brother QL via USB directly, no driver needed (Mac); any system printer for rolls and A4/Letter sheets
- **Missing labels** prints exactly the new spools
- **NFC tags** in OpenSpool format: the Android app writes and reads them, FilMaNH also shows the content as a QR
  code for other NFC apps

</td>
<td width="50%" valign="top">

<img src="handbook/images/19-auswertung.png" alt="Statistics">

### Statistics and shopping

- Cost per month (a click shows the days), where the money goes, comparison with the previous period
- Purge waste, colours, when you print, utilisation per printer, waste and cancellation reasons
- Humidity and failed prints, slicer estimate vs. reality, stock value and shelf warmers
- **Check print file:** Is there enough filament, what will the print cost?
- Minimum stock per filament: shopping list with shop and last price
- Reach based on usage: what will run out in the coming weeks

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="handbook/images/43-auftraege.png" alt="Orders">

### Orders and invoices

- For anyone who sells prints, with a business in Germany or Austria; only appears once a company is entered
- Orders with delivery date, production per project and delivery status; customers with their own file and follow-ups
- Quotes, order confirmations, delivery notes and invoices on your own letterhead, plus recurring invoices
- Every invoice is also an **e-invoice** (ZUGFeRD)

</td>
<td width="50%" valign="top">

<img src="handbook/images/54-steuer.png" alt="Tax">

### Payments, expenses and tax

- Import bank statements (CAMT, MT940, CSV) and match them to invoices; open items, early payment discount, reminders
  with default interest
- Incoming invoices with due dates, revenue and contribution margin
- Figures for the VAT return, EC sales list and OSS; nothing is submitted, you do that in ELSTER or FinanzOnline
- Export for your accountant (DATEV too) and archive for tax audits

</td>
</tr>
</table>

## On your phone

<p align="center">
  <img src="handbook/images/android-drucker.png" width="220" alt="Phone: printers with AMS">
  <img src="handbook/images/android-spule.png" width="220" alt="Phone: spool">
  <img src="handbook/images/android-bearbeiten.png" width="220" alt="Phone: edit spool">
</p>

Scan spools, put them in slots, weigh, photograph and edit them, printers and AMS as pictures, live view and light,
history with deducting, projects, labels and shopping list, plus viewing invoices, orders and customers and recording
payments – together with FilMaNH on your computer or the station, on your home network and encrypted, plus a widget with the running prints and a notification when a print is finished. The **Android** app is available for download below; the **iPhone** app is coming soon to the
App Store. Guides: [Android](handbook/android.md) · [iPhone](handbook/iphone.md)

## Next to the printer: FilMaNH Station

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH-Station/blob/main/README.en.md"><img src="https://raw.githubusercontent.com/NikolausH76/FilMaNH-Station/main/fotos/station-start.jpg" width="480" alt="FilMaNH Station in its printed case"></a>
</p>

A Raspberry Pi with a 7-inch touch display, a scale and a label printer right next to the printers: put the spool on
the scale, tap, and the remaining amount is right again. Add new spools, print labels, keep an eye on printers and
cameras. The station works together with FilMaNH on the computer or on its own, and can also be the main device.
Ready-made image and a case to print: [FilMaNH Station](https://github.com/NikolausH76/FilMaNH-Station/blob/main/README.en.md)

## Download

| System | Download |
|---|---|
| **macOS** · Apple Silicon and Intel, notarized by Apple | [Releases](https://github.com/NikolausH76/FilMaNH/releases/latest) → `FilMaNH_…_universal.dmg` |
| **Windows** · 10 and 11, 64-bit | [Releases](https://github.com/NikolausH76/FilMaNH/releases/latest) → `FilMaNH_…_x64-setup.exe` |
| **Android** · Android 9 or later | **[FilMaNH-Android.apk](https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Android.apk)** · [How to install](handbook/android.md#1-installing) |
| **iPhone** | coming soon to the App Store |
| **Raspberry Pi** · FilMaNH Station | [Image, case and instructions](https://github.com/NikolausH76/FilMaNH-Station/blob/main/README.en.md) |

<img src="handbook/images/android-download.png" width="140" alt="QR code: download the Android app"><br>
<sub>Android app: scan with your phone</sub>

The program on your computer announces new versions itself and installs them with one click.

**Languages:** Deutsch, English, Español, Français, Italiano, Nederlands, Polski – on the computer and on the phone.

**Requirements:** Bambu Lab printers or a Snapmaker U1 on the same network as the computer (tested with A1 mini, P2S,
H2C and Snapmaker U1). FilMaNH takes the access code from Bambu Studio or OrcaSlicer; otherwise you find it on the
printer under **Settings › WLAN**. The Snapmaker U1 needs none. Experimentally also printers with Klipper and from
Creality, Prusa, Anycubic, Elegoo and Flashforge. What to set on them, for example LAN mode, is in the user guide under
[Other printers](handbook/README.md#other-printers-experimental).

## User guide

**[User guide with screenshots](handbook/README.md)** – installation, setup and all features. Also right inside the
app under **Settings › Help** (F1), in all 7 languages.
For the phones: [Android](handbook/android.md) · [iPhone](handbook/iphone.md)

## Privacy

All data stays on your computer – no account, no ads, no analytics. FilMaNH only goes online for updates and the
filament catalog (both on GitHub), for a shop link you paste or scan with your phone and, on click, for
checking a VAT ID with the EU. It only connects to Spoolman if you set that up. More:
[privacy statement](DATENSCHUTZ.md)

## Built in, but not yet tested

These features are already in the program but haven't been tried on real hardware yet – the matching device is
missing or the situation hasn't come up. If you use them, a short [report](https://github.com/NikolausH76/FilMaNH/issues)
helps.

- **AMS HT** as a unit of its own
- **Bambu H3C and P3C** with AMS 3H and AMS 3P (built from data recorded by H3C users)
- **Live view on X1, P1 and P2S** (tested with H2C, A1 mini and Snapmaker U1)
- **Labels on Windows** printed directly to a system printer
- **USB scale on Windows** (tested on the Mac)
- **NFC tags with the iPhone app** (checked with the Android app on a real tag, as well as assigning them on the
  Snapmaker U1)
- **Drying in the AMS 2 Pro and AMS HT:** the loaded spools count as dried afterwards – not if drying was stopped
  before half the time
- **Spool change during a print:** AMS backup spool or swapped by hand – usage is split between both spools at that
  layer
- **Print without a print file** (e.g. H2 without a USB drive): enter the usage per spool, with a suggestion from the
  RFID reading
- **Snapmaker U1:** switching to another head because a spool ran out (auto refill), catching up from the print
  history, and the Extended firmware with login – checked in the simulator. Capturing and deducting prints works on
  the device, with the original and the Extended firmware.
- **Spoolman on the Snapmaker U1** (Extended firmware): taking over the spool per toolhead from Spoolman
- **Klipper, Creality, Prusa, Anycubic, Elegoo and Flashforge:** built from the sources of open projects and checked in
  the simulator, not yet on a real device
- **OrcaSlicer:** taking over access codes, print files, filament presets and recently opened projects
- **Projects in the phone apps:** checked in the simulator and emulator, not yet on a real phone

## Support

FilMaNH is free and will stay free. If you like, support its development with a coffee on
[Ko-fi](https://ko-fi.com/filmanh): first the Apple developer account for Mac and iPhone, then new printers so more brands
can be added.

## Questions and bugs

Please open an [issue](https://github.com/NikolausH76/FilMaNH/issues).

---

© 2026 N. Hass. Kostenlos nutzbar, alle Rechte vorbehalten; der Quellcode ist nicht öffentlich.
*Free to use, all rights reserved; the source code is not public.* ([Lizenz / License](LICENSE.txt))

FilMaNH ist ein unabhängiges Projekt und mit keinem Druckerhersteller verbunden. Es nutzt die lokalen Schnittstellen
der Drucker, bei Bambu Lab das inoffizielle lokale Protokoll. *FilMaNH is an independent project and not affiliated
with any printer manufacturer. It uses the printers’ local interfaces, for Bambu Lab the unofficial local protocol.*
