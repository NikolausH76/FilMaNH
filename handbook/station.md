# FilMaNH Station – Handbook

*[Deutsch](../handbuch/station.md) · English · [Handbook for the computer](README.md)*

The FilMaNH Station is a touch display with a scale and a label printer next to your printers. It works on its own or
together with FilMaNH on your computer and can do the same in both cases. Image, case and parts list:
[FilMaNH-Station](https://github.com/NikolausH76/FilMaNH-Station).

1. [Modes](#1-modes)
2. [Home](#2-home)
3. [Weighing and spools](#3-weighing-and-spools)
4. [Printers](#4-printers)
5. [History, models and statistics](#5-history-models-and-statistics)
6. [Projects and sales](#6-projects-and-sales)
7. [Settings](#7-settings)
8. [USB stick](#8-usb-stick)
9. [Computer only](#9-computer-only)

---

## 1. Modes

Choose at the top during setup, later in the **Settings** under **Computers and phones** › **Main device**:

- **This station:** The station connects to the printers itself, tracks the prints and keeps the inventory. No
  computer is needed. Phones pair with the station.
- **Computer:** FilMaNH on the computer is the main device; the station shows and edits its inventory. On the
  computer, turn on **Allow station** under Settings › Station, then choose the computer on the station and confirm
  the code.

If the station is the main device, FilMaNH on the computer can still show it (see
[Settings › Station](README.md#15-settings) in the handbook for the computer).

### Without a display

With no screen connected, the station runs without a user interface and is the main device itself. You operate it with
FilMaNH on the computer (Mac or Windows, version 2.1.5 or later).

1. Write the image to the SD card, connect the network cable and power, and wait a few minutes.
2. In FilMaNH, click **Search for station** under Settings › Station. It is listed as **new, no display**. If it is not
   found, enter its **IP address** from your router.
3. Click **Set up**, then **Transfer**. No code is needed; language and time zone come from the computer.
4. For Wi-Fi, click **Choose Wi-Fi …** there, then unplug the cable.

- A new station accepts only the first computer, so set it up right after connecting it.
- **Computer lost:** On the SD card, create an empty file `filmanh-neu-koppeln` in the `bootfs` drive and start the
  station. It then accepts a computer once more; its data stay.
- If the station gets its data from a computer as the main device, it needs a display.
- If you connect a screen, the user interface starts by itself.
- Scale, label printer and NFC reader on the station need a display. Without one, use the computer or phone.

## 2. Home

The tiles lead to **Weigh**, **New spool**, **Label**, **Spools**, **Printers**, **History**, **Models**, **Projects** and – when
invoices are set up – **Sales**. The top bar shows the scale and the label printer when connected; a dot shows whether
the paired computer is connected (green) or not (red). The settings are on the right.
The symbol on the far right opens **Shut down** and **Restart**; shut down first, then unplug. **… to do** collects what is
pending: prints not yet booked, spools without a price, differences in the AMS, maintenance that is due and filament
that should be dried.

**Customize the home screen:** press and hold a tile, then move it or hide it with the minus. Hidden tiles wait at the
bottom and come back with a tap. **Reset** restores the usual order, **Done** finishes. Also under **Settings › Display
and weather › Home screen**.

The clock is in the top right corner of every page. After three minutes without a touch the idle screen appears:
running prints large, otherwise clock and weather (place under **Display and weather**). Behind them the weather is
shown as a moving picture – sun, clouds, fog, rain, snow, thunderstorms – above a landscape that changes with the
seasons; before Christmas it gets more festive every day, and there are fireworks on New Year's Eve and New Year's
Day. With a place chosen, a line below the date shows how many metres of filament are left to print to HQ 49504;
everything ever printed counts, and after that it's back home. Without a running print it goes dark after an hour
(**Screen off** under **Display and weather**) and saves power; on Touch Display 2 the backlight turns off too. The
station keeps recording prints; a tap wakes it.

## 3. Weighing and spools

- **Weigh:** Put the spool on the scale, identify it with the scanner or **Choose spool**, then **Apply**. The station
  uses the empty weight of the spool; if it is missing, it says so. Without a scale on the station, tap the weight and
  enter the **Weight with spool**.
- **New spool:** from the catalog, by barcode (EAN) or with a shop link (scanner or phone). With **Opened**, the
  weight comes from the scale or is typed in, as **Weight with spool** or **Remaining now**. A corrected empty weight
  also applies to further spools of this filament. If the colour is not in the catalog, tap **Other color**. Later you
  can change the colour in the spool: tap the pencil, then **Color**.
- **Label:** prints the label of a spool – directly on a Brother QL or on the printer chosen under **Label printer**.
  **Remaining** also prints how much is currently left on the spool.
- **Spools:** inventory with search, filters by state, material, brand and location, archive. A spool shows photos and
  bookings; edit, mark as dried, archive and delete it there. **Clear** under **Filter** shows all spools on a clear
  spool, so you can see how much is left on cardboard spools, too.

### NFC reader

With an NFC reader the station recognizes a spool by its tag. The PN532 module (V3) works, connected to the pin header
of the Raspberry Pi. On the module, set switch 1 to ON and switch 2 to OFF (I²C), shut down the station and unplug it,
then connect:

| PN532 | Raspberry Pi |
|---|---|
| VCC | Pin 1 (3.3 V, not 5 V) |
| SDA | Pin 3 |
| SCL | Pin 5 |
| GND | Pin 9 |

The Raspberry Pi Touch Display 2 fits next to it: its power cable goes on the outer row, red on pin 2 and black on pin
6.

Then, in the **Settings** under **System**, set **NFC reader** to **On**; it shows **connected** below. If it says
**NFC reader is stuck**, turn the station off and unplug it briefly. If that does not help, check the cables.

- **Read:** Hold the tag to the reader – the spool opens. When weighing or printing a label, it selects the spool.
- **Write:** In the spool, tap **NFC** and hold the tag to the reader until **Tag written** appears. You need an
  NTAG215 or larger. The content is the same as with the phone apps (OpenSpool). The station then asks for a second
  tag for the other side; **Just one** leaves it at one. The number of tags is shown next to the spool’s weight. Tap
  it to see or remove them. Under **New spool**, **Create and write NFC** creates the spool and writes its tag right
  away.
- **Unknown tag:** Under **Which spool is this?**, tap a spool to assign the tag. A blank tag is written right away.
- **New original spool** (Bambu Lab, Snapmaker): Tap **New spool** and **NFC**, then hold the spool to the reader.
  Brand, material, color and filament weight come from the built-in chip. The station then asks for the other side,
  because each side has its own chip. You can also simply hold an unknown spool to the reader and tap **Create new
  spool**.
- **Built-in chips** can also be assigned to an existing spool, but not written. The Bambu Lab AMS only recognizes its
  own.
- **Bambu spools on the Snapmaker U1** with the Extended firmware are assigned to the right toolhead automatically
  once the station knows both sides.
- **Remove:** In the spool, tap the pencil, then tap the tag's ID twice.

If the computer is the main device, it needs FilMaNH 2.1.1 or later for assigning and writing.

## 4. Printers

On the left, the selected printer is shown large: picture, the current print with progress and remaining time, spools
in the AMS. On the right are all printers, printing ones first; tap one to select it. **Details** leads to AMS slots
with spools, chamber light, printer storage, maintenance and printer settings. **Live view** shows the camera, with
the same selection at the side. **Show all printers** shows all live views at once. **Check print file** tells you
before printing whether the spools are enough and what it costs – with files from Bambu Studio or OrcaSlicer on the
computer or from a USB stick.
If a printer has nozzles of different sizes, the size is shown at the slot, e.g. “7 · ⌀ 0.6”.

**Enlarging:** Two fingers enlarge the live view, one finger then moves the visible part. Tap twice to zoom in and back
out. Every other page can be enlarged the same way. In the 3D view, one finger turns the model, two fingers zoom and
move it.

Which printers work and what to set on them is in the computer manual under [Snapmaker U1](README.md#snapmaker-u1) and
[Other printers](README.md#other-printers-experimental). On some brands the station turns the camera on for the live
view and off again afterwards.

The usage of a print is booked automatically. Only when no spool fits does it stay under **Open** in the history and
wait for you to choose the spool.

### Print plan

**Print plan** on the home page shows what is up next on each printer and whether the filament is loaded; **All**
shows the whole plan. **Plan a print** leads to **Check print file**: choose a file, then **Schedule** with
**Quantity**, **Finish by** and **Order**. **Note it** notes a print by name only. Tap a print to move it to another
matching printer, tick it off, edit or remove it. How prints are spread is explained under [Print
plan](README.md#8-print-plan) in the computer handbook.

## 5. History, models and statistics

- **History:** **Open** shows what is not booked yet; **All** with search, filter (period, printer, result, material),
  gross/net and CSV to a USB stick.
- **Models:** the catalog of your print models with their previews. Search or filter by **Favorites**, **Want to print**,
  **Enough filament** and collection; a model shows its files, prints, costs and success rate, **Schedule** puts it into
  the print plan. If a 3D file has errors, it says so, e.g. “3 holes”; repairing is done on the computer. Rename and merge right here; add and sort models on the computer ([Models](README.md#11-models) in the
  computer handbook).
- **Statistics:** key figures, costs per month (tap a month: per day), where the money goes, models, colors, when you
  print, reasons for cancelling, humidity, estimate and reality, stock – filterable per printer.

## 6. Projects and sales

- **Projects:** costs per project from prints and purchased parts; create, enter working time, quantity and markup,
  close.
- **Sales:** **Orders** by delivery date with key figures, production per project, delivery progress and documents;
  set the **Status** by hand or let it follow the documents. **Invoices** with open, overdue and received, **Record
  payment**, as PDF to a USB stick; **Quotes**, **Customers** with activities, contact persons and **Follow-ups** to
  tick off, and **Revenue** as on the computer. If the station is the main device, it creates due recurring invoices
  itself.
- **Items** (under **Sales**): stock, storage place and minimum stock. **Track stock** turns it on per item, then **Put in
  stock**, **Take out** or **Count**; the **History** has **Undo**. **Label** prints the sign for the bin, **Reprint**
  schedules the print. Scanning the label opens the item. Orders show for each line how much is in stock, where it is and
  what is still missing. Items are created on the computer.

## 7. Settings

The sections are on the left with their current state; they are used right there on the right:

- Add and set up **Printers**.
- **Display and weather:** light or dark, **Colors** (**Colorful** or **Neutral**, with symbols and cards without a color
  of their own), **Spool look** (**Original** or **Clear**), **Brightness** (Touch Display 2), **Rotate screen 180°**; for the idle screen
  **Weather** (place, data from Open-Meteo.com), **Animation** matching the weather and **Screen off** after 15 minutes
  to 2 hours or **Never**; with **Also while printing** it turns off during a print too. **Home screen** › **Customize**
  and **Your logo** (from a USB stick, or in FilMaNH on the computer under **Settings › Station**): it appears in the
  header and on the idle screen.
- **Sounds** for “done” and “error” on or off, volume, output, your own sounds from a USB stick.
- **Costs** and **Tracking** apply on the main device.
- **Label printer:** Brother QL via USB or another printer (such as a Dymo LabelWriter, a Zebra or a network printer)
  with a label roll or an A4/US Letter sheet, as on the computer; for sheets **Start at label**.
- **Computers and phones:** switch the **Main device**, paired devices, **Pair phone**. If FilMaNH on the computer
  uses the station as its main device, it brings the print files from Bambu Studio and OrcaSlicer by itself; otherwise
  a computer can be paired for this under **Print files from the computer**.
- **Data:** **Backups** (SD card and USB stick, when the station is the main device), **Export and import**,
  **Spoolman**, update the filament **Catalog**. As the main device the station fetches the new catalog by itself once a
  week.
- **System:** Wi-Fi, country and time, language, **NFC reader**, updates, **Restart** and **Shut down**.

## 8. USB stick

What the station writes to a stick goes into the folder `FilMaNH-Station`: backups, export (JSON), history (CSV),
documents (PDF) and the diagnostics for a problem report (TXT, under **Data** › **Export and import**). It reads print
files to check, JSON exports to import (when the station is the main device), your own sounds and
your logo.

## 9. Computer only

Writing quotes and invoices, reminders, cancelling, creating and editing customers, items and orders,
delivery notes and invoices from an order, expenses, recurring invoices, tax and archive, company and letterhead,
DATEV, attaching source files to models and opening them in the slicer, repairing broken 3D models. The station shows the buttons for these and
tells you where it works when you tap them: on the paired computer or – without a computer – with a QR code to the
free FilMaNH for Mac and Windows.
