# FilMaNH for Android – Handbook

*[Deutsch](../handbuch/android.md) · English · [Handbook for the computer](README.md)*

With the app, FilMaNH is there at the shelf and at the printer: scan spools, weigh them and load them, watch the
print, deduct prints. The phone works together with FilMaNH on your computer or your station, encrypted and only on
your home network. Your data stays there too.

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

You need Android 9 or later.

1. On the phone, download
   **[FilMaNH-Android.apk](https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Android.apk)**, or
   scan the QR code on the [main page](../README.md#download).
2. Open the file. The first time, Android asks whether the browser may install apps. Allow it.
3. Tap **Install**.

Updates: install the new APK the same way. Pairing and settings are kept. If there is a new version, the app says
**New app version … – tap to download** at the top.

## 2. Pairing

<img src="images/android-start.png" width="240" alt="Start">

FilMaNH has to be running on the computer or the station, and the phone has to be on the same Wi-Fi.

1. On the computer: **Settings › Phone › Show QR code**. If the station keeps the stock, go there instead: **Settings
   › Computers and phones › Pair phone**.
2. On the phone, tap **Pair with computer**, scan the code and confirm with **Pair**. The first time, Android asks
   about the camera, so allow it. The camera app works too.

Just want a look first? **Try with sample data** shows the app with made-up spools, without any computer. What you
change there isn’t saved.

## 3. Printers

<p>
  <img src="images/android-drucker.png" width="240" alt="Printers">
  <img src="images/android-slot.png" width="240" alt="Slot">
  <img src="images/android-live.png" width="240" alt="Live view">
  <img src="images/android-temperatur.png" width="240" alt="Temperature">
  <img src="images/android-kameras.png" width="240" alt="Cameras">
</p>

Here you see all printers, what they are printing and how much longer it takes. Below are the spools in the AMS, each
in its color. The loaded slot is marked. Dashed means there is filament in the slot, but FilMaNH doesn’t know which
spool it is. On the Snapmaker U1 you see the four heads **T1** to **T4** there.

- **Camera:** opens the **Live view**.
- **Cameras:** shows all pictures at once, as soon as there are two cameras.
- **Temperatures:** are below the running print. Tap them to see the curves.
- **Bulb:** switches the chamber light.
- **Tap a slot:** Load a spool or take it out with **Slot is empty**. Matching spools are at the top. **Scan label**
  is even faster.
- **Did it turn out well?** appears after a finished print. **Waste** counts it as a failed print, without an answer it
  counts as good.

If the printer reports something other than what is entered, the app asks **Which spool is in there?** Just tap the
right answer, e.g. **#… is in there** or **Yes, taken out**. More about this under [Matching with the
printer](README.md#matching-with-the-printer).

**Not connected?** Tap **Check connection**. The app tells you the reason and what helps.

If a print hasn’t been deducted, it says so at the very top. A tap takes you to the [History](#4-history).

### Print plan

<p>
  <img src="images/android-druckplan.png" width="240" alt="Print plan">
  <img src="images/android-druckplan-druck.png" width="240" alt="Planned print">
</p>

**Print plan** on the printers page shows what is up next, when it would be done and whether the filament is loaded.
The notification at the end of a print also names the next one.

In a print you can:

- move it to another printer with **Print on**
- change **Quantity**, **Finish by** and **May run overnight**
- use **Mark as printed** to tick it off, or remove it

**+** notes a print by name. You add print files on the computer or at the station.

### Models

<p>
  <img src="images/android-modelle.png" width="240" alt="Models">
  <img src="images/android-modell.png" width="240" alt="Model">
</p>

**Models** on the printers page is your catalog from the computer, with print time, weight and costs. **Favorite** and
**Want to print** mark a model, **Schedule** puts it into the print plan. Adding and sorting is done on the
[computer](README.md#11-models).

## 4. History

<p>
  <img src="images/android-verlauf.png" width="240" alt="History">
  <img src="images/android-druck.png" width="240" alt="Print">
</p>

All your prints, the newest at the top. **Not deducted** shows those whose usage hasn’t been deducted from the spools
yet.

**Deduct:** Open the print, tap **Choose spool** for each filament and then **Deduct**. If the print file is missing,
**Enter usage …** lets you enter spool and grams yourself. If it is unclear how the print ended, choose **Finished**
or **Cancelled …** with the layer.

**Take photo** and **Choose photo** add a picture to the print. Tap it to see it large or delete it.

### Projects

<p>
  <img src="images/android-projekte.png" width="240" alt="Projects">
  <img src="images/android-projekt.png" width="240" alt="Project">
</p>

**Projects** at the top of the history brings together prints that belong together, with costs, selling price and
photos. **+** creates one.

- **Add prints:** Tap the prints, then **Add** at the top. The × takes one out again.
- **Add purchased part:** Screws, LEDs and whatever else goes into it, with quantity, price and photo.
- **Edit:** Name, customer and note, plus **Labour**, **Pieces** and **Markup** for the selling price.
- **Close** and **Delete project** are under **More** (…). The prints are kept.

How the price is made up is explained under [Projects](README.md#10-projects) in the handbook for the computer.

## 5. Spools

<p>
  <img src="images/android-spulen.png" width="240" alt="Spools">
  <img src="images/android-spule.png" width="240" alt="Spool">
  <img src="images/android-spule-aktionen.png" width="240" alt="Spool: actions">
</p>

Your whole stock. At the top you search by number, brand, color or material, below that you filter, e.g. **Almost
empty** or **No label**. The icon next to **Spools** sorts by number, remaining amount or brand.

**Several at once:** Press and hold a spool, then tap the others. Under **Change** you find location, labels, dried,
purchase details and archive.

A spool shows the remaining amount, location, price and every deduction. This is what you can do there:

- **Put in slot:** Choose printer and slot.
- **Take photo:** Applies to all spools of this filament.
- **Dried today:** Resets the reminder to dry it.
- **Another spool like this:** For the next reel of the same kind.
- **Print label:** On the printer set up on the computer or at the station. Under **No label** you print all missing
  ones at once.
- **Scan EAN:** Remembers the barcode so the app recognizes the next reel.
- **Archive:** For empty spools. **Restore** undoes it.
- **Delete …:** For spools created by mistake, as long as no print is deducted from them.

The stars rate the filament. Tap the same star again to clear the rating.

### Weigh

<img src="images/android-wiegen.png" width="240" alt="Weigh">

Put the spool with its reel on the scale, type in the weight, done. FilMaNH subtracts the empty spool weight. If it
doesn’t know one, first enter it under **Edit** at **Empty spool**.

### Edit

<img src="images/android-bearbeiten.png" width="240" alt="Edit">

**Edit** at the top right opens all the details. Brand, product, material, color and minimum stock apply to all spools
of this kind, the rest only to this one. You choose the color from the color library or type it in as a color value
(#RRGGBB), **+** adds more for gradient filament.

If you change the price of a spool you have already printed with, **Recalculate costs of past prints with the new
price** recalculates the old prints.

### Shopping list

<img src="images/android-einkauf.png" width="240" alt="Shopping list">

The shopping cart above the list shows what you should buy: what is below the minimum stock, what will run out in the
next four weeks and what is almost empty. **Share** passes the list on. It also works without a connection, which is
handy in the shop.

### NFC tags

<img src="images/android-aufkleber.png" width="240" alt="Write tag">

With an NFC tag on the spool, just hold the phone to it. The antenna is usually in the middle of the back. If NFC is
off, the app offers **Turn on**.

- **Write:** In the spool, tap **Write tag** and hold the tag to the phone until **Tag written** appears.
- **Read:** Under **Scan**, hold the phone to the tag. This also works when the app is closed, the phone just has to
  be unlocked.
- **Unknown tag:** The app shows what is on it and asks **Which spool is this?** One tap assigns it.
- **Spools with a factory chip:** Some makers, e.g. Prusament, fit a chip in the open OpenPrintTag format. If the
  spool is not in your stock yet, **Create new spool** adds it, with color, net weight, empty weight and EAN from the
  chip.
- **Remove:** In the spool, tap the tag’s ID, then **Remove**.

You need tags of the type NTAG215 or larger. FilMaNH writes in the open OpenSpool format, which other programs can
read too. A spool can have several tags, e.g. one on each side.

## 6. New spool

<p>
  <img src="images/android-neue-spule.png" width="240" alt="New spool">
  <img src="images/android-farbe.png" width="240" alt="Color">
</p>

Tap **+** at the bottom right of the spool list and look for your filament. Those you have had before are at the top,
below them is the catalog. If you can’t find it anywhere, use **Custom filament**. Price, location and everything else
is optional. Then **Create**.

**Number:** If you leave it empty, FilMaNH takes the next one. For your own system, enter it yourself, even that of an
empty, archived spool. With several spools it applies to the first one.

Right after that you can use **Write tag** or **Print label**, with several spools one tag after the other.

## 7. Scan

Point the camera at it, and the app does the rest. **Scan** recognizes:

- **Label of a spool:** opens it.
- **Barcode (EAN)** on reel or box: shows your spools of that kind or creates a new one. If you prefer typing on the
  big screen, use **Continue on the computer**.
- **Label of an item:** opens the [item](#items) with stock and storage place.
- **Link to a shop:** **Send to computer** opens **New spool** there, and FilMaNH reads name and price from the page.
- **NFC tag:** see [NFC tags](#nfc-tags).
- **Pairing code:** pairs with the computer.

## 8. Sales

<p>
  <img src="images/android-verkauf.png" width="240" alt="Sales">
  <img src="images/android-rechnung.png" width="240" alt="Invoice">
</p>

**Sales** appears once it is set up on the computer or you have items with stock. At the top you see what is open,
overdue and due for a reminder.

An invoice shows its PDF and what is still missing. **Share …** passes it on, with the e-invoice already inside.
**Record payment** suggests the open amount, within the discount period also the reduced one. Issuing, sending
reminders and cancelling only work on the computer.

### Orders

<p>
  <img src="images/android-auftraege.png" width="240" alt="Orders">
  <img src="images/android-auftrag.png" width="240" alt="Order">
</p>

Current orders by delivery date, missed ones in red. The bar shows how much has been delivered, the printer icon that
something is being printed.

In the order you see production, items, stock and documents, and you call the **Contact person** directly. The flag at
the top sets the **Status** by hand. **Status from documents** lets it follow along again. Creating orders and writing
documents is done on the computer.

Under **Finishing** you tick off the steps: the circle counts for all pieces, a tap on the number enters only part of
it. You set the steps on the computer.

### Items

<p>
  <img src="images/android-artikel-liste.png" width="240" alt="Items">
  <img src="images/android-artikel.png" width="240" alt="An item with stock">
</p>

How many are left on the shelf? Scan the label or look for the item in the list.

- **Put in stock** and **Take out:** Choose the quantity with **−** and **+**, then tap. **Undo** takes it back.
- **Count:** sets the stock to the counted quantity.
- **Storage place:** tap it to change it.
- **Reprint:** shows whether the filament is enough. **Schedule** puts the print into the [print plan](#print-plan).

You create new items on the computer.

### Customers and follow-ups

<p>
  <img src="images/android-kunde.png" width="240" alt="Customer">
  <img src="images/android-wiedervorlagen.png" width="240" alt="Follow-ups">
</p>

**Customers** has address, contact person, revenue and open amounts at hand. **Call**, **Email** and **Map** take you
straight there. After a call from the customer file, the app offers to log it.

**Log activity** notes a call, an email, a meeting or a **Follow-up** that reminds you on a certain day.

**Follow-ups** collects those of all customers, **Due** and **Later**. The circle ticks one off. By mistake? In the
customer file, the tick next to it (**Reopen**) brings it back.

**Add to calendar** puts follow-ups, delivery dates and due invoices into the calendar on your phone. You confirm the
entry there, FilMaNH does not read your calendar. If a date changes, tap it again and delete the old entry.

## 9. Settings

<img src="images/android-einstellungen.png" width="240" alt="Settings">

The gear at the top right.

- **Appearance:** System, light or dark, **Background image** on or off.
- **Language:** Seven to choose from. A tap opens the Android settings.
- **Computer:** Connection and version. **Pair again** switches to another computer, **Unpair** ends the pairing.
- **Notifications:** During a print you see progress and end. When it is finished, you answer right in the notification
  with **Good** or **Waste**. You also get printer trouble with the reason, **Pause coming up** and whatever else you
  turn on for the phone on the computer under Settings › **Notifications**.
- **Notifications even when the app is closed:** Off by default. When on, they arrive right away through the free app
  ntfy: get it, copy the topic, tap **+** in ntfy and paste it. Only the printer’s name and the occasion are sent, for
  spools also the number and filament, never the name of the print, through ntfy.sh. **Good** and **Waste** are not
  available there. The switch applies to all phones on this computer.
- **Manual**, **Report a problem** and **Support FilMaNH** (Ko-fi).

## 10. Widget

The **Prints** widget shows up to three current prints with progress and end on the home screen. Touch and hold an
empty spot, then **Widgets** › **FilMaNH** › **Prints**.

Android refreshes it about every 30 minutes. When you open the app, it is up to date right away. Without a connection
it shows the last state with its time.

## 11. FAQ

**“Computer not reachable”?** Is FilMaNH running, and is the phone on the same Wi-Fi? Until the connection is up, the
app shows the last state.

**Windows PC?** The firewall often blocks it. On the computer, under **Settings › Phone**, click **Allow** next to
**Windows Firewall**.

**“The app and FilMaNH on the computer don’t match”?** Update both to the latest version.

**Does it work away from home?** No. The app only talks to the computer on your home network, nothing goes to the
internet. Only notifications through ntfy reach you elsewhere too, if you turn that on.

**Why not from Google Play?** The app comes as a file to install first. Google Play is planned.

**No “Print finished” notification?** Android ends the display after at most six hours a day and when it closes the
app. Open the app, and it carries on.

**Several phones?** Yes, each one is paired separately.
