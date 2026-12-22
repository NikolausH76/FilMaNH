# All features

[← Back to the start page](README.en.md) · [Deutsch](FUNKTIONEN.md)

## Overview and notices

<img src="handbook/images/01-uebersicht.png" alt="Overview">

- All printers with the current print, time left and print hours – with their AMS as a picture, spools in their colour
- **Live view** of the printer camera on click
- Notices with the matching action: wrong material or different colour in a slot (assign right away or add a new
  spool), unassigned spool, filament open too long, spools almost empty, maintenance due
- Recent prints, with cost

## Printers and AMS

<img src="handbook/images/11-drucker-ams.png" alt="Printer with AMS">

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

## Spools

<img src="handbook/images/06-spule.png" alt="Spool">

- Remaining amount, price, shop, location, rating and history for every spool
- Weighing makes the stock exact – FilMaNH learns the deviation per filament from it
- **USB scale** on the computer (e.g. Dymo M5): the weight is filled in when weighing and for new spools
- Notice when filament has been open too long (PETG after 30 days, TPU after 14, PA and PC after 7)
- Filter by state, material, brand and location; sort by fill level, name, brand and more
- Catalog with the newest Bambu Studio profiles and your own filament presets from Bambu Studio and OrcaSlicer
- More than 80 filament colours to choose from, also multicolour and gradient

## Prints and cost

<img src="handbook/images/15-druck.png" alt="Print with cost">

- Usage per slot from the print file, with purge waste (prime tower included); for a cancelled print only up to the
  layer reached
- Cost per print, net and gross: material, electricity and machine time (from purchase price and service life);
  12 currencies, VAT preset per country
- Projects: group prints per job, with a selling price from costs, labour and markup
- History with image, 3D view, timelapse and your own photos – also per project
- Keep the print file and open it in the slicer; models with all prints, cost and success rate

## Print plan

<img src="handbook/images/57-druckplan.png" alt="Print plan">

- Plan print files from Bambu Studio or OrcaSlicer with quantity, deadline and order, or just note them for later
- Assigns prints to the matching printers, taking quiet time, delivery date and loaded filament into account
- Timeline for all printers: move prints with the mouse, even to another matching printer
- Shows whether there is enough filament for all planned prints
- Recognises started prints and ticks them off; after each print, the notification names the next one
- FilMaNH only plans, prints are started in the slicer or at the printer

## Labels

<img src="handbook/images/09-etiketten.png" alt="Labels">

- Number, colour, brand, date opened and QR code; optionally print temperature, location, purchase date, price
- Brother QL via USB directly, no driver needed (Mac); any system printer for rolls and A4/Letter sheets
- **Missing labels** prints exactly the new spools
- **NFC tags** in OpenSpool format: the Android app writes and reads them, FilMaNH also shows the content as a QR
  code for other NFC apps

## Statistics and shopping

<img src="handbook/images/19-auswertung.png" alt="Statistics">

- Cost per month (a click shows the days), where the money goes, comparison with the previous period
- Purge waste, colours, when you print, utilisation per printer, waste and cancellation reasons
- Humidity and failed prints, slicer estimate vs. reality, stock value and shelf warmers
- **Check print file:** Is there enough filament, what will the print cost?
- Minimum stock per filament: shopping list with shop and last price
- Reach based on usage: what will run out in the coming weeks

## Orders and invoices

<img src="handbook/images/43-auftraege.png" alt="Orders">

- For anyone who sells prints, with a business in Germany or Austria; only appears once a company is entered
- Orders with delivery date, production per project and delivery status; customers with their own file and follow-ups
- Quotes, order confirmations, delivery notes and invoices on your own letterhead, plus recurring invoices
- Every invoice is also an **e-invoice** (ZUGFeRD)

## Payments, expenses and tax

<img src="handbook/images/54-steuer.png" alt="Tax">

- Import bank statements (CAMT, MT940, CSV) and match them to invoices; open items, early payment discount, reminders
  with default interest
- Incoming invoices with due dates, revenue and contribution margin
- Figures for the VAT return, EC sales list and OSS; nothing is submitted, you do that in ELSTER or FinanzOnline
- Export for your accountant (DATEV too) and archive for tax audits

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
- **Klipper, Creality, Prusa, Anycubic, Elegoo and Flashforge:** built from the sources of open projects and checked in
  the simulator, not yet on a real device
- **OrcaSlicer:** taking over access codes, print files, filament presets and recently opened projects
- **Projects in the phone apps:** checked in the simulator and emulator, not yet on a real phone
