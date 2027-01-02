# All features

[← Back to the start page](README.md) · [Deutsch](FUNKTIONEN.md)

## Overview and notices

<img src="handbook/images/01-uebersicht.png" alt="Overview">

- All printers with the current print, time left and print hours – with their AMS as a picture, spools in their colour
- **Live view** of the printer camera on click
- Notices with the matching action: wrong material or different colour in a slot (assign right away or add a new
  spool), unassigned spool, filament open too long, spools almost empty, maintenance due
- Recent prints, with cost
- **Notifications your way:** problems with the reason, finished, pause coming up, first layer done, halfway, bed cooled down,
  spool will run out or almost empty, AMS too humid, drying finished, maintenance due – for each one on the computer, on the
  phone or not at all; if you like, also while the phone app is closed (via the free app ntfy)
- **Did it turn out well?** Count a print as waste with one click when it's done; without an answer it counts as good
- **Customize the overview:** move, hide and bring back cards, take pages you don't need out of the sidebar
- Light and dark, **colourful** or **neutral**, 7 languages, guided voice tour on first start (German and English)

## Printers and AMS

<img src="handbook/images/11-drucker-ams.png" alt="Printer with AMS">

- Find printers on the network, take the access code from Bambu Studio or OrcaSlicer
- **Printer not connected?** FilMaNH checks why and tells you what helps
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
- **Cameras:** all printers on one page, also full screen, plus your own network cameras (RTSP, MJPEG or JPEG)
- Pop out the live view: its own window without a title bar, freely resizable, optionally always on top
- **Temperatures:** nozzle, bed and chamber with their history since the start of the print, both nozzles on H2D and H2C
- Humidity history of the last 7 days, total print hours per printer
- H2C and H2D with two nozzles: AMS and external spools per nozzle
- At print start: wrong material, different colour, spool won't last, abrasive filament on a soft nozzle
- Maintenance plan per printer by print hours or time
- Switch the chamber light, optionally off automatically after the print
- Printer storage: view and clean up camera recordings, timelapses and print files

## Spools

<img src="handbook/images/06-spule.png" alt="Spool">

- Add spools from a catalog with more than 7,000 filaments, by EAN scan or with the shop link
- In 3D on the manufacturer's own spool, or all on a clear one if you prefer
- Remaining amount, price, shop, location, rating and history for every spool
- Weighing makes the stock exact – FilMaNH learns the deviation per filament from it
- **Change several spools at once:** location, labels, dried, archive, shop and price
- **USB scale** on the computer (e.g. Dymo M5): the weight is filled in when weighing and for new spools
- Notice when filament has been open too long (PETG after 30 days, TPU after 14, PA and PC after 7)
- Filter by state, material, brand and location; sort by fill level, name, brand and more
- The catalog also knows the newest Bambu Studio profiles and your own filament presets from Bambu Studio and OrcaSlicer
- More than 80 filament colours to choose from, also multicolour and gradient
- **From a list:** import spools from Excel, Numbers, Spoolman or Bambuddy as CSV, with a preview; also save them as CSV
- **Spoolman:** keep spools and usage in sync in both directions, or import them once

## Prints and cost

<img src="handbook/images/15-druck.png" alt="Print with cost">

- Usage per slot from the print file, with purge waste (prime tower included); for a cancelled print only up to the
  layer reached
- If the printer does not hand over the print file, the details from the same earlier print are used (Bambu Lab).
  Otherwise you enter the usage yourself, on the computer, at the station or on the phone
- Cost per print, net and gross: material, electricity and machine time (from purchase price and service life);
  12 currencies, VAT preset per country
- **More accurate print times:** FilMaNH learns from your prints how long they really take
- The running print in 3D: the layer being printed glows. If it finishes while you watch, it builds up once more as
  a timelapse
- Projects: group prints, with bought-in parts, photos and a selling price from costs, labour and markup
- History with image, 3D view, timelapse and your own photos – also per project
- Keep the print file and open it in the slicer

## Print plan

<img src="handbook/images/57-druckplan.png" alt="Print plan">

- Plan print files from Bambu Studio or OrcaSlicer with quantity, deadline and order, or just note them for later
- Assigns prints to the matching printers, taking quiet time, delivery date and loaded filament into account
- Timeline for all printers: move prints with the mouse, even to another matching printer
- Shows whether there is enough filament for all planned prints
- Recognises started prints and ticks them off; after each print, the notification names the next one
- FilMaNH only plans, prints are started in the slicer or at the printer

## Models

<img src="handbook/images/17-modelle.png" alt="Model catalog">

- All your print models in one place: drop in a folder, FilMaNH reads 3MF, STL, STEP and OBJ and picks up new files by
  itself. The files stay where they are
- Print time, weight and cost for sliced files, and whether there is enough filament; plan a print with one click
- Collections, tags, favourites, a list of what you want to print, notes and a link to the source
- Every model with all its prints, cost and success rate
- **Find duplicate models:** identical files and identical shapes; extra files go to the trash with a click, or entries are
  merged
- **Repair broken models:** FilMaNH finds holes and other errors in STL and 3MF, shows before and after and saves a repaired
  copy. All on your computer, nothing is uploaded

<img src="handbook/images/18b-reparieren.png" alt="Repairing a model, before and after">

## Labels

<img src="handbook/images/09-etiketten.png" alt="Labels">

- Number, colour, brand, date opened and QR code; optionally amount left, print temperature, location, purchase date, price
- Brother QL via USB directly, no driver needed (Mac); any system printer for rolls and A4/Letter sheets
- **Missing labels** prints exactly the new spools
- **Print from your phone:** on any printer set up on the computer
- **NFC tags** in OpenSpool format: the phone apps write and read them, also right after adding a spool. FilMaNH also shows
  the content as a QR code for other NFC apps
- **OpenPrintTag:** hold your phone to a spool with this chip, e.g. from Prusament, and FilMaNH adds it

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
- **Finishing steps:** remove supports, sand, check, pack – tick them off for each item, on the computer, at the station and
  on your phone
- **Dates in your calendar:** delivery date, follow-up and invoice with one click, on the computer and on your phone
- Time tracking with a stopwatch, and planned against actual cost: was the order worth it?
- Quotes, order confirmations, delivery notes and invoices on your own letterhead, plus down payment, partial, final,
  collective and recurring invoices
- Every invoice is also an **e-invoice** (ZUGFeRD)
- Send e-mails straight from FilMaNH through your own mailbox, with text templates

## Items and stock

<img src="handbook/images/63-artikel-bestand.png" alt="Item with stock">

- Items with price, volume prices, cost and margin, created from a project if you like
- **Stock and storage place:** finished prints go into stock by themselves, delivery notes and invoices take them out
- When stock runs low, FilMaNH suggests a reprint and plans it
- Orders show what is in stock, where, and what is still missing
- Labels with price, storage place, QR code and barcode; a scan opens the item

## Payments, expenses and tax

<img src="handbook/images/54-steuer.png" alt="Tax">

- Import bank statements (CAMT, MT940, CSV) and match them to invoices; open items, early payment discount, reminders
  with default interest
- SEPA direct debits and bank transfers as a file for online banking
- Incoming invoices with due dates, e-invoices are read in; revenue and contribution margin
- Figures for the VAT return, EC sales list and OSS; nothing is submitted, you do that in ELSTER or FinanzOnline
- Export for your accountant (DATEV too) and archive for tax audits

## Phone, station and more

- **Apps for Android and iPhone** (iPhone as a beta): scan, assign, weigh and add spools, printers with live view,
  notifications and widget, history, print plan, projects, models, items, orders and invoices. All in the handbook:
  [Android](handbook/android.md) · [iPhone](handbook/iphone.md)
- **[FilMaNH Station](https://github.com/NikolausH76/FilMaNH-Station):** a Raspberry Pi with or without
  a display next to the printer, works with the computer or all on its own
- Automatic backups, updates in the background, all without a cloud or an account
- **Game (alpha)** for long prints, on Mac and Windows

## Built in, but not yet tested

These features are already in the program but haven't been tried on real hardware yet – the matching device is
missing or the situation hasn't come up. If you use them, a short [report](https://github.com/NikolausH76/FilMaNH/issues)
helps.

- **AMS HT** as a unit of its own
- **Bambu H3C and P3C** with AMS 3H and AMS 3P (built from data recorded by H3C users)
- **Live view on X1, P1 and P2S** (tested with H2C, A1 mini and Snapmaker U1)
- **Labels on Windows** printed directly to a system printer
- **USB scale on Windows** (tested on the Mac)
- **Repairing 3D models on Windows** (tested on the Mac)
- **Moving duplicate models to the recycle bin on Windows** (tested on the Mac)
- **Dates in your calendar:** with the Calendar app on the Mac, Outlook and Google Calendar
- **Drying in the AMS 2 Pro and AMS HT:** the loaded spools count as dried afterwards – not if drying was stopped
  before half the time
- **Spool change during a print:** AMS backup spool or swapped by hand – usage is split between both spools at that
  layer
- **Print without a print file** (e.g. H2 without a USB drive): enter the usage per spool, with a suggestion from the
  RFID reading, or the details from the same earlier print – checked in the simulator
- **Detecting the switch “Store Sent Files on External Storage”** (X1, P2S, H2 series): not yet on a real printer
- **Snapmaker U1:** switching to another head because a spool ran out (auto refill), catching up from the print
  history, and the Extended firmware with login – checked in the simulator. Capturing and deducting prints works on
  the device, with the original and the Extended firmware.
- **Klipper, Creality, Prusa, Anycubic, Elegoo and Flashforge:** built from the sources of open projects and checked in
  the simulator, not yet on a real device
- **Notifications, temperature history and connection check:** tested in the simulator, not yet on a real printer; ntfy not yet
  with a real phone
- **Your own network cameras:** not yet with a real camera
- **Spools from a list:** not yet with a real export from Spoolman or Bambuddy
- **OpenPrintTag:** not yet with a real spool
- **OrcaSlicer:** taking over access codes, print files, filament presets and recently opened projects
- **Projects in the phone apps:** checked in the simulator and emulator, not yet on a real phone
