# FilMaNH Station – Handbook

*[Deutsch](../handbuch/station.md) · English · [Handbook for the computer](README.md)*

The FilMaNH Station sits next to your printers: a touch display, with a scale, label printer and NFC reader if you
like. It works on its own or together with FilMaNH on the computer. You find the image, case and parts list under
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

During setup you decide who keeps the stock:

- **This station:** It connects to the printers itself and deducts every print. You don’t need a computer, and it may
  be off.
- **Computer:** FilMaNH on the computer keeps the stock, the station shows and edits it. For this, turn on **Allow
  station** on the computer under Settings › Station, choose the computer on the station and confirm the code.

You can change this later in the **Settings** under **Computers and phones** › **Main device**. If the station is in
charge, you can still use FilMaNH on the computer as usual, see [Station as main
device](README.md#station-as-main-device).

### Without a display

The station also runs without a screen. It then keeps the stock, and you operate it with FilMaNH on the computer
(version 2.1.5 or later).

1. Write the image to the SD card, plug in network cable and power, and wait a few minutes.
2. In FilMaNH, click **Search for station** under Settings › Station. It is listed there as **new, no display**. If it
   doesn’t show up, enter its **IP address** from your router.
3. Click **Set up**, then **Transfer**.
4. If you want Wi-Fi, choose it there with **Choose Wi-Fi …** and then unplug the cable.

A new station only accepts the first computer, so set it up right after connecting it.

**Lost the computer?** On the SD card, create an empty file `filmanh-neu-koppeln` in the `bootfs` drive and start the
station. It then accepts a new computer once. Its data stays.

Scale, label printer and NFC reader on the station need a display. If you connect one later, the user interface starts
by itself.

## 2. Home

From here you get everywhere: **Printers**, **Print plan**, **Spools**, **Weigh**, **New spool**, **Label**,
**History**, **Models**, **Projects**, **Statistics**, **Sales** and **Help**. **Sales** appears once it is set up on
the computer.

**… to do** collects what is waiting for you: prints without a spool, differences in the AMS, maintenance that is due
or filament that should be dried.

At the top you see the scale and the label printer if they are connected. The dot stands for the paired computer:
green means connected, red not. The power button is on the far right. **Always shut down the station there first**
before you unplug it.

**Customize the home screen:** Press and hold a tile. Then you can move tiles, hide them with the minus and bring them
back from the bottom. Your own logo can replace the lettering at the top, see [Settings](#7-settings).

**Idle screen:** After three minutes without a touch, the station shows the clock, the weather and running prints. The
model grows along with the print. The landscape behind them follows the real weather, the time of day and the seasons.
In the evening the lights go on in the house, at 11:30 pm they go out. On festive days something happens outside,
matching your country: fireworks on New Year’s Eve, the bunny at Easter, pumpkins at Halloween and quite a bit more.
Below the date you see how many meters of filament you still have to go to HQ 49504. Everything you have ever printed
counts. On many days, it takes turns with a note about what is being celebrated somewhere in the world. At the bottom
right you see the load and temperature of the Raspberry Pi and the free space on the card and USB storage.

If nothing is printing, the screen turns off after an hour. A tap wakes it. Prints are recorded the whole time.

## 3. Weighing and spools

- **Weigh:** Put the spool on the scale, scan it or pick it with **Choose spool**, then **Apply**. The station
  subtracts the empty spool weight itself. Without a scale, tap the weight and type it in.
- **New spool:** From the catalog, by barcode or with a shop link. With **Opened**, the weight comes from the scale or
  from what you type in. If the color is missing from the catalog, tap **Other color**.
- **Label:** Prints the label of a spool, with **Remaining** also what is left on it right now.
- **Spools:** Your whole stock with search and filters. In a spool you can edit it, mark it as dried, archive or delete
  it. With **Select** you change several at once: location, labels, dried, archive, shop and price.

### NFC reader

With an NFC reader, the station recognizes a spool as soon as you hold it to the reader. You need the PN532 module
(V3) and four wires:

1. On the module, set switch 1 to ON and switch 2 to OFF (I²C).
2. Shut down the station and unplug it.
3. Connect the wires to the pin header of the Raspberry Pi:

   | PN532 | Raspberry Pi |
   |---|---|
   | VCC | Pin 1 (3.3 V, not 5 V) |
   | SDA | Pin 3 |
   | SCL | Pin 5 |
   | GND | Pin 9 |

4. Switch it on and, in the **Settings** under **System**, set the **NFC reader** to **On**. It then says
   **connected** below.

The Raspberry Pi Touch Display 2 fits next to it: its power cable goes on the outer row, red on pin 2, black on pin 6.
If it ever says **NFC reader is stuck**, shut down the station and unplug it briefly. If that doesn’t help, check the
wires.

**How to use it:**

- **Read:** Hold the tag to the reader, and the spool opens. When you are weighing or printing a label, the spool is
  selected right away.
- **Write:** In the spool, tap **NFC** and hold the tag to the reader until **Tag written** appears. It has to be an
  NTAG215 or larger. After that you can write a second one for the other side. **Create and write NFC** does both in
  one go.
- **Unknown tag:** Under **Which spool is this?**, tap the right spool.
- **Original spools from Bambu Lab and Snapmaker** already have a chip. Tap **New spool** and **NFC** and hold them to
  the reader, first one side, then the other. Brand, material, color and net weight come from the chip.
- **Remove a tag:** In the spool, tap the pencil, then tap the tag’s ID twice.

A Snapmaker U1 with the Extended firmware also recognizes Bambu spools: if the station knows both sides, they end up
in the right head by themselves. The Bambu Lab AMS, on the other hand, only recognizes its own chips, not tags.

Prusament and other spools with OpenPrintTag carry a different type of chip that this module cannot read. Use your
phone for those.

If the computer keeps the stock, it needs FilMaNH 2.1.1 or later for NFC.

## 4. Printers

The selected printer is shown large on the left, with the current print, time left and the spools in the AMS. On the
right you switch to the others. **Show all printers** shows all live views side by side. It includes your own cameras.

- **Live view:** What the camera sees. On some brands the station turns it on for this and off again afterwards.
- **Temperature:** During a print you see nozzle, bed and chamber. Tap them to see the curves.
- **Did it turn out well?** The station asks this after a finished print. **Waste** counts it as a failed print, without
  an answer it counts as good.
- **Details:** Slots, chamber light, storage, maintenance and the printer’s settings.
- **Not connected?** Under **Details** you see the reason and what helps. You enter a new access code right there.
- **Check print file:** Is the filament enough, and what does the print cost? The file comes from the computer or from
  the USB stick.

**With your fingers:** Two fingers enlarge any page, including the live view, and one finger then moves it. A double
tap zooms in and back out. In the 3D view, one finger turns the model, two fingers zoom and move it.

The usage is deducted by itself after every print. If the station finds no matching spool, the print waits for you in
the history under **Open**.

Which printers work and what to set on them is explained in the handbook for the computer under [Snapmaker
U1](README.md#snapmaker-u1) and [Other printers](README.md#other-printers-experimental).

### Print plan

**Print plan** shows for each printer what is up next and whether the filament is already loaded. **All** shows the
whole plan.

**Plan a print** starts with the print file, then you choose **Quantity**, **Finish by** and **Order**. **Note it**
stores a print by name only for now. Tap a print to move it to another printer, tick it off or change it. How FilMaNH
spreads the prints is explained under [Print plan](README.md#8-print-plan).

## 5. History, models and statistics

- **History:** **Open** shows what hasn’t been deducted yet, **All** the rest with search and filters. **CSV** goes to
  the USB stick.
- **Models:** Your [model catalog](README.md#11-models) with print time, weight and costs. You can mark models and put
  them into the print plan with **Schedule**. If a model has errors, it says so, e.g. **3 holes**. Adding, sorting and
  repairing is done on the computer.
- **Statistics:** Costs per month, where the money goes, colors, failed prints and more. Tap a month to see it day by
  day.

## 6. Projects and sales

You can create **Projects** here, add working time, quantity and markup, and close them.

**Sales** shows what is going on:

- **Orders** by delivery date, with production, delivery progress and what is in stock
- **Invoices** with open and overdue amounts. **Record payment** works here, and the PDF goes to the USB stick.
- **Quotes**, **Customers** with their **Follow-ups**, and **Revenue**
- **Items** with stock and storage place

If the order has **Finishing**, **Tick off** opens the steps in large: **All** ticks off everything, **+** and **−**
count piece by piece. You set the steps on the computer.

### Items

Tap Sales › **Items** or scan the label on the shelf. **Put in stock** and **Take out** change the stock, **Count**
sets it to the counted quantity. **Undo** in the **History** takes back an entry. Tap **Storage place** or **Minimum
stock** to change it, **Label** prints a label.

When stock gets low, the item appears under **Reprint**. **Schedule** puts the print into the print plan. You create
new items on the computer, where you also link them to their print file, see [Stock and storage
place](README.md#stock-and-storage-place).

## 7. Settings

The sections are on the left, you change things on the right:

- **Printers:** add and set up, plus your own network cameras.
- **Notifications:** For each occasion, whether computer and phone notify you, and **Even when the phone app is closed**
  through ntfy. More under [Notifications](README.md#notifications).
- **Display and weather:** home screen, your own logo, light or dark, **Colors** colorful or neutral, **Spool look**
  original or clear, brightness (Touch Display 2) and **Rotate screen 180°**. For the idle screen: your place for the
  weather (data from Open-Meteo.com), the animation and when **Screen off** applies, **Also while printing** if you
  like.
- **Sounds:** for “finished” and “error”, also your own from the USB stick.
- **Costs** and **Tracking:** apply on the main device. **Tracking** also holds **Quiet hours** and **Time to change
  over** for the print plan.
- **Label printer:** a Brother QL via USB or another one, such as a Dymo LabelWriter, a Zebra or a network printer.
  For sheets, **Start at label** sets where to begin.
- **Computers and phones:** **Main device**, paired devices and **Pair phone**. Under **Print files from the computer**
  you pair a computer that sends the station the files from Bambu Studio and OrcaSlicer. If FilMaNH there is already
  connected to the station, it does this by itself.
- **Data:** **Backups**, **Export and import**, **Spoolman** and the filament **Catalog**.
- **System:** Wi-Fi, country and time, language, **NFC reader**, updates, **Restart** and **Shut down**.

Your own logo (PNG, JPG, WebP or SVG) comes **From USB stick** or from FilMaNH on the computer under Settings ›
Station. From the computer, this only works if the station is the main device.

## 8. USB stick

Everything the station writes to a stick goes into the folder `FilMaNH-Station`: backups, export, spools and history
(CSV), documents (PDF) and the diagnostics for a problem report.

From the stick it can read print files to check, spool lists (CSV), your own sounds, your logo and, as the main device,
an export. You import a spool list under Settings › Data › **Export and import**, with the same preview and column
assignment as in FilMaNH on the computer.

## 9. Computer only

Some things need a keyboard and space, so they only work with FilMaNH on the computer:

- writing quotes and invoices, sending reminders, cancelling
- creating and editing customers, items and orders
- expenses, recurring invoices, tax, archive and DATEV
- setting up company and letterhead
- adding and repairing models and opening them in the slicer

If you tap one of these buttons on the station, it tells you where to go. If you don’t have FilMaNH on a computer yet,
it shows a QR code for the free download for Mac and Windows.
