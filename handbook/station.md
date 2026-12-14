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

Choose at the top of the **Settings**:

- **Standalone:** The station connects to the printers itself, tracks the prints and keeps the inventory. No computer
  is needed. Phones pair with the station.
- **With computer:** FilMaNH on the computer is the main device; the station shows and edits its inventory. On the
  computer, turn on **Allow station** under Settings › Station, then choose the computer on the station and confirm the
  code.

If the station runs standalone, FilMaNH on the computer can still show it: the station is then the main device (see
[Settings › Station](README.md#14-settings) in the handbook for the computer).

## 2. Home

The tiles lead to **Weigh**, **New spool**, **Label**, **Spools**, **Printers**, **History**, **Projects** and – when
invoices are set up – **Sales**. The top bar shows the connection and, when connected, the scale and the label
printer; the settings are on the right. **… to do** collects what is pending: prints not yet booked, spools without a
price, differences in the AMS, maintenance that is due and filament that should be dried.

The clock is in the top right corner of every page. After three minutes without a touch the idle screen appears:
running prints large, otherwise clock and weather (place under **Sounds and appearance**). Behind them the weather is
shown as a moving picture – sun, clouds, fog, rain, snow, thunderstorms – above a landscape that changes with the
seasons; before Christmas it gets more festive every day, and there are fireworks on New Year's Eve and New Year's
Day. Without a running print it goes dark after an hour (**Screen off** under **Sounds and appearance**); a tap wakes
the station.

## 3. Weighing and spools

- **Weigh:** Put the spool on the scale, identify it with the scanner or **Choose spool**, then **Apply**. The station
  uses the empty weight of the spool; if it is missing, it says so.
- **New spool:** from the catalog, by barcode (EAN) or with a shop link (scanner or phone).
- **Label:** prints the label of a spool – directly on a Brother QL or on the printer chosen under **Label printer**.
- **Spools:** inventory with search, filters by state, material, brand and location, archive. A spool shows photos and
  bookings; edit, mark as dried, archive and delete it there.

## 4. Printers

On the left, the selected printer is shown large: picture, the current print with progress and remaining time, spools
in the AMS. On the right are all printers, printing ones first; tap one to select it. **Details** leads to AMS slots
with spools, chamber light, printer storage, maintenance and printer settings. **Live view** shows the camera, with
the same selection at the side. **Show all printers** shows all live views at once. **Check print file** tells you
before printing whether the spools are enough and what it costs – with files from Bambu Studio on the computer or from
a USB stick.

The usage of a print is booked automatically. Only when no spool fits does it stay under **Open** in the history and
wait for you to choose the spool.

## 5. History, models and statistics

- **History:** **Open** shows what is not booked yet; **All** with search, filter (period, printer, result, material),
  gross/net and CSV to a USB stick.
- **Models:** prints per model with costs, material and success rate; rename and merge.
- **Statistics:** key figures, costs per month (tap a month: per day), where the money goes, models, colors, when you
  print, reasons for cancelling, humidity, estimate and reality, stock – filterable per printer.

## 6. Projects and sales

- **Projects:** costs per project from prints and purchased parts; create, enter working time, quantity and markup,
  close.
- **Sales:** **Invoices** with open, overdue and received, **Record payment**, as PDF to a USB stick; **Quotes**,
  **Customers** and **Revenue** as on the computer.

## 7. Settings

- **Costs** and **Tracking** apply on the main device.
- **Print files from the computer** (standalone): FilMaNH on the computer brings the print files from Bambu Studio to
  the station.
- **Backups** (SD card and USB stick), **Export and import**, **Spoolman**, **Phones and computers**.
- **Sounds and appearance:** sounds for “done” and “error” on or off, volume, your own sounds from a USB stick; light
  or dark; **Weather** (place for the idle screen, data from Open-Meteo.com) and **Animation** matching the weather;
  **Screen off** after 15 minutes to 2 hours or **Never**.
- **Label printer:** Brother QL via USB or another printer (such as a Dymo LabelWriter, a Zebra or a network printer)
  with a label roll or an A4/US Letter sheet, as on the computer; for sheets **Start at label**.
- Update the filament **Catalog**, add and set up **Printers**.
- At the bottom: Wi-Fi, country and time zone, rotate the screen, version and updates, **Restart** and **Shut down**.

## 8. USB stick

What the station writes to a stick goes into the folder `FilMaNH-Station`: backups, export (JSON), history (CSV),
documents (PDF). It reads print files to check, JSON exports to import (standalone only) and your own sounds.

## 9. Computer only

Writing quotes and invoices, reminders, cancelling, creating and editing customers, company and letterhead, DATEV,
attaching source files to models and opening them in Bambu Studio. The station shows the buttons for these and tells
you where it works when you tap them: on the paired computer or – without a computer – with a QR code to the free
FilMaNH for Mac and Windows.
