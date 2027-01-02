# FilMaNH – User guide

*[Deutsch](../handbuch/README.md) · English · [iPhone app](iphone.md) · [Android app](android.md) ·
[Station](station.md)*

FilMaNH knows how much filament is left on your spools. After every print it deducts what was used, all by itself. The
program runs on your computer, without an account and without a cloud.

New here? The [Quick start](#quick-start) is enough to begin with. Look up everything else when you need it.

- [Quick start](#quick-start)

1. [Installation](#1-installation)
2. [First setup](#2-first-setup)
3. [How FilMaNH works](#3-how-filmanh-works)
4. [Overview](#4-overview)
5. [Spools](#5-spools)
6. [Printers](#6-printers)
7. [Check print file](#7-check-print-file)
8. [Print plan](#8-print-plan)
9. [History](#9-history)
10. [Projects](#10-projects)
11. [Models](#11-models)
12. [Statistics](#12-statistics)
13. [Shopping list](#13-shopping-list)
14. [Sales](#14-sales)
15. [Settings](#15-settings)
16. [Running in the background](#16-running-in-the-background)
17. [Keyboard and scanner](#17-keyboard-and-scanner)
18. [Data and privacy](#18-data-and-privacy)
19. [FAQ](#19-faq)

---

## Quick start

Five steps to your first print that does its own bookkeeping:

1. **Install and start.** Printers and computer have to be on the same network. More about this under
   [Installation](#1-installation).
2. **Add your printers.** FilMaNH looks for them on first launch. You confirm each one.
3. **Enter your spools.** FilMaNH recognizes Bambu spools with RFID when you load them. For all others, click **New
   spool** and type, for example, “sunlu petg white”. The catalog fills in the rest.
4. **Assign the spools.** Click a slot on the printer and choose which spool is in it.
5. **Print as always.** When the print is finished, the usage has been deducted.

That is all you have to set up. It is best to leave FilMaNH running in the background so it catches every print. If
you would rather be shown around, start the **Tour**, either on first launch or later under Settings › **Help**.

**What next?**

| I want to … | Here it is |
|---|---|
| know whether the filament is enough for a print | [Check print file](#7-check-print-file) |
| see what a print cost | [History](#9-history) and [Costs](#costs) |
| plan several prints | [Print plan](#8-print-plan) |
| get the stock exactly right | [Weigh](#weigh) |
| put labels or NFC tags on my spools | [Labels](#labels) |
| sort my 3D models | [Models](#11-models) |
| use my phone | [iPhone](iphone.md) and [Android](android.md) |
| write invoices | [Sales](#14-sales) |
| find out what is going wrong | [FAQ](#19-faq) |

## 1. Installation

The current version is on GitHub under [Releases](https://github.com/NikolausH76/FilMaNH/releases/latest).

**Mac** (Apple Silicon and Intel): Open `FilMaNH….dmg` and drag FilMaNH into the “Applications” folder. On
first launch, macOS asks whether you want to open an app from the internet. Apple has checked it, so you can agree.

Don’t start FilMaNH straight from the DMG, because updates don’t work there. If it has already happened, use the
**Move to Applications** button in the overview.

**Windows 10 and 11** (64-bit): Run `FilMaNH….exe`. If Windows says “Windows protected your PC”, click
**More info** and then **Run anyway**. You don’t need administrator rights.

**On the printer** there is nothing to change with Bambu Lab and the Snapmaker U1. Anycubic, the Elegoo Centauri
Carbon 2 and usually Flashforge need LAN mode, see [Other printers](#other-printers-experimental).

**Firewall:** If there is one between your computer and a Bambu printer, these ports have to be open: 8883 (status),
990 (print files) and, for the camera, 322 (video) or 6000 (still images).

## 2. First setup

On first launch FilMaNH offers you a **Tour**. It sets everything up together with you and then shows you every area.
The part being shown gets a frame, and a voice explains it in German or English. The speaker mutes it, the arrow keys
go back and forth, Esc ends the tour.

Then FilMaNH searches your network for printers and asks for each one whether it is yours.

![Printer found](images/02-setup-suche.png)

- **Access code:** FilMaNH takes it from Bambu Studio or OrcaSlicer if one of them is set up on the computer.
  Otherwise you find it on the printer under **Settings › WLAN**.
- **Password** (Prusa only): You find it on the printer under **Settings › Network › PrusaLink**.
- **Purchase price:** Optional. FilMaNH uses it to include the wear of the printer in the costs.
- **No printer found?** It may be on a different network, such as one for smart home devices. In that case enter the
  network, e.g. `192.168.2`, or the printer’s IP address.

If there are already prints on the SD card, you decide what happens to them:

![Prints on the SD card](images/03-setup-karte.png)

- **Start from now:** The old prints are left out.
- **Add earlier prints to the history:** You see them in the history and under Models. Nothing is deducted from the
  spools, and they don’t count in the statistics.

Finally, FilMaNH asks for the **Electricity price** and whether it should **launch at login**. It is best to say yes,
so it never misses a print.

No time right now? **Set up later** skips everything. You can catch up on it under Settings › Printers.

## 3. How FilMaNH works

**Every spool has a number**, #001, #002 and so on, and a remaining amount. If it is in the AMS or on the external
holder, it is assigned to that slot. FilMaNH assigns Bambu spools with RFID by itself. For all others it asks once
which spool it is.

**Every print is deducted.** FilMaNH reads from the print file how much was used from which slot and deducts it from
the spool. The flushing for color changes is included. If you cancel a print, only what was used up to that layer
counts. If the printer doesn’t report a layer, FilMaNH estimates from the print time.

**If the computer was off**, FilMaNH catches up on the prints the next time it starts, and also after sleep. Whatever
can’t be settled for sure, it asks you about, and one click is enough.

**Not deducted?** If a print had no spool or it is unclear how it ended, a red **Not deducted** banner stays at the
top of every page until you have settled it. You also get a notification.

**Weighing makes it exact.** From your weighings FilMaNH learns how far the real usage differs from the calculation.
From the second weighing on, it takes this into account for each filament. A **~** in front of a weight means that it
is an estimate.

Two special cases to look up:

- **Printer can’t be reached after a restart:** FilMaNH then goes by the start and the planned duration. Once the end
  is well past, it deducts the print. If the printer reports something else later, FilMaNH corrects the deduction.
- **Two filaments of the file in the same slot:** The printer skips the change including the flushing, so FilMaNH
  doesn’t deduct it either. A prime tower is printed anyway and does count.

## 4. Overview

![Overview](images/01-uebersicht.png)

Here you see at a glance what is running and what is waiting for you.

**Printers:** Whatever is printing is shown large at the top, with progress, time left, end and estimated cost. If
something is wrong, it says so right below: wrong material, a different color or a spool that won’t last. The rings
are your spools in the AMS, each in its color. A dashed ring means there is filament in the slot, but FilMaNH doesn’t
know which spool it is. Click the printer to open it. The bulb switches the light, the camera shows the [Live
view](#live-view).

**Did it turn out well?** FilMaNH asks this after every finished print. More under [Print details](#print-details).

**Figures at a glance** and **Recently printed** take you to spools, statistics and history with one click.

**To do** collects everything that needs you, the most urgent first. Every entry comes with its own button:

- Prints that are not deducted or whose [end is unknown](#end-unknown)
- Slots that hold something other than what is entered ([Matching](#matching-with-the-printer))
- Spools that should be dried, are almost empty or have no price
- Bambu spools whose RFID reading differs from the calculated amount by 15 percentage points or more
- [Maintenance](#maintenance) that is due
- In sales: tax returns, supplier invoices to pay, reminders, delivery dates in the next 7 days, recurring invoices
  and follow-ups

### Customize overview

![Customize overview](images/01b-anpassen.png)

The overview is yours to arrange. Right-click the page and choose **Customize overview**, or use the button at the
very bottom.

- **Move:** Drag a card to its new place, also into the other column. With the keyboard: select a card, then use the
  arrow keys.
- **Hide:** Click the minus or drag the card down into the tray.
- **Bring in more:** Click a card in the tray. **Print plan**, **Want to print**, **Almost empty**, **Costs per
  month** and **Open invoices** are waiting there too. Cards with nothing to show only appear once there is something.
- **Tidy up the sidebar:** The minus next to a page hides it. Its data stays. **Overview** and **Settings** are always
  there.

**Done** ends customizing, **Reset** restores the original layout. The layout only applies to this computer.

### Game

![Game](images/90-spiel.png)

Four more hours to go on that print? There is a game waiting in the sidebar under **Pastime**: Lola, Mandy and Rico
bring filament to the printer and keep dust mice, moths and spaghetti away from the print. It has 18 levels in three
workshops and is still an alpha version.

| Key | What it does |
|---|---|
| **Arrow keys** or **WASD** | walk, push spools |
| **Space** | jump, press again in mid-air for a flip |
| **X** | grab, build, shoot |
| **1**, **2**, **3** | switch character |
| **Esc**, **M** | pause, sound off |

A game controller works too. Each level has three stars: one for reaching the goal, one for four out of five filament
scraps and one for the present. At the **Workbench** in the level select room you trade filament scraps for upgrades.

The picture frames show your latest prints. The game changes nothing about your spools, history or printers. If you
don’t need it, hide it under [Customize overview](#customize-overview).

## 5. Spools

![Spools](images/05-spulen.png)

Your filament shelf on the screen. The spools look like the reels of their manufacturers, and the winding shows how
much is left. Click one, and everything about it appears on the right.

At the top you search and filter. **Full** means that nothing has ever been printed from the spool. To the right of
the filters you switch between **Grid** and **List** and between two kinds of reels: **Original** shows them as the
manufacturer makes them, **Clear** makes them all see-through. That way you can see what is left even on cardboard
reels.

The printer icon at the top prints labels for all spools you see at the moment. If new spools don’t have a label yet,
**Missing labels** appears and prints exactly those.

**Change several at once:** Click the tick at the top and then the spools, with the Shift key for whole rows. In the bar
at the bottom you change the location, print labels, mark them as dried or archive them. Shop, purchase date and price
are under **More …**.

**From a list:** **Import …** in the **…** menu at the top reads a CSV file: your own list from Excel or Numbers (save
it there as CSV) or the export from Spoolman or Bambuddy. FilMaNH recognizes the columns by their headings, and under
**Columns** you can assign them yourself. Only the filament or the material is required. If the catalog knows it, it
adds color code, density and empty spool weight. The preview shows what you will get. Spools you already have are left
out unless you tick them. Existing spools don’t change. **Export as CSV …** saves the spools you currently see.

### New spool

![New spool](images/04-neue-spule.png)

Type what it says on the reel into the search field, e.g. “sunlu petg white”. Filaments you have had before come
first, below them the **Catalog** with more than 7,000 types. Once you pick one, color, net weight and empty spool
weight are filled in. Your own filament presets from Bambu Studio and OrcaSlicer are there too. If you can’t find
yours anywhere, choose **Without catalog** and enter it yourself.

Everything else is optional:

- **Price:** This tells FilMaNH what your prints cost.
- **Quantity:** 3 creates three spools, each with its own number.
- **Remaining now:** For spools you have already used. Empty means full.
- **Empty spool:** The empty weight from the catalog. If it is wrong, enter the right one. FilMaNH remembers it for
  every new spool of this filament, in other colors too. Existing spools stay as they are.
- **Number:** If you leave it empty, the spool gets the next number that has never been used. For your own system,
  enter it yourself. You may reuse the numbers of empty, archived spools. With several spools, your entry applies to
  the first one, and the others take the next free numbers.

If a scale is connected to the computer, the button next to the field takes its weight. For **Remaining now**, FilMaNH
subtracts the empty spool weight right away.

![Choose a color](images/04c-farbe.png)

Without the catalog, you choose the **Color** from more than 80 filament colors, from **Matte** and **Silk** to
**Galaxy**, or mix it yourself. **+** adds up to eight colors for gradient filament.

**Even faster: barcode or shop link.** Both go into the search field.

- **EAN:** Scan or type the barcode on the reel or the box. The first time, you pick the matching filament. After that
  FilMaNH knows it and also fills in the price and shop from last time.
- **Shop link:** FilMaNH reads name, price and shop from the product page and suggests matching filaments. This
  doesn’t work with every shop, because some don’t share this data.

![Shop link](images/04b-shop-link.png)

Once the spool is created, you can print its label right away. You don’t need to create Bambu spools with RFID at all.
Loading them is enough.

### Spool details

![Spool](images/06-spule.png)

On the right you see the remaining amount, the location, the price and the history with every deduction. Click the
location to change it. **More** shows the rest of the details.

**Wrong deduction?** Click the entry in the history. You take back weighings and corrections there with **Undo**, and
prints in the print itself with **Undo deduction**.

**Use up the rest** appears when the spool is almost empty or falls below 30%. It shows single-color models in the
same material that you have printed before and that the remaining filament is still enough for.

![Spool menu](images/07-spule-mehr.png)

The **…** menu holds the other actions. Some of them reach further than you might think:

- **Edit:** Brand, product, material and color apply to all spools of this filament, and so does the **Rating** with
  stars. Price, location and number only apply to this one spool. If you change the number, the spool needs a new
  label and appears under **Missing labels** again.
- **Add photo:** Shows the real color, also for all spools of this filament.
- **Archive:** For empty spools. History and costs are kept. **Unarchive** brings the spool back. If another spool has
  its number by then, it gets a new one.
- **Delete** removes a spool for good, for example one you created by mistake. This only works as long as no print in
  the history is deducted from it.

**Price added later?** FilMaNH then recalculates the costs of the prints already deducted. If you change an existing
price, they stay as they are, unless you tick **Recalculate costs of past prints with the new price**.

### Weigh

![Weigh](images/08-wiegen.png)

Weigh the filament together with its reel and enter the weight. FilMaNH subtracts the empty spool weight and takes
over the rest. If the result is far from the calculated amount, it tells you. Then a print may be missing, or the
empty spool weight is wrong.

If the empty spool weight isn’t known, first enter it under **Edit** at **Empty spool**. If you correct it later,
FilMaNH recalculates from the last weighing.

**With a USB scale** (e.g. Dymo M5), the weight appears in the field by itself. **Apply** works as soon as the scale
has settled. You can still type the weight in. There is nothing to set up, and it doesn’t matter whether the scale
shows grams or ounces. Dymo scales turn themselves off after 3 minutes, then press their button. On Windows this has
not been tested with a real scale yet.

**Without a scale**, **Correct remaining** in the **…** menu sets the remaining amount directly.

### Labels

![Labels](images/09-etiketten.png)

The label shows number, color, brand and product, plus a QR code. Scan it and the spool opens. For new spools,
**Opened** is left blank so you can fill it in by hand. Under **On the label** you add more, such as the print
temperature, the location or the current **Remaining** amount.

Under **Print via** you choose the printer:

- **Brother QL via USB** (on the Mac, e.g. QL-570): FilMaNH prints without a driver and recognizes the loaded roll. If
  the format doesn’t match, it tells you instead of printing it wrong.
- **Any other printer** your computer knows: label printers from Brother, Dymo, Niimbot, Phomemo, Zebra or Rollo as
  well as the office printer with label sheets.
- **System print dialog …** is what you need to save a PDF, for example. Leave the scale at 100% there.

![Label sheets](images/09b-etiketten-bogen.png)

Under **Template** you find label rolls and sheets from Avery Zweckform, Herma and Avery (US Letter) with their
product numbers. If none fits, set up your own with **Custom size …**. If a sheet is already partly used, **Start at
label** carries on where it left off. Before the first sheet, a test on plain paper with **Print outlines** is
worthwhile. The preview shows exactly what comes out of the printer.

**NFC tag:** With a tag on the spool, just hold your phone to it. You can write tags with the phone apps and with the
station if it has an NFC reader. For other NFC apps, **NFC tag** in the **…** menu shows the content as a QR code, in
the open OpenSpool format. **Show right after adding** opens the window after every new spool.

You add spools with a factory chip in the open OpenPrintTag format, e.g. Prusament, with your phone: hold it to the
chip and tap **Create new spool**.

### Moisture

Open filament absorbs moisture. FilMaNH reminds you to dry it:

| Material | Reminder after |
|---|---|
| PETG, PCTG, PET | 30 days |
| TPU, TPE | 14 days |
| PA, PPA, PC, PVA, BVOH | 7 days |

The time counts from opening or from the last drying. If the spool is in an AMS with less than 20% humidity, there is
no reminder. **Dried** resets the time.

## 6. Printers

![Printer](images/10-drucker.png)

Every printer has its own page, which you open in the sidebar. While it is printing, you watch the part grow in 3D, in
the colors of your spools. The layer being printed glows. The rest hovers above it as a blue hologram. If the print
finishes while you are watching, it builds itself up once more as a timelapse.

The camera circles by itself and flies to the nozzle now and then. Drag to rotate the model, use the mouse wheel to
zoom, double-click to reset the view. If your computer is too slow for this, FilMaNH shows a simpler view.

Below are the filaments of the print with their spools. If a different one is loaded, click it and choose the right
one.

![Temperature](images/10e-temperatur.png)

**Temperature** shows nozzle, bed and chamber since the print started, on the H2D and H2C both nozzles. Move the mouse
over a curve to see value and time. What the printer doesn’t report is left out. After the print it stays until
everything has cooled down.

**The time left is usually more accurate than on the printer.** FilMaNH learns from your prints how long preparation
takes, and from 10% on it notices whether the print is running faster or slower than predicted. It then says
**adjusted**. Hover over it to see the printer’s own figure. For each printer this starts after three prints, and only
if it is measurably more accurate there.

**When a print starts, FilMaNH checks it** and warns you about:

- **Wrong material or a different color** than in the print file. **Assign spool** corrects the slot, **Ignore** hides
  the notice for this print.
- **A spool that won’t last.** You learn at what time it will be empty and whether there is a backup spool in the AMS.
- **Abrasive filament on a soft nozzle.** Carbon fiber, glass fiber and glow filament wear down stainless steel and
  brass. A hardened nozzle is better.

![AMS](images/11-drucker-ams.png)

Further down you see the printer and the AMS with your spools inside, plus humidity, temperature and a running drying
cycle. Click a slot to [assign a spool](#assign-a-spool), or drag one in from **Spools on the shelf**. Below that come
the humidity of the last 7 days, the external spool, the [maintenance](#maintenance) and the latest prints.

**Not connected?** FilMaNH checks the reason by itself and tells you at the top of the page what helps: printer off,
wrong network, wrong access code or blocked print files. You enter a new code right there.

Some printers are special:

- **H2D and H2C** have two external holders, left and right. An empty one is not shown.
- **H3C:** The AMS 3H shows nine slots, and the external inputs are called **external 1** to **external 9**.
- **P3C** with the AMS 3P (seven slots) is built in but has not been checked on a real printer yet.
- **Nozzles of different sizes:** The size is shown at the slot, e.g. “7 · ⌀ 0.6”. On the H3C this has not been
  checked with mixed nozzles yet.

### Live view

![Live](images/10c-live.png)

**Live** at the top right shows what the camera sees. X1, H2D, H2S, H2C and P2S deliver video, A1, A1 mini, P1P and
P1S single images. For video, **LAN Mode Liveview** has to be on at the printer. It is often off by default. FilMaNH
tells you if so.

Click the image to pop it out. It then carries on in a small window of its own while you do something else. Drag it
wherever you like. A click on it opens its menu with **Always on top** and **Close**. The bottom of the window shows
the time left, the layer and the time until the next color change, and you can turn each of them off. **Back into the
app** brings the image back in.

### Cameras

![Cameras](images/10f-kameras.png)

**Cameras** in the sidebar shows all printers at once. Click a picture to open the printer, **Full screen** fills the
whole screen. The entry is there once you have two cameras; before that, you open the page under Settings ›
**Printers**. The cameras only run while you are watching.

**+** adds your own network camera. Its address is in the camera’s manual or app: `rtsp://` for video (H.264), `http://`
for pictures (MJPEG or JPEG). This has not been checked with a real camera yet.

### Light and storage

**Light** switches the chamber light, if the printer has one.

**Storage** shows what is on the SD card or in the printer: camera recordings, timelapses and print files. **Delete
…** makes room, for a whole category or for single files. FilMaNH asks first and only deletes while the printer is
connected and not printing. It never touches system files and logs. It first saves the timelapses of your prints to
the computer, and print files too if **Keep print files** is on. Once the storage limit is reached, it deletes without
saving. **saved in FilMaNH** means you already have the file.

FilMaNH controls nothing else on the printer, except that on some brands it turns the camera on for the live view. It
doesn’t start prints and doesn’t change temperatures.

### Snapmaker U1

![Snapmaker U1](images/10d-u1.png)

The U1 works with the original firmware and with the Extended firmware. FilMaNH finds it on the network. If not, enter
its IP address. It needs no access code. Only if “Require Login” is on in the Extended firmware does FilMaNH ask for
the **API key**. It connects on port 80 or 7125.

- **Heads:** The four toolheads are called **T1** to **T4**, each with its own spool. FilMaNH creates Snapmaker spools
  with a chip by itself when you load them.
- **Deduct:** Every filament is deducted from the spool in the head that printed it. If a spool runs out and the U1
  carries on with another head (auto refill), FilMaNH splits the usage between both.
- **Prints while FilMaNH was off** come from the print history of the U1. Finished ones are deducted, cancelled ones
  appear under [End unknown](#end-unknown).
- **Live:** Smooth at 25 frames per second with the Extended firmware, about one frame per second with the original
  firmware.
- **Timelapses** stay on the U1. FilMaNH doesn’t fetch them.

**With Spoolman:** If your U1 reports its spools to Spoolman (Extended firmware), FilMaNH takes them over for each
head. It creates spools it doesn’t know yet. If FilMaNH is connected to the same Spoolman itself, the usage still only
counts once. NFC tags you assign in FilMaNH then also appear in Spoolman, where the Extended firmware looks for them.
How to set up the connection is explained under [Spoolman](#spoolman).

### Other printers (experimental)

FilMaNH also reads Klipper printers, Creality, Prusa, Anycubic, Elegoo and Flashforge. These connections are built
from the sources of open projects and checked in the simulator, but they have not been tried on a real printer yet. Do
you have one of these printers? Then a short [report](https://github.com/NikolausH76/FilMaNH/issues) helps us.

**What you need:**

| Brand | Models | Turn on at the printer | FilMaNH asks for |
|---|---|---|---|
| Klipper | all with Moonraker, e.g. Qidi, Sovol, Voron, Elegoo Neptune 4 | nothing | API key, if a login is required |
| Creality | K1 and K2 families, Hi, Ender-3 V3, K3 | nothing | nothing |
| Prusa | MK3.5, MK3.9, MK4/MK4S, MINI, XL, CORE One | nothing | password under **Settings › Network › PrusaLink** |
| Anycubic | Kobra 3, Kobra 4, Kobra S1, Kobra X | **LAN mode** | nothing |
| Elegoo | Centauri Carbon | nothing | nothing |
| Elegoo | Centauri Carbon 2 | **LAN mode** | access code, if one is set |
| Flashforge | Adventurer 5M and 5M Pro, AD5X, Creator 5 and 5 Pro, Guider 4 | usually **LAN mode** | access code (“Check Code”, 8 characters) |

**Be careful with LAN mode:** While it is on, the manufacturer’s app and printing via its cloud don’t work. With newer
firmware, Anycubic also removes the printer from your account, and it stays removed when you turn the mode off again.
You find it on the printer under **Settings › Network › LAN Mode**, with Flashforge in the network settings. The Check
Code is there too.

**What you get** (without a multi-material system, the slot is called **external**):

| Brand | Slots | Usage | Light | Live |
|---|---|---|---|---|
| Klipper | **Heads**, **MMU** (Happy Hare), **AFC**, **QIDI Box** | from the print file | if an output is named as a light, e.g. `caselight` | first camera in Moonraker |
| Creality | CFS with **A** to **D** | from the printer’s file list | if the printer reports one | older firmware only, still images |
| Prusa | **MMU**, on the XL **Heads** | from the print file | no | no |
| Anycubic | **ACE** with **Slot 1** to **4** | from the printer, often only after the end | Kobra S1 only | yes, after a few seconds |
| Elegoo | **Canvas** with **Slot 1** to **4** | shortly after the end | yes | yes |
| Flashforge | AD5X: **IFS** with **Slot 1** to **4**, Creator 5: **Heads** | from the printer | 5M Pro and Creator 5 | if there is a camera |

Good to know:

- **Cancelled prints** are estimated if the printer doesn’t report a layer: from the progress with Creality and
  Flashforge, from the print time with Prusa.
- **You have to enter the usage by hand** for files from a USB stick on Elegoo, and on the Creator 5 if more than one
  spool is possible. That printer only reports the total.
- **If FilMaNH was off,** it catches up on prints from the printer’s history with Klipper, Creality and Elegoo. Prusa,
  Anycubic and Flashforge don’t keep one. A cancelled print on the Centauri Carbon 2 then appears under [End
  unknown](#end-unknown).
- **Camera:** If it is off on Anycubic, Elegoo or Flashforge, FilMaNH turns it on for the live view and off again
  afterwards. The Anycubic turns its light on meanwhile. If there is no image with Elegoo, close other programs that
  show it. The printer only allows a few viewers.
- **Storage** shows and deletes print files on all brands except Flashforge, never during a print.
- **Spoolman** on a Klipper printer works as with the [U1](#snapmaker-u1).
- Kobra 2 and older Anycubic printers don’t work.

### Assign a spool

![Assign spool](images/12-zuordnen.png)

Click a slot, and FilMaNH asks: **Which spool is in this slot?** Matching spools come first, then the free ones, and
last those from other slots. If you choose one from another slot, it moves here. **Slot is empty** clears the
assignment.

If FilMaNH doesn’t know the spool yet, **New spool …** creates it and assigns it right away. This also works while the
print is already running.

### Matching with the printer

![Matching](images/11b-abgleich.png)

Bambu printers report what is set for their slots. If that doesn’t match your spools, FilMaNH asks. The buttons are
the answers:

- **Which spool is in there?** Material, color or RFID chip differ from the assigned spool, or none is assigned yet.
  Click **#… is in there** or look for the right one with **Other spool …**.
- **… is empty. … taken out?** The printer no longer sees any filament. **Yes, taken out** clears the assignment,
  **Still in there** keeps it, e.g. if only the filament was unloaded.

The printer can’t see the color of spools without a Bambu chip. It then only reports what was set on the printer or in
the slicer. Your answer applies until it reports something new.

### Maintenance

![Maintenance](images/10b-wartung.png)

The printer’s page shows its maintenance plan. FilMaNH counts the print hours and reminds you when something is due.
To start with, it suggests tasks that fit the model:

| Task | Interval |
|---|---|
| Check nozzle, clean hotend | every 200 print hours |
| Clean and oil the guides, lubricate the Z lead screws | every 3 months |
| Check belt tension | every 6 months |
| Clean the carbon rods (X1 and P1) | every 30 days |
| Check the air filter (enclosed printers) | every 6 months |

**Done** starts counting from zero. **Change** adjusts or deletes a task, **Add task** creates your own.

## 7. Check print file

![Check print file](images/13-druckdatei.png)

Is there enough filament? Find out before you print: export the sliced plate in Bambu Studio or OrcaSlicer as
`.gcode.3mf` and drag the file onto the FilMaNH window. Or click **Check print file**.

FilMaNH shows you which spools are enough, roughly what the print costs and how long it takes. If prints on this
printer usually take longer or shorter than the slicer says, the expected duration comes before the slicer’s figure.

If it says **enough together**, no single spool is enough, but two identical ones in a row are. If the file has
several plates, choose one at the top. **Selling price** works out what you could charge for the part, see
[Projects](#10-projects). **Schedule …** adds the print to the print plan.

## 8. Print plan

![Print plan](images/57-druckplan.png)

The print plan spreads your prints across the printers and tells you what is up next. FilMaNH only plans. You still
start prints in the slicer or at the printer, as before.

**To plan a print:** Drag the sliced file (`.gcode.3mf`) onto the page or click **Plan a print …**.

![Plan a print](images/58-einplanen.png)

Tell FilMaNH how many, by when, for which order and whether the print may **run overnight**. You see right away which
printer it would go to and when, whether it will be done in time and whether the filament is enough. If you don’t have
a file yet, **Just note it** stores the print under a name.

**On the page** you find:

- **Up next:** The next print for each printer and whether its filament is already loaded. **Open** opens it in the
  slicer.
- **Timeline:** One row per printer. Drag a print to another time or to another matching printer. It stays there until
  you right-click it and choose **Schedule automatically**. **List** shows the same by day.
- **Filament for the plan:** What all prints need together and whether it is enough.
- **Not scheduled yet:** Everything you have noted. **Choose file …** adds the print file, **Schedule** gives the
  print a time.

Right-click a print for everything else, e.g. **Edit …**, **Mark as printed** and **Remove from plan**.

**How prints are spread:** A file only goes to printers of the model it was sliced for. Prints with a due date come
first. None starts during quiet hours, but a long one may run into them. After that it matters whose filament is
already loaded and where the printer stands idle the shortest. If something is delayed, FilMaNH recalculates. You set
quiet hours and the time to change over under [Settings › Printers](#printers).

**Prints tick themselves off:** When you start a planned print, FilMaNH recognizes it and takes it out of the plan
once it is finished. If it is cancelled, FilMaNH schedules it again. The notification at the end of a print names the
next one.

## 9. History

![History](images/14-verlauf.png)

All your prints, day by day, with usage and costs. Click the image to see the print in 3D, or the row for all the
details. At the top you filter by period, result, printer and material. **CSV** exports the list for Excel and the
like.

**Delete:** Tick the prints, then click **Delete** and **Really delete**. Print file, photos and timelapse are removed
as well. The usage stays deducted from the spools.

### Print details

![Print](images/15-druck.png)

**Images.** The large photo is the last frame of the timelapse. For this, **Timelapse** has to be on when you send the
print. Printers like the P2S also record without a timelapse, and FilMaNH then uses the last frame of that recording.
Drag your own photos into the window or add them with **+**. **3D** shows the model in the colors of your spools.

**Timelapse.** You can play it and keep it with **Save …**, on the Mac right in a format that QuickTime plays. If it
is missing, **Find timelapse** fetches it from the printer.

**Filament and costs.** For each spool you see amount, purge waste and costs, split into material, electricity and
machine. If it says **Price missing**, a spool has no price. The link next to it takes you there.

**Did it turn out well?** FilMaNH asks this after every finished print: on the overview, on the printer’s page and on
your phone. **Waste** counts it as a failed print in the statistics; without an answer it counts as good. The question
goes away with the next print, after one day at the latest. You can turn it off under [Tracking](#tracking).

**What else you can do:**

- **Open in slicer** opens the stored print file. If the model comes from MakerWorld, **MakerWorld** takes you there.
- **Project** assigns the print to a [project](#10-projects), **Selling price** works out a price for it.
- **Mark as waste** (**…** menu): The part is unusable and counts as a failed print in the statistics.
- **Undo deduction** (**…** menu) returns the usage to the spools. After that, FilMaNH only deducts again when you
  click **Deduct**.

#### When something isn’t right

**Not deducted – choose a spool.** FilMaNH doesn’t know which spool to deduct from. Either none was entered in the
slot, or it was only put in after the print. Choose the right one and click **Deduct**.

**Deducted from the wrong spool.** In the **…** menu, click **Undo deduction**, choose the right spool, then
**Deduct**. This can happen with older printers such as the P1S and A1 mini. They only report which slot they print
from when the print starts. If FilMaNH wasn’t running then, it uses the registered spool with the same material and
color.

**Print file not available.** With **Enter usage …** you enter spool and grams yourself. There is no need to wait: the
button is already there while FilMaNH keeps looking for up to 15 minutes after the print. For Bambu spools FilMaNH
suggests an amount from the RFID reading, but it is only rough. **Find print file again** in the **…** menu gives it
another try. If you have printed the same thing before, FilMaNH uses the details from that print and deducts by
itself. Name, number of layers and duration have to match.

**The print file is missing every time.** The printer may not be storing sent files on its stick or card. On the X1,
the P2S and the H2 series this is a switch in Bambu Studio: **Device › Print Options › Store Sent Files on External
Storage**. If it is off, the printer’s page tells you.

**The spool ran out.** If the printer reports it as used up, FilMaNH sets it to 0 g and takes it out of the slot. The
rest of the print is deducted from the next one: the backup spool in the AMS or the one you load and assign. If the
empty spool still shows something left, use **Set remaining to 0**.

**Spool changed during the print.** The filament is then listed in sections, one per spool with its layers. Each
section is deducted separately.

**Objects skipped.** The full amount of the print file is deducted anyway. Weigh the spool once, and the stock is
right again.

**The print was cancelled.** The reason is at the top, all errors of the printer are under **Printer messages**.

### End unknown

![End unknown](images/16-druck-offen.png)

Sometimes FilMaNH doesn’t know how a print ended, for example because the computer was off. Then it asks you:
**Finished** or **Cancelled …** with the layer. After that the usage is deducted. If FilMaNH only found the print as a
file on the SD card, there is also **Not printed**.

To keep this rare, let FilMaNH run in the background. With Bambu printers, it can only find prints that ran entirely
without it through the SD card or USB stick in the printer. If neither is in there, the printer’s page tells you.

## 10. Projects

![Projects](images/17a-projekte.png)

A project brings together prints that belong together, such as all the parts of a lamp. You see filament, time and
costs at a glance and get a selling price as well.

**New project** creates one. Add prints with **Add prints**, or choose the project in the print itself.

![Project](images/17b-projekt.png)

**Purchased parts** are everything that doesn’t come out of the printer: LED strip, screws, shipping. With **Add
purchased part** you enter name, quantity and unit price. Drag photos of the part or the receipt onto the row. **Total
costs** adds up prints and purchased parts.

**The selling price** is made up like this:

1. Print costs from material, electricity and machine
2. plus your **Labour** times the hourly rate
3. plus the **Failed-print surcharge**. If the project already contains failed prints, their costs are included, and
   the surcharge gets smaller accordingly.
4. plus the **Markup**, your profit

Purchased parts are added without the failed-print surcharge. They only get the markup if you tick it. For shipping,
for example, you leave it off. The hourly rate and the defaults are under [Settings › Costs](#costs). You can change
the markup for each project.

**What to do with it:** **Quote** and **Invoice** create a draft with this price, **Save as item …** turns the project
into an [item](#items). **Print …** gives you an overview on A4, **CSV** exports the prints.

**Finished?** **Close** puts the project aside, **Reopen** brings it back. **Delete project** only removes the project
and its photos. The prints stay.

## 11. Models

![Models](images/17-modelle.png)

Your catalog: all the print models from your hard drive in one place, with a picture. For sliced files you see right
away how long the print takes and whether the filament is enough. Whatever you have already printed is there too.

**Add models:** Drag folders or files into the window or click **Add …**. FilMaNH reads 3MF, STL, STEP and OBJ. **The
files stay where they are.** FilMaNH doesn’t move or delete anything there on its own.

- **Use subfolders as collections** turns every subfolder into a collection.
- **Add new files in the folder automatically** checks at startup and every ten minutes. To check right away, go to
  **Folders** at the bottom and choose **Scan now** in the **…** menu. **Remove from catalog** there only removes the
  entry, the folder itself stays.
- Files that are only in iCloud or OneDrive are listed in the catalog but not downloaded. Their picture appears once
  they are on the computer.

**Finding models:** Filters such as **Favorites**, **Want to print**, **Never printed** and **Enough filament** are at
the top, above them your **Collections**. Right-click a model to mark it, put it into a collection, schedule it or
hide it. **Select several** does this for many at once.

![Model](images/18-modell.png)

**Opening a model:** On the left you find picture, tags, note and source, such as the link to the page it comes from.
On the right are your prints of it with costs and duration.

- **Print** shows every sliced file. **Schedule …** puts it into the [print plan](#8-print-plan), **Open in slicer**
  opens it. Files that aren’t sliced have no print time and no costs yet.
- **Files** takes more files, e.g. the project from the slicer. FilMaNH stores attached files as a copy. It suggests
  what you last had open in the slicer for you to **Attach**.
- In the **…** menu, **Merge with another model** combines two versions. **Detach** removes a print that doesn’t
  belong there.

On the station and in the phone apps you can browse the catalog, mark models and schedule them. Adding and sorting is
done on the computer.

### Repairing broken models

![Repair a model](images/18b-reparieren.png)

Some models from the internet have holes or other errors. FilMaNH checks STL and 3MF files and shows in the catalog
what would get in the way of slicing, e.g. **3 holes**. The **Broken** filter lists all of them. You can ignore
**minor errors, printable**.

1. Open the model and click **Repair …** next to the file.
2. Compare before and after. Drag to rotate both views, use the mouse wheel to zoom.
3. **Save** puts a new file next to the original, e.g. “Rubber duck repaired.stl”. The original stays as it is.

If a lot is missing, e.g. the back of a 3D scan, FilMaNH estimates the surface and shows it in orange. Take a close
look at the result in that case.

In 3MF projects, plates, painting and settings are kept. Only projects from PrusaSlicer become an STL. The repair runs
on your computer, nothing is uploaded.

### Duplicate models

![Duplicate models](images/18c-doppelte.png)

If the same model is on your disk more than once, the catalog shows the filter **Duplicates**. Click it to see what is
there several times:

- **Same file**: The content is exactly the same. **Move to trash …** clears away the extra file after asking you.
  Before that, FilMaNH compares both once more, and one file always stays.
- **Same shape**: The same model is in the catalog twice, e.g. as STL and as 3MF. **Merge …** turns it into one entry,
  both files stay. **Keep separate** hides the note.

## 12. Statistics

![Statistics](images/19-auswertung.png)

Where does the filament go, and what does it cost? Choose printer and period at the top. Click a month under **Costs
per month**, and the whole page shows only that month. **Back** takes you out again.

- **Key figures** compare with the period before. **Waste** means prints that were cancelled after the first layer or
  that you marked as waste. **Purge waste** is the filament lost during color changes, including the prime tower.
- **Where the money goes** splits up the costs: material, purge waste, electricity and machine.
- **By material**, **By printer**, the most expensive **Models** and **Purge waste by model** show where saving pays
  off.

![Colors and print times](images/19b-auswertung-zeiten.png)

- **Colors:** What you print most. The more grams, the wider.
- **When you print:** Print hours by weekday and time of day, plus the **Utilization** of each printer.
- **Reasons for cancellation:** The most common messages of cancelled prints.

![Humidity and estimate](images/19c-auswertung-feuchte.png)

- **Humidity and failed prints:** Do more prints fail with damp filament? You get the answer from 20 prints with a
  reading from the AMS. You can switch this off under Settings › Tracking.
- **Estimate vs. reality:** How far off the slicer is with time and weight.
- **Stock:** What your stock is worth, which spools nobody has touched for more than 6 months and which have been open
  and not dried for more than 60 days. This always applies to today, whichever period is selected.

Earlier prints that you took over from the SD card don’t count here.

## 13. Shopping list

![Shopping list](images/20-einkauf.png)

So you don’t run out of filament in the middle of a project: set a **Minimum stock** in spools for a filament, either
here or under Spool › Edit.

- **Reorder:** Filaments below their minimum stock, with shop and last price. Almost empty spools don’t count as
  stock. **Purchased** creates the new spool right away, **Copy list** copies the list to take along.
- **Running out soon** shows filaments that will last less than 4 weeks at your usage of the last 90 days, even
  without a minimum stock.
- **Almost empty, no minimum stock:** Here you can add one right away.

## 14. Sales

If you sell prints, this is where you write quotes and invoices, keep an eye on payments and prepare your taxes. It is
meant for businesses in Germany and Austria. Every invoice is also an e-invoice (ZUGFeRD, profile EN 16931): a PDF to
read, with embedded data for accounting software.

FilMaNH creates the documents and prepares the figures. Bookkeeping and tax returns stay with you or your accountant.

### Your first invoice

1. **Enter your company:** Settings › **Company**. Once the name is there, **Sales** appears in the sidebar.
2. **Check the number:** If you have written invoices with another program so far, enter the next free number under
   **Numbers**.
3. **Create an invoice:** Click **+** in **Invoices**. Type the customer’s name, then what you are selling, quantity
   and price. On the right you see the finished PDF.
4. **Issue:** From now on the invoice has its number and can’t be changed any more.
5. **Send it:** With **Email** or as a **PDF**. Once the money is there, click **Paid …**.

For larger jobs, an [order](#orders) is worthwhile. It keeps everything together, from the quote through prints and
delivery note to the payment. If you sell the same things again and again, create [items](#items) for them.

You can also view invoices, record payments and tick off follow-ups on the [iPhone](iphone.md), on
[Android](android.md) and at the [station](station.md).

### Company

![Company](images/32-einst-firma.png)

Settings › **Company** holds everything that appears on your documents. On the right you see a sample invoice with it.

- **Address and contact:** Name, owner or managing director, address, commercial register.
- **Tax:** **Small business** or **With VAT**, plus tax number and VAT ID. What else to set up if you charge VAT is
  under [Tax](#tax).
- **Bank and PayPal:** The IBAN is on every invoice, next to a GiroCode that banking apps can scan. Under **Other
  accounts** you enter a savings account, for example.
- **Letterhead:** Logo (PNG, JPG or SVG) and color. For more design options, see [Letterhead
  designer](#letterhead-designer).
- **Numbers:** The next number for each document type. **Change …** sets the format, e.g. RE-2026-0001, and whether
  counting restarts every year, every month or never. FilMaNH notes every change, which is your record for a jump in
  the numbers.
- **Defaults:** Language, payment term, early payment discount, validity of quotes, reminder deadline and reminder fee
  for new documents.
- **Gross prices for consumers:** New documents for private customers start with prices including VAT.
- **Default notice for consumers** (Germany only): With this sentence on the invoice, private customers are also in
  default 30 days after the due date, without a reminder (§ 286 (3) BGB).

### Email

FilMaNH can send documents and reminders directly. For this, enter your mailbox under **Settings › Email**. Without a
mailbox, your mail app opens instead.

Email address and password are usually enough, FilMaNH finds the **Mail server** itself. Then use **Send test email**
to send yourself a test.

- Some providers require a separate password for mail apps (app password), such as Gmail, iCloud and Yahoo.
- Outlook.com and Hotmail addresses don’t work. Microsoft no longer accepts a password for them.
- **Sender by purpose:** Invoices, reminders, quotes and contact can each have their own sender. If empty, the mailbox
  above is used.
- **Keep a copy in “Sent”** also files every message in your mailbox. FilMaNH never fetches any mail.

Before sending, you always see the finished message and can change everything. Only **Send** sends it off. The
password is stored in the computer’s keychain. If a station is the main device, it sends the messages, and the
password is stored on it in encrypted form.

### Customers

![Customers](images/34-kunden.png)

**+** adds a customer, a double-click edits one. At the top you filter by businesses, private customers, archive and
tags. The search field finds any detail, including contact persons and VAT IDs.

![Edit customer](images/41-kunde-bearbeiten.png)

- **Customer:** Business or private, address and contact details. Public authorities in Germany need the **Leitweg
  ID**. FilMaNH assigns the customer number if you don’t enter one.
- **Contact person** (for businesses): The **Main contact** appears in new documents and in the greeting.
- **Delivery addresses:** The one marked **Default for new documents** goes onto the document by itself.
- **Terms:** What you have agreed with this customer, such as payment term, early payment discount, discount, net or
  gross. New documents take it over.
- **Note:** Only for you.

Some of the terms deserve a closer look:

- **Payment method direct debit** enters the customer’s SEPA mandate in new invoices, without early payment discount,
  see [Direct debits](#direct-debits).
- **Delivery** remembers whether the customer wants post, email or **Email with XRechnung** and highlights the
  matching button in the document.
- **Invoice email** and **Copy to** apply to invoices, credit notes, reminders and statements. Everything else goes to
  the contact person.
- **Letter greeting:** FilMaNH builds it itself, e.g. “Dear Dr. Muster,”. Only enter something if it should read
  differently.
- **Dunning block** excludes the customer from reminders, until a certain date if you like.

**Check a VAT ID:** **Check** asks the EU service VIES whether the number is valid. This only happens when you click,
and the number and your own are sent to the EU. If you have a VAT ID of your own, you get a **Confirmation number** as
proof.

**Bring in customers:** In the **…** menu at the top, **Import …** reads a CSV file (e.g. from Lexware Office, sevdesk
or Excel) or a vCard. The **Preview** shows what will be imported. Customers you already have are left out unless you
tick them. You export from the same menu.

**Entered twice?** **Merge …** in the customer’s **…** menu moves documents, orders and everything else to the right
customer and deletes the duplicate. Otherwise, customers with documents can only be archived.

### Customer file

![Customer file](images/39-kundenakte.png)

Click a customer, and their story appears on the right: revenue, open amounts, how quickly they pay, plus contact
persons, orders, documents and payments. A click opens any entry. The **Change log** records when which detail was
changed.

**Activities:** Log calls, emails and meetings with **+**. A **Follow-up** reminds you on a certain day. When it is
due, it also appears in the overview under **To do**.

**Known accounts:** FilMaNH remembers which IBAN a customer pays from and recognizes them by it in the next bank
statement. **Forget** removes one.

**Statement …** (**…** menu) puts together the customer’s invoices on your letterhead. **Open items** shows what still
has to be paid, **Period** shows all transactions with a balance. Save it as a PDF or send it by email. Documents in a
foreign currency are not included.

**Data protection:** This is in the **…** menu too.

- **Export personal data …** (Art. 15 GDPR): All of the customer’s data and documents as a ZIP, plus a text with the
  mandatory information.
- **Restrict (data protection) …:** If a customer wants to be deleted but you still have to keep their documents, this
  immediately deletes everything that isn’t on the documents. The rest stays locked in the archive until the retention
  period ends. **Lift restriction** releases it again, but what was deleted doesn’t come back.
- **Anonymise …:** Only once all retention periods have ended. Documents, payments and change log then disappear for
  good, only the customer number remains. The periods are listed under [Archive](#archive).
- **Delete …:** Only for customers without issued documents.

### Items

![Items](images/42-artikel.png)

Create an item with **+** for anything you sell more often: name, price, unit, done. When you later type its name,
number or EAN in a document, FilMaNH fills in everything.

- **Tiered prices:** From a certain quantity, a different price applies. In the document it follows the quantity as
  long as you don’t change it yourself.
- **Cost per unit:** From this FilMaNH calculates the **Margin**. If the price is lower than the costs, it says
  **below cost**. **Price check** means that the markup from Settings › Costs isn’t reached.
- **EAN, commodity code, country of origin:** For e-invoice and customs.

**From a project:** **Save as item …** in the project takes over the selling price and the cost price per piece. After
that, the costs follow the project by themselves, for example when prints are added. Wait until all prints are
deducted and all spools have a price. Otherwise costs are missing and the price comes out too low.

**From a list:** **Import …** in the **…** menu at the top reads a CSV file. Only the **Name** column is required.
Tiered prices are written as “quantity: price”, several separated by “|”, e.g. “10: 11.50 | 50: 10”. The **Preview**
shows what can’t be read. Items you already have are left out unless you tick them.

Items used in a document can’t be deleted, only archived. FilMaNH then no longer suggests them.

#### Stock and storage place

![Item with stock](images/63-artikel-bestand.png)

Do you print ahead? Open the item and click **Track stock …**. FilMaNH then knows how many are finished and where they
are. For services, just leave it off.

- **Take out …** and **Put in stock …** change the stock, **Count …** sets it to the counted quantity. Made a mistake?
  In the **History**, **Undo** takes back an entry.
- **Storage place** and **Minimum stock** can be changed with a click on them.

**FilMaNH does a lot by itself:**

- A finished print goes into stock if its print file is linked to the item. Cancelled prints and waste don’t count.
  You can turn this off with **Put finished prints in stock automatically**.
- An issued delivery note takes the items out, an invoice only what no delivery note has covered yet. A cancellation
  puts them back.
- If there isn’t enough stock, you can still issue the document. The stock is then negative.

**Reprint:** With **Link print file …** you tell FilMaNH which file belongs to the item and how many pieces one print
makes. If the stock falls below the minimum, the item appears under **Reprint**. **Schedule …** puts as many prints
into the [print plan](#8-print-plan) as it takes to have enough again.

**Label …** prints name and number, with price, storage place, QR code and barcode if you like. Scan the code on the
computer, at the station or with a phone, and the item opens. Printers and templates are the same as for
[spools](#labels).

![Label for an item](images/64-artikel-etikett.png)

### Orders

![Orders](images/43-auftraege.png)

An order keeps together everything that belongs to a job: quote, prints, delivery note, invoice, working time and
files. You can always see what is finished, what still has to be delivered and what still has to be invoiced.

**+** adds an order. Title, customer and delivery date are enough. A **Priority** makes urgent ones stand out. If you
have already issued a quote, **Create order** in its **…** menu turns it into an order. Optional and alternative items
are not taken over.

The list is sorted by delivery date, and missed dates are red. At the top are four figures:

- **Order backlog:** What you can still invoice for confirmed orders
- **In prospect:** The value of your inquiries and quotes
- **Outstanding receivables:** What customers still owe you
- **Overdue:** What is urgent

An order can only be deleted as long as no document has been issued. Otherwise, right-click it to mark it as cancelled
or lost.

#### In the order

![Order](images/44-auftrag.png)

Every change is saved immediately. **Items** lists what the customer has ordered. Two bars show for each line how much
has been delivered and how much invoiced. If you track [stock](#stock-and-storage-place) for an item, you also see
what is in stock and what is still missing. **Schedule …** prints the rest.

**The status keeps up by itself.** You don’t have to maintain it, it follows documents, prints and time:

| Status | What has happened |
|---|---|
| **Inquiry** | no document issued yet |
| **Quoted** | a quote has been issued |
| **Ordered** | quote accepted, order confirmation or first invoice issued |
| **In progress** | something has been printed, time recorded or a part delivered or invoiced |
| **Finished** | all projects of the order are closed |
| **Delivered** | all items have been delivered |
| **Invoiced** | all items have been invoiced |
| **Paid** | everything is invoiced and no invoice is open any more |
| **Lost** | all quotes have been declined |

Click the status to set it by hand, also to **Cancelled**. A dot after it shows this. **Status from documents** lets
it follow along again.

Without any items, the **Order value** comes from the order confirmation or the latest quote that hasn’t been
declined.

#### Documents from the order

**Document** creates the next draft and fills it with what is still open:

- **Quote** and **Order confirmation:** all items
- **Delivery note:** what hasn’t been delivered yet
- **Invoice for the remainder** and **Pro forma invoice:** what hasn’t been invoiced yet
- **Advance payment invoice …:** a share (30% is suggested) or a fixed amount
- **Partial invoice …:** the items you tick
- **Final invoice:** the rest, with the advance payments already deducted. After an advance payment, **Invoice for the
  remainder** creates one too.

Customer, order number, delivery address and project are taken over. If you have already written documents without an
order, **Assign documents …** in the **…** menu adds them. They count in the totals but don’t change the progress of
the items. **Record supplier invoice** assigns an expense to the order.

#### Production and time

**Production** shows the order’s [projects](#10-projects) and how far their prints are. **Create project** starts a
new one, **Assign project …** takes an existing one. Once the first parts are finished, it says **Partial delivery
possible**.

**Time:** Type the activity and click **Start**. The stopwatch keeps running even if you quit FilMaNH. **Stop** rounds
up to full minutes. Forgot to start it? **Record time** adds the time afterwards.

**Bill** turns all open billable time into a draft invoice, with one line per activity. If you delete the draft, the
time is open again.

#### Finishing

![Finishing](images/44b-nacharbeit.png)

After printing, there is often more to do: remove supports, sand, check, pack. **Finishing …** below the items sets
what has to be done for each item. **Remember on the item for future orders** adds the steps to the next order
automatically.

A click on a step ticks it off for all pieces, another click undoes it. Right-click to enter only part of it, e.g. 12
of 25. The order only becomes **Finished** when all steps are done. You can also tick off steps at the Station and on
your phone.

#### Dates in your calendar

**Add to calendar** puts a date into the calendar on your computer. The calendar icon is next to the delivery date of
an order and on every open follow-up in the customer file. For open invoices, **Add to calendar** is in the **…** menu
and enters the day they are due.

Your calendar shows the entry and you confirm it. If the date changes later, click it again and delete the old entry
if it is still there. Once a date has passed, the button disappears. It works the same way on your phone.

#### Post-calculation

![Post-calculation](images/45-nachkalkulation.png)

Was the order worth it? **Post-calculation** compares **Plan** and **Actual**:

- **Contribution margin I:** revenue minus material, electricity, machine, purchased parts and supplier invoices
- **Contribution margin II:** your own work deducted as well, at the **Hourly rate for your work** from the settings
- **Margin:** what is left of the revenue

**Costs above plan** appears at more than 10% over the plan. If it says **Incomplete**, not all prints are deducted or a
spool has no price. Planned costs only exist if every line is an item with costs.

#### Files and history

**Files** takes drawings, 3D models, photos or the purchase order, up to 25 MB per file. They are included in every
backup. The **History** records what happened when and can’t be changed.

#### Collective invoice

Several delivery notes, one invoice: in **Quotes**, right-click an issued delivery note and choose **Collective
invoice …**. Tick the delivery notes to include, also from other orders of the same customer. **Create invoice** turns
them into a draft, structured by delivery note. They are then marked **invoiced**. If you delete or cancel the
invoice, they are open again.

#### Material traceability

Does your customer need proof of what was used for printing? For delivery notes that belong to an order or project,
FilMaNH lists part, date, printer, material, color, spool and **Batch** for each print. In the draft, **Attach** adds
it to the delivery note, **Save …** saves it as a PDF. For an issued delivery note, you find it in the **…** menu. The
batch comes from the details of your spool.

### Quotes and invoices

![Invoices](images/35-rechnungen.png)

**Quotes** holds everything that comes before the invoice: quotes, order confirmations, delivery notes and pro forma
invoices. **Invoices** holds invoices, credit notes and series. **+** creates a new one, a right-click shows what you
can do with a document. **To remind** shows overdue invoices whose last reminder deadline has passed as well.

#### Draft

![New invoice](images/36-rechnung.png)

A new document is a **Draft**. It is saved as you type, and on the right you see the PDF. You can change or delete it
at any time.

- **Customer:** Type name, number or town. You can add a new customer right there. **Without customer record** puts
  the address only in this document. The customer brings their terms along.
- **Date:** Invoices always carry the day you issue them. **Date of supply** is a day or a period.
- **Payment:** **Not yet paid** with a payment term and, if you like, an early payment discount. If the customer has
  already paid, choose how, and the invoice confirms receipt.
- **Tax:** FilMaNH chooses the tax case by country and VAT ID and puts the matching note on the document, e.g. for
  supplies within the EU, reverse charge or exports. Goods to countries outside the EU, including Switzerland, are an
  export. For services only, e.g. design work, choose **Service outside the EU, not subject to VAT**.
- **Prices:** **Net** or **Gross**. When you switch, FilMaNH converts the prices.

**Paid in cash?** FilMaNH is not a till and keeps no cash book. Record cash receipts in your till. The invoice only
notes that the money arrived there.

#### Line items

![Quote with heading and optional item](images/46-angebot-positionen.png)

As you type, FilMaNH suggests items and earlier lines, ↓ and Enter take one over. Enter in the price of the last line
starts the next one.

The **…** menu next to each line offers more:

- **Discount, item number …:** A discount for this line only, plus details for e-invoice and customs. A **Discount**
  below the totals applies to the whole document.
- **Heading, text, subtotal, page break:** Structure longer documents.
- **Optional item** (extra, if wanted) and **Alternative item** (instead of another one): Only in quotes. The customer
  sees the price, but they don’t count towards the total. When you turn the quote into an invoice, FilMaNH asks which
  of them to include.
- **Save as item …:** Remembers the line for next time.

**Texts:** Introduction and closing come from the [text templates](#text-templates) and can be changed in the
document.

#### More details

**Add details** below the texts brings in what not every document needs:

- **Delivery address**, if it is different
- **References:** order number, project, contract or delivery note
- **Foreign currency:** currency and rate with its source. The VAT is then also shown in euros on the document (§ 16
  (6) UStG). GiroCode, direct debit and small-amount invoices are only available in euros.
- **SEPA direct debit**, see [Direct debits](#direct-debits)
- **Shipping and customs:** shipping method, tracking number, weight, Incoterms, EORI number
- **Attachments:** PDF, images, CSV, XLSX or ODS. At most 20 files, 10 MB each, 20 MB in total. They are then embedded
  in the PDF and in the e-invoice.

#### Advance payment and final invoice

For larger jobs you invoice in stages. You choose the **Type** in the draft. From an
[order](#documents-from-the-order) you create these invoices directly.

- **Advance payment invoice:** Money before the work is done.
- **Partial invoice:** For a part that is already finished. It is not deducted in the final invoice.
- **Final invoice:** **Deduct advance payment …** deducts the advance payments with number, date and tax. **Balance
  due** states the rest.

#### Pro forma invoice and delivery note

**Pro forma invoice:** For customs, not for payment. It has its own number and no e-invoice. Enter **Shipping and
customs** and, for each line, commodity code and origin.

**Delivery note:** Items and quantities without prices. If you entered prices in the draft, the invoice takes them
over later.

#### Issuing

**Before issuing** lists what is still missing, e.g. the VAT ID for a supply within the EU.

**Issue** shows number, recipient, date and amount for a final check. After that the document is fixed: it can be
neither changed nor deleted, and the PDF stays as it is. If you made a mistake, [Cancelling](#cancelling) helps.

**Small-amount invoices** up to €250 gross (Austria €400) need no recipient. Without one they contain no e-invoice.
This only applies in euros and only with VAT or as a small business, not to tax-free supplies abroad, final invoices,
direct debits and distance sales.

#### Issued documents

- **PDF** saves the document.
- **Email** opens the finished message with the PDF attached. Public authorities and customers with **Email with
  XRechnung** also get the XRechnung.
- **Paid …** records the [payment](#payments-on-the-invoice), partial payments too.
- **Send reminder …** appears as soon as an invoice is overdue, see [Payment reminders](#payment-reminders).

In the **…** menu you turn one document into the next: a quote into an order confirmation or invoice, an invoice into
a delivery note. There you also find **Copy as draft**, **Save XRechnung …** and, for quotes, **Accepted** and
**Declined**. If you issue an order confirmation or invoice from a quote, the quote counts as accepted automatically.

The **History** shows when the document was issued, sent, paid or reminded. **Keep until** states the end of the
statutory period, see [Archive](#archive).

### Cancelling

Issued documents are never deleted, and their numbers stay without gaps. Instead there is **Cancel** in the **…**
menu.

- **Invoice:** FilMaNH immediately issues a credit note for the whole amount. If the customer has already paid, it
  appears there as a refund. **Refunded …** records that you have returned the money.
- **Only part of it is wrong?** **Create credit note** in the **…** menu corrects single lines.
- **Advance payment invoice:** If a final invoice has already deducted it, cancel the final invoice first.
- **Quote, order confirmation, delivery note and pro forma invoice** are then marked **Cancelled**. **Open again**
  undoes this.

### Recurring invoices

![Series](images/47-serien.png)

For everything that comes up regularly, such as a maintenance contract. The quickest way is to start from an invoice
you already have: **Make recurring …** in the **…** menu. To start from scratch, go to **Invoices** and choose **+** ›
**New series …**.

Set how often, from when and until when. On the right you see the next dates. This choice matters:

- **Check as draft:** You see every invoice before it goes out.
- **Issue right away:** FilMaNH issues it by itself.

Write `{month}`, `{quarter}`, `{year}` or `{service_period}` in the subject or the lines, and FilMaNH fills in the
period. “Maintenance {month}” becomes “Maintenance December 2026”.

**If FilMaNH was off,** it catches up on missed dates. Address and direct debit mandate come fresh from the customer
each time. If something doesn’t work, the invoice stays a draft or the series stops. The overview tells you about
both.

On the page of the series you change the template and the settings. **Create now** brings the next date forward,
**Pause** skips dates until **Resume**. If you delete the series, its invoices are kept.

### Payments

![Payments](images/48-zahlungen.png)

Who has paid? Your bank statement answers that the quickest. The number next to **Payments** in the sidebar shows
overdue invoices you could send a reminder for.

#### Bank statement

1. Download the statement from your online banking or from PayPal. FilMaNH reads **camt.052, camt.053, camt.054** (XML
   or ZIP), **MT940** and **CSV** from any bank.
2. Click **Import bank statement …**. For CSV, FilMaNH shows you how it understands the columns. You can change this.
3. FilMaNH suggests the matching invoice for each transaction. **Accept … sure matches** matches all those with a
   green dot at once.

Even if two statements overlap, nothing is imported twice. FilMaNH leaves out pending transactions.

FilMaNH recognizes a payment by the invoice number, by the amount (also with early payment discount) and by the
customer’s account. It also recognizes combined payments, partial payments, overpayments and returned debits.

**No matching suggestion?** **Other …** or **Match …** opens the transaction. There you look for the invoice yourself
and say what happens to a difference: **Rest stays open**, **Rest as discount** or **Rest as bank fee**. **Hide**
makes private items and account fees disappear. **Undo match** on right-click reverses a mistake.

If a **Returned debit** comes in, FilMaNH reverses the payment, and the invoice is open again.

#### Payments on the invoice

**Paid …** on the invoice records a payment by hand. If the customer pays the reduced amount within the discount
period, the invoice counts as paid.

Not everything is a payment. **Settle without payment …** in the **…** menu closes an invoice without any money coming
in:

- **Early payment discount** and **Bank fee** for small differences
- **Allowance** if you meet the customer halfway
- **Bad debt** if you will no longer get the money

Allowance and bad debt need a reason. On the accrual basis, discount, allowance and bad debt reduce the VAT in the
month in which you record them (§ 17 UStG).

**Paid too much?** This appears as **Customer credit** on the invoice. In the **…** menu you record that you have paid
it back (**Refund credit …**), or use it for another invoice (**Offset against another invoice …**).

**Typing mistake?** **×** next to the payment removes it again.

#### Open items

![Open items](images/49-offene-posten.png)

Who owes you what, and since when? **Open items** shows it sorted by customer. Click a band at the top, e.g. **31–60
days**, to filter the list. With **Cut-off date** you see how things stood on an earlier day, for the annual accounts,
for example. **PDF** and **CSV** save the list.

#### Direct debits

With SEPA direct debit you collect invoices yourself. Set it up once:

1. Enter your **Creditor ID** under Settings › **Company**. You get it from the Bundesbank, in Austria from the
   Nationalbank. **Direct debit lead time** sets how many days after the invoice the amount is collected, 14 by
   default.
2. For the customer, set the payment method to direct debit under **Terms**, and in their file under **SEPA mandates**
   use **+** to enter the mandate they signed for you. For businesses there is the **B2B direct debit**. A mandate
   expires after 36 months without a debit.

From then on, new invoices to this customer carry the direct debit by themselves, without early payment discount. The
invoice also announces the collection, so you don’t need a separate pre-notification.

To collect, go to Payments › **Direct debits**. **Create direct debit file …** saves a file (pain.008) that you upload
in your online banking. If an invoice lacks something, the reason is next to it. If the day is too early, FilMaNH
takes the next bank working day.

With **Record payments on the collection date**, the invoices count as paid on that day. Without the tick, FilMaNH
waits for the bank statement. If the bank didn’t accept the file, use **Discard …**. Payments already recorded stay in
place: remove them in the invoice with **×**, then collect again.

### Payment reminders

![Send reminder](images/37-mahnen.png)

When an invoice is overdue, **Send reminder …** opens a finished letter. FilMaNH suggests level, new deadline and
text, from the friendly **Payment reminder** to the **Final reminder**. **Create** files the reminder for good, then
choose **PDF** or **Email**.

If the customer has more overdue invoices, tick them, and everything goes into one letter.

**What you may charge** is worked out by FilMaNH according to the law. You decide whether to use it:

| | Germany | Austria |
|---|---|---|
| **Default interest** for businesses | base rate + 9 points (§ 288 BGB) | base rate + 9.2 points (§ 456 UGB) |
| **Default interest** for consumers | base rate + 5 points | 4% |
| Default begins | 30 days after the due date or after the first reminder | on the day after the due date |
| **Flat-rate compensation €40.00** | businesses only (§ 288 (5) BGB) | businesses only (§ 458 UGB) |

- Private customers in Germany are only in default after a reminder, unless the invoice carries the **Default notice
  for consumers** (see [Company](#company)).
- **Reminder fee:** From the second reminder on, FilMaNH suggests your default. The first reminder, which is what puts
  the customer in default, must not cost anything. The fee is offset against the flat-rate compensation.
- FilMaNH comes with the base rate. If a new one is missing, the dialog tells you, and the next update brings it.

**Exclude a customer from reminders:** Set a **Dunning block** in their **Terms**, with an end date if you like.

#### Dunning run

![Dunning run](images/50-mahnlauf.png)

Remind everyone at once: Payments › **Dunning run** lists overdue invoices by customer. Those whose last deadline has
passed are ticked.

1. Check the ticks. **One letter per customer** combines several invoices.
2. **Create … reminders**.
3. **Save all as PDF …** for printing or **Email** for each letter.

After a **Final reminder**, nothing is ticked any more. Then the next step helps.

#### Statement of claim

If someone doesn’t pay despite reminders, the debt collection agency, lawyer or court needs a statement. In
**Customers**, right-click the customer and choose **Statement of claim …**. FilMaNH adds up principal, interest,
reminder costs and flat-rate compensation.

**Copy text for the court claim** puts the figures on the clipboard, ready for the online application for a court
payment order.

### Expenses

![Expenses](images/51-ausgaben.png)

This is where the invoices you receive go: filament, spare parts, electricity, software. FilMaNH reminds you before
one is due or an early payment discount expires.

#### Recording a supplier invoice

![Supplier invoice](images/52-ausgabe.png)

Drag the invoice into the window, as a PDF, e-invoice or photo.

- **E-invoices** (XRechnung, ZUGFeRD, Factur-X) are filled in completely by FilMaNH, which also checks mandatory
  details, totals and tax.
- **For other PDFs and photos** you type in the details. The file is already attached.

If FilMaNH knows the supplier, it fills in their defaults. It creates new ones when you click **Record**. If something
doesn’t add up, it says so at the top, for example if the tax doesn’t match the rate or you already have the invoice.

- **Category:** The cash-basis profit statement sorts by this, e.g. **Materials and goods** or **Software and
  subscriptions**. **Low-value assets** go up to €800 net (Austria €1,000), above that they are **Fixed assets**.
- **Tax case:** With **By country: …** FilMaNH chooses itself. Invoices from the EU are an acquisition and need the
  supplier’s VAT ID, for all other countries it uses § 13b. If goods come from outside the EU, e.g. filament from
  China, choose **Import (import VAT)** yourself.
- **Amounts:** One amount is enough, FilMaNH works out the others. **Another rate or category** splits an invoice.
- **Order:** This makes the invoice count in the order’s [post-calculation](#post-calculation).

The original file is stored unchanged. FilMaNH shows an e-invoice on the right in a form you can read. If the supplier
has credited you something, tick **Credit note from supplier**. Recorded it wrong? **Cancel …** on right-click, as
long as nothing has been paid.

#### Suppliers

**Suppliers** shows who you buy from and how much. Under **Defaults** you store what is the same on every invoice,
e.g. category, payment method or early payment discount. You can only delete suppliers without invoices, otherwise
choose **Archive**.

#### Pay

Transfer all open invoices at once: **Pay** ticks whatever is due in the next 7 days or whose early payment discount
expires by then. **Create transfer file …** saves a bulk transfer (pain.001) for your online banking. All you need
beforehand is your IBAN in the company details.

Direct debit, card and PayPal are paid automatically, so these invoices are listed separately. **Record payments on
the execution date** works as for [direct debits](#direct-debits). Here, **Discard …** also removes the payments that
were recorded with the file and aren’t on the bank statement yet.

#### Cash-basis profit

**Cash-basis profit** compares income and expenses per month, by the day of payment. **PDF** saves it as provisional:
depreciation, private withdrawals, payments to the tax office and expenses without an invoice are missing. It does not
replace a tax return.

### Revenue

![Revenue](images/38-umsatz.png)

**Revenue** shows how your year is going: net revenue, money received, open amounts and revenue per customer. Small
businesses see how close they are to the threshold. Only your own currency counts, and a note at the top mentions
documents in another one. **CSV** saves any table.

#### Contribution margin

![Contribution margin](images/53-deckungsbeitrag.png)

Revenue is not profit. **Contribution margin** shows what is left after costs, per customer, item or order. For
orders, the real costs from the [post-calculation](#post-calculation) count, otherwise the costs of the item.

A **!** means incomplete. Then a spool price is missing, for example, or a print has not been deducted. Hover over it
to see what is missing.

#### Key figures

- **As of today:** What is open, overdue or due soon. A click takes you there.
- **Quote conversion:** How many of your quotes are accepted, by count and by value.
- **Payment time:** How long your customers take and who takes the longest.
- **Top customers and items:** The ten with the highest revenue.

### Tax

![Tax](images/54-steuer.png)

FilMaNH works out your returns to the tax office and reminds you of the deadlines. **You have to submit them
yourself:** You enter the figures in Mein ELSTER or FinanzOnline or upload the file there.

First set what applies to you under Settings › **Company** › **Tax**. Your tax assessment or your accountant can tell
you:

- **Taxation basis:** **Accrual basis** counts an invoice when the work is done, **Cash basis** only when the money
  comes in. Advance payments always count when they are paid.
- **VAT return:** monthly, quarterly or annual only.
- **Permanent filing extension** (Germany only): Every VAT return is due one month later. If you file monthly, also
  enter the **Special advance payment**, which FilMaNH deducts in December.
- **EC Sales List:** monthly or quarterly, as soon as you have a VAT ID. In Austria it follows the UVA.
- **Distance sales in the EU:** For sales to consumers in other EU countries through the One-Stop-Shop (OSS). FilMaNH
  then uses the VAT of the destination country.

#### Deadlines

**Deadlines** lists all returns of the year with their status. Once you have submitted one, click **Mark as filed …**
in the return. If the figures still change after that, FilMaNH lets you know: **Changed since filing**. Then you
submit a corrected return.

| Return | Germany | Austria |
|---|---|---|
| VAT return (UVA) | 10th of the following month, one month later with permanent filing extension | 15th of the second month after the period |
| annual only | 31 July of the following year | |
| EC Sales List | 25th of the following month | end of the following month |
| OSS | end of the month after the quarter | same |

If a deadline falls on a weekend or a nationwide public holiday (Austria: also Good Friday and 24 December), the next
working day applies, except for OSS. Regional holidays don’t count.

**FilMaNH warns you before you reach a limit:**

| Limit | Germany | Austria |
|---|---|---|
| Small business | €25,000 in the previous year, €100,000 in the current year | €55,000, in the current year €60,500 |
| Cash basis | €800,000 revenue in the previous year | €110,000 |
| Monthly VAT return | more than €9,000 VAT in the previous year | more than €100,000 revenue |
| Quarterly VAT return | more than €2,000 VAT in the previous year | |
| Monthly EC Sales List | supplies to the EU of more than €50,000 in a quarter | follows the UVA |
| Distance sales | €10,000 | €10,000 |

Instead of the returns, small businesses see their revenue and the threshold.

#### VAT return

![VAT return](images/55-voranmeldung.png)

The table follows the form, with the same field numbers. Click one, and you see every document behind it. The input
tax comes from your [expenses](#expenses).

- **PDF** and **Document list** (CSV) are for transferring and filing.
- **File for FinanzOnline** (Austria) saves the UVA (U30) as XML. This needs the 9-digit tax number in the company
  details.

#### EC Sales List

**ESL** lists supplies and services to businesses in other EU countries, per VAT ID in whole euros. If a number is
missing or hasn’t been checked, it says so next to it, see [Customers](#customers). Upload **File for ELSTER** (CSV)
or **File for FinanzOnline** (XML) there.

#### OSS

Here you see how close you are to the **Threshold** of €10,000, and below it the return for the quarter by country.
**CSV** saves it so you can transfer it to the portal: in Germany at the BZSt, in Austria in FinanzOnline.

### Archive

![Archive](images/56-archiv.png)

Tax › **Archive** is for the day someone asks questions.

- **Data export for tax audit:** In a tax audit, the tax office wants your data in electronic form (§ 147 (6) AO).
  **Export …** packs it into a ZIP that audit software such as IDEA can read.
- **Process documentation:** FilMaNH writes a draft for you describing how invoices are created and backed up in your
  business. You fill in the parts in square brackets yourself.
- **All sales data:** A ZIP with everything, in case you are moving or want a copy of your own.
- **Customers whose periods have ended:** Their data has to be deleted unless there is a reason not to (Art. 17 GDPR).
  **Anonymise …** takes you to the customer.

**This is how long you have to keep records,** counted from the end of the year:

| Record | Germany | Austria |
|---|---|---|
| Invoices, credit notes, supplier invoices, bank statements | 8 years | 7 years |
| Quotes, order confirmations, pro forma invoices, reminders | 6 years | 7 years |
| Process documentation | 10 years | 7 years |
| Delivery notes | until the invoice | 7 years |

The period starts at the end of the calendar year. It doesn’t end as long as the tax office can still change the tax
(assessment period). If in doubt, ask your accountant. FilMaNH never deletes anything on its own.

### For the accountant

**For the accountant …** at the top of **Invoices** packs everything for a period into a ZIP: your documents and
reminders as PDFs, the supplier invoices in the original and lists as CSV. Choose the period, **Save …**, send it off,
done.

**Does your accountant use DATEV?** Tick **DATEV booking batch** (Germany only). They tell you what to enter, and
FilMaNH remembers it:

- **Adviser number**, **Client number** and **Chart of accounts** (SKR 03 or SKR 04)
- **Debtors** and creditors: all in one collective account or each with an account of their own. K-1001 then becomes
  11001, for example.
- different **Accounts**, if wanted. If empty, those of the chart of accounts apply. Only for revenue with 0% VAT do
  you have to enter the account yourself.

Payments, early payment discounts and bank fees are only included if you tick **Also book payments, cash discounts and
bank charges**. Otherwise the accountant books them from the bank statements. The batch is not finalized, the
accountant does that after checking it. If a document in a foreign currency lacks the rate, saving stops with a note.

### Letterhead designer

![Letterhead](images/33-briefbogen.png)

Logo and color aren’t enough for you? **Design letterhead …** under Settings › **Company** shows the page exactly as
it will be printed. Every change applies to new documents. Issued ones keep their look.

- **Template:** **Classic**, **Modern**, **Compact** or **Empty** as a starting point.
- **Insert:** Text, image, line, shape, footer or logo. Drag them into place, use the handles to change the size,
  double-click to edit text.
- **Insert field** adds a detail from the company data, e.g. the IBAN. If you change it there, it changes here too.
- **Layers** on the left: What is at the top lies in front. The eye hides, the lock locks.
- **Font:** Six are included. **On this computer** uses an installed one, **Load font …** a TTF or OTF file.
- **Stationery:** Choose the PDF from your print shop or an A4 image. Page 2 is used for the following pages.

Address field, info block and items stay fixed according to DIN 5008 so that the window envelope fits. If an element
lies in the address field or covers the info block or the text, it gets a red outline.

**Keys:** Elements snap into place when you drag them, but not while you hold ⌘ (Windows: Ctrl). Arrow keys move by
0.5 mm, with ⇧ by 5 mm. ⌘Z undoes, ⌘D duplicates, ⌘+ and ⌘− zoom.

### Text templates

![Text templates](images/40-textvorlagen.png)

FilMaNH comes with texts for documents, reminders and emails. If you want your own, open Settings › **Company** ›
**Text templates** › **Edit …**.

1. Choose the purpose on the left, e.g. **Invoice** or **First reminder**, and the language at the top.
2. **Create own template from this** starts with the built-in text.
3. Write. On the right you see the preview with real values.
4. Tick **Default for new documents** so that it applies from now on.

If you have several, choose the one you want next to **Texts** in the document and when sending reminders.

**Placeholders** are replaced with the real values when you issue the document. You insert them with **{ }**, and the
menu only shows those that fit. The most important ones:

| Area | Placeholders |
|---|---|
| Customer | `{salutation}`, `{customer}`, `{customer_number}`, `{contact}` |
| Document | `{number}`, `{date}`, `{due}`, `{valid_until}`, `{subject}`, `{order_ref}`, `{order_no}`, `{project}`, `{delivery_date}` |
| Period | `{service_period}`, `{month}`, `{quarter}`, `{year}` |
| Amounts | `{amount}`, `{net}`, `{open}`, `{discount}`, `{discount_amount}`, `{discount_date}` |
| Print | `{material}`, `{weight}`, `{print_time}` from the document’s project |
| Reminder | `{dunning_level}`, `{invoices}`, `{fee}`, `{interest}`, `{deadline}`, `{several}` |
| Company | `{company}`, `{sender}` |

The document already has the greeting above the text, so `{salutation}` is meant for emails.

**Show text only sometimes:** `{if discount}…{else}…{/if}` shows the first part if there is a value, otherwise the
second. Example:
`{if discount}If you pay by {discount_date}, deduct {discount}.{else}Payable by {due} without deduction.{/if}`.
`{if not discount}` reverses it. In reminders, `{if several}` applies to letters covering several invoices.

## 15. Settings

**Settings** is in the sidebar, on the Mac also in the FilMaNH menu (⌘,).

### General

- **Appearance:** Light, dark or like the system.
- **Colors:** **Colorful** or **Neutral**. Neutral takes away the individual colors of icons and cards.
- **Language:** Seven to choose from. If you don’t choose one, the system language applies.
- **Keep running when closed** and **Launch at login:** It is best to leave both on, so FilMaNH never misses a print.

### Notifications

![Notifications](images/21b-einst-mitteilungen.png)

For each occasion you choose whether **Computer** and **Phone** notify you. On by default:

- **Finished**, on both
- **Trouble**, on both: the printer has stopped, cancelled or is no longer reachable in the middle of a print. If you
  paused or cancelled it yourself, nothing appears. Only printers that do not say who pressed pause (most except Bambu
  Lab) still report after a minute.
- **Pause coming up**, on both: 5 minutes before the print stops for inserts or a color change.
- **Spool will run out** and **New spool detected**, only on the computer

Turn on the rest when you need it: **First layer done**, **Halfway**, **Bed cooled down** (the part can be removed),
**Spool almost empty**, **AMS too humid** (from 50%), **Drying finished** and **Maintenance due**.

Below that:

- **Notifications on this computer:** When this is off, none appear here. The phone keeps notifying.
- **Even when the phone app is closed:** Off by default. When on, notifications reach your phone right away through the
  free app ntfy. Get it, tap **+** there and enter the topic FilMaNH shows you. Only the printer’s name and the
  occasion are sent, for spools also the number and filament, never the name of the print, through ntfy.sh. Anyone who
  knows the topic can read along; **New topic** locks them out. With **Own server** you use your own. For iPhones it
  needs `upstream-base-url: "https://ntfy.sh"`, otherwise the message arrives late.
- **Sounds:** For **Finished** and **Error**. With **Choose file …** you use your own, up to 15 seconds long.

### Printers

![Printer settings](images/22-einst-drucker.png)

**Add:** **Search network** finds new printers. If one is on a different network, enter that network next to it or go
straight for the printer’s IP address. The same fields help with a new address or a new access code: the button then
reads **Update**, and assignments and history are kept.

**Print hours so far:** Enter what the printer’s display says. FilMaNH counts on from there.

**Chamber light:** **On at print start** and **Turn off after the print**, right away or after up to 30 minutes. After
a cancelled print the light stays on so you can see what is going on. Both only work while FilMaNH is running.

**Print plan:** No planned print starts during **Quiet hours**, 10 pm to 7 am by default. **Time to change over** is
the break between two prints, 15 minutes by default.

### Costs

![Costs](images/23-einst-kosten.png)

From these details FilMaNH works out what a print costs:

- **Currency and VAT:** Preset for your country. **Gross** or **Net** determines how prices are shown and entered.
- **Electricity:** **Electricity price** per kWh and the power of the printer. If you don’t enter any, FilMaNH uses
  Bambu’s measured average, e.g. 80 W for the A1 mini with PLA. For printers without a measured value, such as the
  Snapmaker U1, it says **Power missing** until you enter it.
- **Printer purchase:** Purchase price divided by **Service life**. €799 over 5,000 print hours is €0.16 per hour. The
  amount always counts with the current purchase price, for older prints too. Without **Include in costs** it is left
  out.
- **Selling price:** Hourly rate, **Markup** and **Failed-print surcharge** for the price calculator. The hourly rate
  only applies to your working time, never to the print time.

### Company and email

These two belong to sales and are explained there: [Company](#company) and [Email](#email).

### Tracking

![Tracking](images/24-einst-erfassung.png)

- From when on a spool counts as **almost empty**
- whether FilMaNH learns from weighings and creates Bambu spools with RFID by itself
- **Keep print files:** File and image or only the image, and how much space they may take up at most
- **Download timelapses:** Once after the print. After that you no longer need the printer for them.
- **Take print files from the slicer:** If you print from Bambu Studio or OrcaSlicer on this computer, FilMaNH takes
  the file straight from there. That way the usage is deducted even if the printer doesn’t hand over the file.
- **Humidity in statistics:** Shows **Humidity and failed prints** there. Humidity is recorded even if the switch is
  off.
- **Ask after a print: did it turn out well?** On by default.

### Phone

![Phone](images/28-einst-iphone.png)

**Show QR code** pairs a phone: tap **Pair with computer** in the app and scan the code. You can pair as many as you
like. Under **Paired devices** you remove one again.

![Pair phone](images/29-iphone-koppeln.png)

The first time, the system asks whether FilMaNH may accept connections. Choose **Allow**, on Windows for private
networks. If it still doesn’t work on Windows, **Allow** next to **Windows Firewall** sets it up.

The connection stays on your network and is encrypted. What the apps can do is described in the handbooks for
[iPhone](iphone.md) and [Android](android.md).

### Station

![Station](images/30-einst-station.png)

The [FilMaNH Station](https://github.com/NikolausH76/FilMaNH-Station) is a touch display next
to your printers, with a scale and a label printer if you like. This is how you pair it:

1. Turn on **Allow station**.
2. Choose this computer on the station.
3. Both show the same six-digit code. If it matches, click **Allow**.

![Pair station](images/31-station-koppeln.png)

If the station can’t find the computer on Windows, **Allow** next to **Windows Firewall** helps here too. What the
station can do is described in the [handbook for the station](station.md).

### Station as main device

The station can also take the lead. It then tracks the prints around the clock, and your computer may be off. You use
FilMaNH on the computer as before, and everything you change ends up on the station.

**How to do it:**

1. **Search for station**, then **Pair** and allow the code on the station. If FilMaNH doesn’t find it, enter its IP
   address. Your router shows it.
2. **Transfer …** sends all data to the station, only the timelapse videos stay here.
3. Once the station has confirmed the takeover, FilMaNH restarts. Done.

A new station without a screen is listed as **new, no display**. **Set up** pairs it without a code, see [Station
without a display](station.md#without-a-display).

After that you also set its Wi-Fi, its language and its time zone here, update it or restart it.

**Good to know:**

- **Pair your phones once again,** because they now talk to the station. FilMaNH shows the QR code under Settings ›
  **Phone** as before. The same applies after bringing the data back.
- **If the station is off,** this computer connects to the printers itself after about 15 seconds. You see the current
  print and the live view. Usage is only deducted again once the station is back.
- **Different versions** are reported at the top of the window. If the station is newer, **Update** takes you to the
  update of FilMaNH. If it is older, update it under Settings › **Station**.
- **Bring back …** makes this computer the main device again, with all the station’s data. The station then carries on
  working with it. **Bring back and unpair …** separates it completely.
- **Station broken?** **Continue without the station** uses the latest state, which this computer records every 30
  seconds. Photos and timelapses of prints since the transfer stay on the station.

### Data

![Data](images/25-einst-daten.png)

**Backup:** FilMaNH backs up every day and keeps the last 14 versions. **Back up now** makes one right away, **Restore
…** brings a version back.

The backups are in the data folder too, so on the same disk. If that breaks, they are gone as well. That is why you
should choose another drive, a USB stick or a cloud folder under **Second folder**. If it isn’t available at the
moment, FilMaNH makes the copies later.

**What is included:** Spools, deductions, prints and settings. Photos, print files and timelapses are too large for
this. They are in the **Data folder**. If you move to a new computer, copy it along.

**If something breaks:** If the database is damaged, FilMaNH repairs it at startup or uses the last readable backup.
It tells you what happened. If disk space gets low, it warns you in good time.

**Export** and **Import:** All data as a JSON file. An import replaces the current data, which is kept as a backup.
**Print history** saves all prints with costs as CSV.

**Invoices in old backups:** If an old version lacks documents you have issued since, FilMaNH warns you before
restoring it. It won’t assign their numbers again afterwards.

**With a station as the main device**, the backups are on its SD card and on a USB stick, if one is plugged in. This
computer also keeps a daily copy. **Restore …** and **Import** then replace the data on the station.

### Spoolman

Do you use Spoolman? Then the two keep each other up to date. Enter the address under Settings › **Data**. **Check**
shows what goes in which direction, **Connect** gets it going. They sync every minute.

- **New spools** appear on the other side, with filament and manufacturer.
- **Usage** goes both ways. What other printers deduct in Spoolman appears in FilMaNH as **From Spoolman**.
- **Location, batch, note and NFC tags** are synced. If both sides change at the same time, FilMaNH wins.
- **Delete:** Spools you delete in FilMaNH only disappear from Spoolman if FilMaNH created them there and none of the
  filament has been used there. The other way round, Spoolman deletes nothing in FilMaNH.
- **Disconnect** stops the syncing. If you connect again, everything is caught up.

**Just moving over once?** **Import from Spoolman** reads the spools from the server or from an export file, without a
permanent connection.

Spools with a diameter other than 1.75 mm always stay in Spoolman.

### Updates and About FilMaNH

![About FilMaNH](images/26-einst-ueber.png)

FilMaNH checks for updates every hour and downloads them in the background. They are installed at the next start or
right away with **Install version …**. What has changed is listed under **New in …**. You can turn off both. Every
update is checked for authenticity before it is installed.

The **Filament catalog** keeps itself up to date. **Update** fetches the latest one right away.

**Diagnostics** › **Copy** helps us if something doesn’t work, see [FAQ](#19-faq).

**Recommend** copies the link to FilMaNH. **Support FilMaNH** takes you to Ko-fi. FilMaNH stays free. If you like, buy
us a coffee.

### Help

This handbook, searchable and in your language. **F1** opens it from anywhere. Under **Tour** you start the
introduction again, all of it or from a certain chapter.

## 16. Running in the background

If you close the window, FilMaNH keeps running and tracks your prints. You can tell by its icon: on the Mac at the top
right of the menu bar, on Windows at the bottom right next to the clock.

During a print, the icon turns into a spool in the color of the filament. On the Mac the progress is next to it, on
Windows it appears when you hover over the icon. If several printers are printing, you see several spools.

**Can’t see the icon?** Windows 11 hides new icons behind the **^** arrow. Drag it from there onto the taskbar.

**To quit completely:** **Quit** in the icon’s menu, on the Mac also ⌘Q.

## 17. Keyboard and scanner

![Commands](images/27-befehle.png)

The one shortcut worth remembering: **⌘K** (Mac) or **Ctrl+K** (Windows). Type what you are looking for, a spool, a
customer, a print, or what you want to do, e.g. **New order**.

| Mac | Windows | What it does |
|---|---|---|
| ⌘K | Ctrl+K | search and commands |
| F1 | F1 | help |
| ⌘[ or ⌘← | Alt+← | back, the back button of the mouse works too |
| ⌘] | Alt+→ | forward again |
| ⌘F | Ctrl+F | search, in the sales lists |
| ⌘N | Ctrl+N | create new, in the sales lists |

**Drag instead of click:** A print file dropped on the window is checked. Images dropped on a print or project become
photos. Files dropped on a model are attached.

**Barcode scanner:** Scan the label of a spool or an [item](#stock-and-storage-place), and it opens. The EAN of a new
reel opens **New spool**.

## 18. Data and privacy

In short: everything stays with you. No account, no cloud.

- **All data is on your computer,** including print files, photos and timelapses. You open the folder under Settings ›
  **Data** › **Data folder**.
- **Access codes and passwords** for mail and cameras are in the system keychain.
- **The camera image** comes straight from the printer or your own camera, only while you are watching, and is not
  saved.
- **On the printer**, FilMaNH only reads. It switches the chamber light, on some printers the camera for **Live**, and
  only deletes files you select under **Storage**.
- **From the slicer**, FilMaNH only reads the print files that Bambu Studio and OrcaSlicer store while printing. You
  can turn this off under [Tracking](#tracking).

**On the network**, FilMaNH only answers if you have paired a phone or turned on **Allow station**. The connection is
encrypted, and only paired devices get any data (port 47474 or one of the next nine).

**If a station is the main device,** the data including the access codes is on it. This computer fetches a copy of the
stock every 30 seconds.

**On the internet**, FilMaNH only does this:

- check for updates and download them, refresh the filament catalog
- send emails through your mail provider if you set up a mailbox
- send notifications through ntfy if you turn that on: only the printer’s name and the occasion, for spools also the
  number and filament
- read the page of a shop link if you paste one
- check a VAT ID with the EU service VIES if you click **Check**
- use the Spoolman address you enter yourself

The full privacy statement: [DATENSCHUTZ.md](../DATENSCHUTZ.md) (German and English).

## 19. FAQ

### Printers and connection

**The printer isn’t found.** Is it switched on and on the same network? If it is on a different one, enter the network
or its IP address under Settings › Printers.

**The printer shows “connecting …” although it is switched on.** Printers only allow a few connections at the same
time. Bambu Studio, OrcaSlicer and Home Assistant take one each, the Bambu phone app doesn’t. Close one of them.
FilMaNH keeps trying by itself and catches up on the print.

**“macOS denies FilMaNH access to the local network”.** Turn on FilMaNH in System Settings under Privacy & Security ›
**Local Network** and restart it. The **Open System Settings** button in the overview takes you there. If it is
already on, turn it off and on again.

**The printer has a new IP address.** FilMaNH finds it again by itself after a few minutes. If not, click **Search
network** under Settings › Printers and then **Use new address**.

**“Wrong access code”.** The code on the printer has changed, e.g. after a reset. Open the printer in the sidebar and
enter the new one there.

**Do I have to turn on LAN mode or developer mode?** Not with Bambu Lab and Snapmaker. Anycubic, the Elegoo Centauri
Carbon 2 and usually Flashforge need LAN mode, see [Other printers](#other-printers-experimental).

**Live shows no image.** If it says “Video over LAN is off on the printer”, turn on **LAN Mode Liveview** at the
printer. If it says “Camera busy”, close other live views, for example in Bambu Studio.

### Stock and costs

**The stock is off.** [Weigh](#weigh) the spool once. FilMaNH learns from every weighing and calculates more
accurately afterwards.

**“Price missing” in the costs.** A spool of the print has no price. Enter it under Spool › **Edit**, and FilMaNH
recalculates the costs.

**The computer was off during a print.** No problem. The next time it starts, FilMaNH catches up on the print and
deducts it, even if the printer is off by then.

**How do I get a photo of the finished part?** Turn on the timelapse in Bambu Studio when you send the print. This is
set for each print separately. Or add a photo of your own in the print.

### Getting help

**Something doesn’t work.** Write to us on GitHub, ideally right after it has happened:

1. In FilMaNH, go to Settings › About FilMaNH › **Diagnostics** › **Copy**.
2. On GitHub, open the [Fehler melden / Report a bug](https://github.com/NikolausH76/FilMaNH/issues/new/choose) form
   and paste the diagnostics there.

The diagnostics show what the printers last reported and what FilMaNH made of it. They don’t contain serial numbers,
addresses, access codes or the names of your prints.

---

© 2026 N. Hass. FilMaNH is an independent project and not affiliated with any printer manufacturer.
