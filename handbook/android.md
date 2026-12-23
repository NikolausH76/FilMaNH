# FilMaNH for Android – Handbook

*[Deutsch](../handbuch/android.md) · English · [Handbook for the computer](README.md)*

The Android app works together with FilMaNH on your computer: scan spools, put them in slots, weigh, photograph and
edit them, view and deduct prints. The data stays on the computer. The phone only connects to it on your home network, encrypted.

1. [Installing](#1-installing)
2. [Pairing](#2-pairing)
3. [Printers](#3-printers)
4. [History](#4-history)
5. [Spools](#5-spools)
6. [New spool](#6-new-spool)
7. [Scan](#7-scan)
8. [Sales](#8-sales)
9. [Settings](#9-settings)
10. [Widget](#10-widget)
11. [FAQ](#11-faq)

---

## 1. Installing

- Android 9 or later.
- On the phone, download **[FilMaNH-Android.apk](https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Android.apk)** – or scan the QR code on the
  [main page](../README.en.md#download) with your phone.
- Open the file. The first time, Android asks whether the browser or the Files app may install apps: allow it, then
  **Install**.
- Updates: install the new APK the same way. Pairing and settings are kept. The app shows **New app version … – tap
  to download** below the top bar as soon as FilMaNH on the computer belongs to a newer app (also in the settings:
  **Download app version …**). Tapping it downloads the APK in the browser. The app itself does not go online for
  this – it learns it from the computer.

On the computer: FilMaNH is running (the window may be closed). Phone and computer are on the same Wi-Fi.

## 2. Pairing

<img src="images/android-start.png" width="240" alt="Start">

1. On the computer in FilMaNH: **Settings › Phone › Show QR code**.
2. On the phone, tap **Pair with computer**, scan the code and confirm with **Pair**. The first time, Android asks for
   camera access: allow it.

If the station is the main device, the QR code is there: **Settings › Computers and phones › Pair phone**.

The phone's camera app can read the code too; the link opens FilMaNH straight to the confirmation.

**Try with sample data** shows the app without a computer, with made-up spools; changes are not saved.

## 3. Printers

<p>
  <img src="images/android-drucker.png" width="240" alt="Printers">
  <img src="images/android-slot.png" width="240" alt="Slot">
  <img src="images/android-live.png" width="240" alt="Live view">
</p>

All printers with picture, connection and the current print with layer and time left. Below, each AMS as a
picture: every spool in its color in its window, the loaded slot marked, a slot with filament but no assigned spool
dashed; under each window the spool number or the reported material. Plus humidity and temperature (while drying, the
time left), then the external spool (left/right with two nozzles, as on H2D and H2C).
On the Snapmaker U1 the four **Heads** appear as tiles **T1** to **T4** instead of an AMS, each with its spool.
If a printer has nozzles of different sizes, the size is shown at the slot, e.g. “7 · ⌀ 0.6”.

When the printer is connected, the camera on its card opens the **Live view**; the bulb switches the chamber light,
also in the live view. If prints are not deducted, **1 print not deducted** or **… prints not deducted** appears at the
top – a tap opens the [History](#4-history).

A slot opens **Which spool is in this slot?** with the assigned spool; **Slot is empty** takes it out. Under **Load
spool** matching spools come first (same material as the printer reports for the slot, then spools not loaded
anywhere), with a search – or **Scan label** and pick the spool by its QR code (an EAN works too if it belongs to
exactly one spool).

If a slot doesn’t match what the printer reports, a notice appears on the printer’s card while it is connected – as on
the computer (see [Matching with the printer](README.md#matching-with-the-printer)): it asks **Which spool is in
there?** and shows what is assigned in FilMaNH and what the printer reports. The buttons are the answers: **#… is in
there**, **Other spool …**, **Choose spool …**, **Yes, taken out** or **Still in there**.

### Print plan

<p>
  <img src="images/android-druckplan.png" width="240" alt="Print plan">
  <img src="images/android-druckplan-druck.png" width="240" alt="Planned print">
</p>

**Print plan** on the printers page shows what is up next on each printer, when it would be done and whether the
filament is loaded. Each printer’s card also shows its next print, and the notification at the end of a print names
it.

Move a print to another matching printer with **Print on**, tick it off with **Mark as printed** or remove it.
**Edit** changes **Quantity**, **Finish by** and **May run overnight** and shows right away when the print would run.
**+** notes a print by name only. Add print files on the computer or at the Station (see [Print
plan](README.md#8-print-plan)).

### Models

<p>
  <img src="images/android-modelle.png" width="240" alt="Models">
  <img src="images/android-modell.png" width="240" alt="Models">
</p>

**Models** on the printers page shows the catalog from the computer. Tap a model to see print time, weight, cost and
files. **Favorite** and **Want to print** mark it, **Schedule** puts a sliced file into the print plan; with several
files or plates you choose which one. Adding and sorting is done on the computer (see [Models](README.md#11-models)).

## 4. History

<p>
  <img src="images/android-verlauf.png" width="240" alt="History">
  <img src="images/android-druck.png" width="240" alt="Print">
</p>

All prints, newest first, with preview, printer, start, duration, usage and costs. **Not deducted** shows only those whose
usage has not yet been deducted from the spools; the number also appears on the tab.

A print shows its picture, printer, start, duration, **Status**, **Usage**, costs, note and the **Filaments** with their
spool. If it is not deducted, every filament without a known spool shows **Choose spool** – preselected only with the
spool that was recorded during the print or was already in the slot when it ended. Then **Deduct**. If the outcome is
unclear or the print file is missing, this is only possible on the computer or the Station.

**Take photo** or **Choose photo** adds a photo to the print; tap it to see it large, there **Delete photo**.

### Projects

<p>
  <img src="images/android-projekte.png" width="240" alt="Projects">
  <img src="images/android-projekt.png" width="240" alt="Project">
</p>

**Projects** at the top of the history shows your projects as on the computer (see [Projects](README.md#10-projects)),
with customer, number of prints, grams and costs. **+** creates one.

A project shows customer and note, its prints and purchased parts, the **Total costs**, the **Selling price** with its
calculation, and the photos.

- **Add prints:** tap the prints, then **Add** at the top. The × takes a print out again.
- **Add purchased part:** name, quantity, unit price and **With markup**. Tap a part to change it; you can also add
  photos to it there.
- **Edit:** name, customer and note, and **Labour**, **Pieces** and **Markup** for the selling price. If the markup is
  empty, the default from the settings on the computer or the Station applies; the hourly rate is set there, too.
- **More** (…): **Close** or **Reopen**, and **Delete project** – the prints stay.

If a print belongs to a project, the print shows it; tap it to open the project.

## 5. Spools

<p>
  <img src="images/android-spulen.png" width="240" alt="Spools">
  <img src="images/android-spule.png" width="240" alt="Spool">
  <img src="images/android-spule-aktionen.png" width="240" alt="Spool: actions">
</p>

Search by number, brand, color, material and product; filters **In stock**, **Almost empty**, **No label** and
**Archive**; under **No label**, **Print labels (…)** prints them all at once. The
icon to the right of **Spools** sorts by number, remaining or brand.

A spool shows remaining, fill, empty spool, location, when it was last weighed and dried, price, shop, purchase date,
opening date, batch and note, plus the **History** of all bookings. The stars rate the filament; tapping the same
star again clears the rating. Below:

- **Put in slot** – pick printer and slot.
- **Weigh** – see below.
- **Take photo** – the photo applies to all spools of this filament; **Remove photo** takes it away again.
- **Dried today** – resets the humidity timer.
- **Another spool like this** – new spool of the same filament.
- **Print label** – on the label printer at the computer or the Station (Brother QL via USB).
- **Scan EAN** – remember the spool's barcode; tapping an EAN removes it.
- **Archive** – put the spool away; **Restore** brings an archived one back.
- **Delete …** – remove a spool created by mistake; only works without deducted prints.

### Weigh

<img src="images/android-wiegen.png" width="240" alt="Weigh">

Weigh the spool including the reel and type in the weight. FilMaNH subtracts the empty weight and shows the remaining
amount right away. This needs the empty spool weight – if it is missing, enter it under **Edit** at **Empty spool**.

### Edit

<img src="images/android-bearbeiten.png" width="240" alt="Edit">

**Edit** at the top right. Brand, product, material, color name and color apply to the filament, i.e. to all spools
of this kind. The color comes from the color library (Standard, Matte, Silk, Galaxy, Transparent, Multicolor) or
is typed in as a color value (#RRGGBB); **+** adds colors for gradient and multicolor filament. Also number, remaining,
empty spool, location, minimum stock, price (gross or net), VAT, shop, purchase date, **Opened on**, batch and note.
If the price of a spool that has already been printed with changes, **Recalculate costs of past prints with the new
price** recalculates those as well.

### Shopping list

<img src="images/android-einkauf.png" width="240" alt="Shopping list">

The cart above the list shows how much there is to buy. **Reorder**: filaments below their minimum stock (how many are
missing, how long the stock lasts at the usage so far, where you bought it last); **Running out soon**: lasts less than
four weeks at the usage so far; **Almost empty**: spools below the threshold without a minimum stock. **Share** passes
the list on as text. Without a connection it shows the last state.

### NFC tags

<img src="images/android-aufkleber.png" width="240" alt="Write tag">

With an NFC tag on the spool, holding the phone to it is enough. The antenna is usually in the middle of the back. If
NFC is off on the phone, the dialog offers **Turn on**.

- **Write:** In the spool, under **NFC tags**, tap **Write tag** and hold the tag to the phone until **Tag written**
  appears. FilMaNH writes the spool onto it in the OpenSpool format, which other programs can read too. You need an
  NTAG215 or larger. A spool can have several tags.
- **Read:** In the **Scan** section, hold the tag to the phone – the spool opens. A written tag also opens the app when
  it is closed; the phone has to be unlocked for that.
- **Unknown tag:** The app shows what is on it and, under **Which spool is this?**, the matching spools in stock; tap
  one to assign the tag. Otherwise **Assign to a spool** or **Choose another spool**.
- **Remove:** In the spool, tap the tag's ID, then **Remove**.

The assignment is stored on the computer or the Station and applies to all paired phones.

## 6. New spool

<p>
  <img src="images/android-neue-spule.png" width="240" alt="New spool">
  <img src="images/android-farbe.png" width="240" alt="Colour">
</p>

**+** at the bottom right of the spool list. The search covers your existing filaments and the computer's catalog
(brand, product, color). **Custom filament** to enter it yourself (color as when editing), below it the **Existing
filaments** and the **Catalog**. Then fill, remaining now, empty spool, price, purchase, location, EAN, number and quantity, then **Create**.

**Number:** leave it empty and the spool gets the next never-used number. For your own storage system, enter it
yourself – also the number of an empty (archived) spool, whose old label goes with it. The number of a spool in stock
is taken. With several spools, the first gets the number you entered, the others the next free ones.

After **Create** the app offers **Print label**. Otherwise new spools appear here under **No label** and on the
computer under **Missing labels**.

## 7. Scan

The **Scan** section recognises:

- **FilMaNH label** (QR code) – opens the spool.
- **EAN** (barcode on spool or box) – shows the spools with this EAN. Then **Create another spool** and **Assign to
  another spool**, for a new EAN **Create new spool** and **Assign to existing spool** – or **Continue on the
  computer**: there, **New spool** opens with the EAN.
- **Label of an item** (QR code or its EAN) – opens the [item](#items) with stock and storage place.
- **Link** (e.g. a product page) – **Send to computer** opens **New spool** there, and FilMaNH reads name, price and
  shop from the page.
- **NFC tag** – holding it to the phone opens the spool, see [NFC tags](#nfc-tags).
- **Pairing code** – pairs with the computer.

## 8. Sales

<p>
  <img src="images/android-verkauf.png" width="240" alt="Sales">
  <img src="images/android-rechnung.png" width="240" alt="Invoice">
</p>

The **Sales** tab appears once sales are set up on the computer (**Settings › Company**) or there are items with stock.
At the top is the open amount, below it what is overdue and due for a reminder. **Orders**, **Customers** and
**Follow-ups** lead on (with FilMaNH 2.0.0 or later on the main device). **Open**, **To remind** and **All** filter the
issued invoices.

An invoice shows the PDF – swipe to turn pages, pinch to zoom – along with the amount, payments and what is still open.
**Share …** passes the PDF on, e.g. by email; for invoices it contains the e-invoice. **Record payment** suggests the
open amount, within the discount period also the amount with discount; date (up to today) and note can be changed.
Issuing, reminders and cancelling only work on the computer.

### Orders

<p>
  <img src="images/android-auftraege.png" width="240" alt="Orders">
  <img src="images/android-auftrag.png" width="240" alt="Order">
</p>

At the top are the open orders, the overdue ones and those due in the next 7 days, below them the order backlog and
the value of open quotes. **Open** shows the running orders by delivery date, **All** also paid, cancelled and lost
ones. A missed delivery date is red, an exclamation mark flags high (orange) or urgent (red) priority; the bar shows
how much has been delivered, the printer symbol running prints.

An order shows customer, status and priority, **Delivery date**, **Received**, **Order number** and how much is
**Delivered**, plus **Order value**, **Still to invoice**, **Invoiced** and **Open**. Below are the **Contact person**
to call or write to, **Production** per project with finished and running prints, the **Items** with delivered and
ordered quantity – for items with stock also what is in stock and what is missing –, the **Documents** – tap an invoice
to open it –, **Delivery address** and **Note**. The flag at the top sets the **Status** by hand; **Status from
documents** lets it follow the documents and prints again. Creating orders and writing documents is done on the
computer.

### Items

<p>
  <img src="images/android-artikel-liste.png" width="240" alt="Items">
  <img src="images/android-artikel.png" width="240" alt="An item with stock">
</p>

**Items** shows how many of an item are in stock and where. **Reprint** filters everything below the minimum stock, the
search finds name, number, category, EAN and storage place. The label is quicker: scan the QR code or the EAN under
**Scan**.

In the item, choose the quantity with **−** and **+** or tap it to type it in, then **Put in stock** or **Take out**.
**Undo** reverses a booking. **Count** sets the stock to the counted quantity, tapping the storage place changes it.
**Reprint** shows whether there is enough filament; **Schedule** puts the print in the [print plan](#print-plan). The
**History** shows the latest movements. New items are created on the computer.

### Customers and follow-ups

<p>
  <img src="images/android-kunde.png" width="240" alt="Customer">
  <img src="images/android-wiedervorlagen.png" width="240" alt="Follow-ups">
</p>

**Customers** lists the customers with number, city, open amount and due follow-ups; search finds name, number and
city, the archive symbol at the top shows archived ones. In the customer file, **Call**, **Email**, **Map** and
**Website** open the phone, mail app, maps and browser. Below are **Revenue**, **Open**, **Credit**, **VAT ID** and a
**Dunning block**, then **Follow-ups**, **Activities**, **Contact person**, **Delivery addresses**, **Orders**,
**Documents** and **Note**. A restricted customer is read-only.

The note symbol at the top right of the customer file or **Log activity** below the activities logs a **Note**, a **Call**, an **Email**, a **Meeting** or a **Follow-up**: date (up to today) or **Due on**,
and text. If you called from the customer file, it is offered as a **Call** right away when you come back.

**Follow-ups** collects the open follow-ups of all customers, **Due** (up to today) and **Later**. The circle ticks one
off, tapping opens the customer. Done ones are listed in the customer file under activities; the tick next to one brings it back (**Reopen**).

## 9. Settings

<img src="images/android-einstellungen.png" width="240" alt="Settings">

Gear at the top right. The app version is shown at the top.

- **Appearance:** System, Light or Dark. **Background image** on or off (as on the computer until you change it
  here).
- **Language:** Deutsch, English, Español, Français, Italiano, Nederlands, Polski – as the phone, otherwise English; a tap opens Android's language setting for
  FilMaNH.
- **Computer:** name, status, FilMaNH version and address. **Pair again** replaces the pairing, **Unpair** removes
  it. On the computer, the phone can also be removed under **Settings › Phone** (**Remove**).
- **Notifications:** while a print is running, Android shows a notification with its progress and expected end;
  when it ends, **Print finished** or **Print cancelled** arrives. Android asks for permission the first time.
- With sample data: **End sample data**.
- **Manual**, **Report a problem** and **Support FilMaNH** (Ko-fi page).

## 10. Widget

The **Prints** widget shows up to three running prints on the home screen: name,
printer, progress, the expected end (“done at 5:54 PM”) and a dot in the colour of the spool currently printing. To
add it: long-press an empty spot on the home screen › **Widgets** › **FilMaNH** › **Prints**. Tapping the widget
opens the app.

The widget fetches the status from the computer itself, only on your home network. Android updates it about every
30 minutes, the app right away when it has new data. Without a connection it shows the last status with its time,
for up to 12 hours.

## 11. FAQ

**"Computer not reachable"?** FilMaNH must be running on the computer, and the phone must be on the same Wi-Fi.
Until then the app shows the last status with its time; changes only work again once the computer can be reached.

**“The app and FilMaNH on the computer don’t match”?** Update the app and FilMaNH on the computer to the latest
version.

If FilMaNH runs on a **Windows PC**, the Windows Firewall often blocks it: on the computer, under **Settings › Phone**,
click **Allow** next to **Windows Firewall** and confirm the Windows prompt.

**Does it work away from home?** No. The app only talks to the computer on your home network; nothing goes to the
internet.

**Why not from Google Play?** The app comes as a file to install first. Google Play is planned.

**No “Print finished” notification?** Android stops the notification during a print after at most six hours a day, and
also when it closes the app. The notification then only comes again once the app is open.

**Several phones?** Yes, each one is paired separately.
