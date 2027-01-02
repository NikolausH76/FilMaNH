# FilMaNH for iPhone – Handbook

*[Deutsch](../handbuch/iphone.md) · English · [Handbook for the computer](README.md)*

With the app, FilMaNH is there at the shelf and at the printer: scan spools, weigh them and load them, watch the
print, deduct prints. The iPhone works together with FilMaNH on your computer or your station, encrypted and only on
your home network. Your data stays there too.

1. [Requirements](#1-requirements)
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

## 1. Requirements

- FilMaNH is running on the computer (Mac or Windows) or on the station. The window on the computer may be closed.
- An iPhone with iOS 17 or later, on the same Wi-Fi.

The app is coming soon to the App Store.

## 2. Pairing

<p>
  <img src="images/iphone-start.png" width="240" alt="Start">
  <img src="images/iphone-koppeln.png" width="240" alt="Pair">
</p>

1. On the computer: **Settings › Phone › Show QR code**. If the station keeps the stock, go there instead: **Settings
   › Computers and phones › Pair phone**.
2. On the iPhone, tap **Pair with computer**, scan the code and confirm with **Pair**. The Camera app works too.
3. iOS asks about the camera and the **local network**. Allow both. Without the local network, the iPhone can’t find
   the computer.

Just want a look first? **Try with sample data** shows the app with made-up spools, without any computer. What you
change there isn’t saved.

## 3. Printers

<p>
  <img src="images/iphone-drucker.png" width="240" alt="Printers">
  <img src="images/iphone-slot.png" width="240" alt="Slot">
  <img src="images/iphone-live.png" width="240" alt="Live view">
  <img src="images/iphone-temperatur.png" width="240" alt="Temperature">
  <img src="images/iphone-kameras.png" width="240" alt="Cameras">
  <img src="images/iphone-hinweis.png" width="240" alt="Notice">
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
  <img src="images/iphone-druckplan.png" width="240" alt="Print plan">
  <img src="images/iphone-druckplan-druck.png" width="240" alt="Planned print">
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
  <img src="images/iphone-modelle.png" width="240" alt="Models">
  <img src="images/iphone-modell.png" width="240" alt="Model">
</p>

**Models** on the printers page is your catalog from the computer, with print time, weight and costs. **Favorite** and
**Want to print** mark a model, **Schedule** puts it into the print plan. Adding and sorting is done on the
[computer](README.md#11-models).

## 4. History

<p>
  <img src="images/iphone-verlauf.png" width="240" alt="History">
  <img src="images/iphone-druck.png" width="240" alt="Print">
</p>

All your prints, the newest at the top. **Not deducted** shows those whose usage hasn’t been deducted from the spools
yet.

**Deduct:** Open the print, tap **Choose spool** for each filament and then **Deduct**. If the print file is missing,
**Enter usage …** lets you enter spool and grams yourself. If it is unclear how the print ended, choose **Finished**
or **Cancelled …** with the layer.

**Take photo** and **Choose photo** add a picture to the print. Tap it to see it large or delete it.

### Projects

<p>
  <img src="images/iphone-projekte.png" width="240" alt="Projects">
  <img src="images/iphone-projekt.png" width="240" alt="Project">
</p>

**Projects** at the top of the history brings together prints that belong together, with costs, selling price and
photos. **+** creates one.

- **Add prints:** Tap the prints, then **Add** at the top. Swipe left to take one out again.
- **Add purchased part:** Screws, LEDs and whatever else goes into it, with quantity, price and photo.
- **Edit:** Name, customer and note, plus **Labour**, **Pieces** and **Markup** for the selling price.
- **Close** and **Delete project** are under **More** (…). The prints are kept.

How the price is made up is explained under [Projects](README.md#10-projects) in the handbook for the computer.

## 5. Spools

<p>
  <img src="images/iphone-spulen.png" width="240" alt="Spools">
  <img src="images/iphone-spule.png" width="240" alt="Spool">
  <img src="images/iphone-spule-aktionen.png" width="240" alt="Spool: actions">
</p>

Your whole stock. At the top you search by number, brand, color or material, below that you filter, e.g. **Almost
empty** or **No label**. The arrows at the top left sort by number, remaining amount or brand.

**Several at once:** Tap the arrows at the top left, then **Select several**. Under **Change** you find location,
labels, dried, purchase details and archive.

A spool shows the remaining amount, location, price and every deduction. This is what you can do there:

- **Put in slot:** Choose printer and slot.
- **Take photo:** Applies to all spools of this filament.
- **Dried today:** Resets the reminder to dry it.
- **Another spool like this:** For the next reel of the same kind.
- **Print label:** On the printer set up on the computer or at the station. Under **No label** you print all missing
  ones at once.
- **Scan EAN:** Remembers the barcode so the app recognizes the next reel.
- **Archive:** For empty spools. **Unarchive** undoes it.
- **Delete …:** For spools created by mistake, as long as no print is deducted from them.

The stars rate the filament. Tap the same star again to clear the rating.

### Weigh

<img src="images/iphone-wiegen.png" width="240" alt="Weigh">

Put the spool with its reel on the scale, type in the weight, done. FilMaNH subtracts the empty spool weight. If it
doesn’t know one, first enter it under **Edit** at **Empty spool**.

### Edit

<img src="images/iphone-bearbeiten.png" width="240" alt="Edit">

**Edit** at the top right opens all the details. Brand, product, material, color and minimum stock apply to all spools
of this kind, the rest only to this one. You choose the color from the color library or set it yourself, **+** adds
more for gradient filament.

If you change the price of a spool you have already printed with, **Recalculate costs of past prints with the new
price** recalculates the old prints.

### Shopping list

<img src="images/iphone-einkauf.png" width="240" alt="Shopping list">

The shopping cart above the list shows what you should buy: what is below the minimum stock, what will run out in the
next four weeks and what is almost empty. **Share** passes the list on. It also works without a connection, which is
handy in the shop.

### NFC tags

With an NFC tag on the spool, just hold the iPhone to it. This works with the iPhone 7 or later. The antenna is at the
top edge of the back.

- **Write:** In the spool, tap **Write tag** and place the top edge of the iPhone right on the tag. Hold still until
  **Tag written** appears. If the connection drops, the app keeps trying by itself.
- **Read:** Under **Scan**, tap **Read tag** at the top right and hold the iPhone to the tag.
- **Unknown tag:** The app shows what is on it and asks **Which spool is this?** One tap assigns it.
- **Spools with a factory chip:** Some makers, e.g. Prusament, fit a chip in the open OpenPrintTag format. If the
  spool is not in your stock yet, **Create new spool** adds it, with color, net weight, empty weight and EAN from the
  chip.
- **Remove:** In the spool, tap the tag’s ID, then **Remove**.

You need tags of the type NTAG215 or larger. FilMaNH writes in the open OpenSpool format, which other programs can
read too. A spool can have several tags, e.g. one on each side.

## 6. New spool

<p>
  <img src="images/iphone-neue-spule.png" width="240" alt="New spool">
  <img src="images/iphone-farbe.png" width="240" alt="Color">
</p>

Tap **+** at the top right and look for your filament. Those you have had before are at the top, below them is the
catalog. If you can’t find it anywhere, use **Custom filament**. Price, location and everything else is optional. Then
**Create**.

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
- **Pairing code:** pairs with the computer.

## 8. Sales

<p>
  <img src="images/iphone-verkauf.png" width="240" alt="Sales">
  <img src="images/iphone-rechnung.png" width="240" alt="Invoice">
</p>

**Sales** appears once it is set up on the computer or you have items with stock. At the top you see what is open,
overdue and due for a reminder.

An invoice shows its PDF and what is still missing. **Share …** passes it on, with the e-invoice already inside.
**Record payment** suggests the open amount, within the discount period also the reduced one. Issuing, sending
reminders and cancelling only work on the computer.

### Orders

<p>
  <img src="images/iphone-auftraege.png" width="240" alt="Orders">
  <img src="images/iphone-auftrag.png" width="240" alt="Order">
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
  <img src="images/iphone-artikel-liste.png" width="240" alt="Items">
  <img src="images/iphone-artikel.png" width="240" alt="An item with stock">
</p>

How many are left on the shelf? Scan the label or look for the item in the list.

- **Put in stock** and **Take out:** Choose the quantity with **−** and **+**, then tap. **Undo** takes it back.
- **Count:** sets the stock to the counted quantity.
- **Storage place:** tap it to change it.
- **Reprint:** shows whether the filament is enough. **Schedule** puts the print into the [print plan](#print-plan).

You create new items on the computer.

### Customers and follow-ups

<p>
  <img src="images/iphone-kunde.png" width="240" alt="Customer">
  <img src="images/iphone-wiedervorlagen.png" width="240" alt="Follow-ups">
</p>

**Customers** has address, contact person, revenue and open amounts at hand. **Call**, **Email** and **Map** take you
straight there. After a call from the customer file, the app offers to log it.

**Log activity** notes a call, an email, a meeting or a **Follow-up** that reminds you on a certain day.

**Follow-ups** collects those of all customers, **Due** and **Later**. The circle ticks one off. By mistake? In the
customer file, swipe left and tap **Reopen** to bring it back.

**Add to calendar** puts follow-ups, delivery dates and due invoices into the calendar on your phone. You confirm the
entry there, FilMaNH does not read your calendar. If a date changes, tap it again and delete the old entry.

## 9. Settings

<img src="images/iphone-einstellungen.png" width="240" alt="Settings">

The gear at the top right.

- **Appearance:** System, light or dark, **Background image** on or off.
- **Language:** Seven to choose from. A tap opens the iOS settings.
- **Computer:** Connection and version. **Pair again** switches to another computer, **Unpair** ends the pairing.
- **Notifications:** print finished or cancelled, printer trouble, **Pause coming up** and whatever else you turn on for
  the phone on the computer under Settings › **Notifications**. Touch and hold the notification of a finished print to
  answer right there with **Good** or **Waste**. While the app is closed, the iPhone only checks now and then, so
  everything arrives later.
- **Notifications even when the app is closed:** Off by default. When on, they arrive right away through the free app
  ntfy: get it, copy the topic, tap **+** in ntfy and paste it. Only the printer’s name and the occasion are sent, for
  spools also the number and filament, never the name of the print, through ntfy.sh. **Good** and **Waste** are not
  available there. The switch applies to all phones on this computer.
- **Manual** and **Report a problem**.

## 10. Widget

The **Prints** widget shows current prints with progress and end on the home screen and the lock screen. Touch and
hold the home screen, then **Edit** › **Add Widget** › **FilMaNH**.

iOS decides how often it refreshes. When you open the app, it is up to date right away. Without a connection it shows
the last state with its time.

## 11. FAQ

**“Computer not reachable”?** Is FilMaNH running, and is the iPhone on the same Wi-Fi? Is **Local Network** on in the
iOS settings under FilMaNH? Until the connection is up, the app shows the last state.

**Windows PC?** The firewall often blocks it. On the computer, under **Settings › Phone**, click **Allow** next to
**Windows Firewall**.

**“The app and FilMaNH on the computer don’t match”?** Update both to the latest version.

**Does it work away from home?** No. The app only talks to the computer on your home network, nothing goes to the
internet. Only notifications through ntfy reach you elsewhere too, if you turn that on.

**Why “expected to be finished”?** When the app is closed, it may only rarely check. That is why the iPhone reports
the expected end. When it is open, **Print finished** or **Print cancelled** arrives as soon as it happens.

**Several iPhones?** Yes, each one is paired separately.
