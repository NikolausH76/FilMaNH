# FilMaNH – User guide

*[Deutsch](../handbuch/README.md) · English · [iPhone app](iphone.md) · [Android app](android.md) · [Station](station.md)*

FilMaNH keeps track of your filament spools and deducts what every print uses, automatically. It runs locally on
your computer and reads from the printers on your network (Bambu Lab, Snapmaker U1, experimentally also Klipper, Creality, Prusa, Anycubic, Elegoo and Flashforge); on a printer it only deletes files you
confirm.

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

## 1. Installation

Download from [Releases](https://github.com/NikolausH76/FilMaNH/releases/latest).

**macOS** (Apple Silicon and Intel): open `FilMaNH_…_universal.dmg` and drag FilMaNH into “Applications”. The app
is notarized by Apple; on first launch just confirm that you want to open an app downloaded from the internet. Don’t
run it directly from the DMG – updates can’t be installed there. If FilMaNH does run from the DMG, the overview offers
**Move to Applications**.

**Windows 10/11** (64-bit): run `FilMaNH_…_x64-setup.exe`. If you see “Windows protected your PC”:
**More info › Run anyway**. No administrator rights needed.

Your computer and printers need to be on the same network. With Bambu Lab and the Snapmaker U1, nothing has
to be changed on the printer; Anycubic, the Elegoo Centauri Carbon 2 and usually Flashforge need LAN mode (see [Other
printers](#other-printers-experimental)). FilMaNH connects to Bambu printers on ports 8883 (status) and 990 (print
files), and for the camera image on 322 (video) or 6000 (still images) – if there is a firewall in between, they must
be open.

## 2. First setup

On first launch FilMaNH welcomes you and offers a **tour**. It accompanies the setup and then shows step by step what
to enter where – printer, costs and VAT, business, your first spools – and every area of the app. The part being shown
gets a frame, with a voice-over in German and English (the speaker turns it off). **Continue** or → goes to the next
step, **Back** or ← to the previous one, Esc ends the tour. If you already use FilMaNH, it is offered once after the
update.

Then FilMaNH searches your network for printers and asks for each one whether to add it.

![Printer found](images/02-setup-suche.png)

- **Access code:** If Bambu Studio or OrcaSlicer is set up on the computer, FilMaNH takes the code from there.
  Otherwise you find it on the printer under **Settings › WLAN**. For Flashforge and the Elegoo Centauri Carbon 2 see
  [Other printers](#other-printers-experimental).
- **Password** (Prusa): on the printer under **Settings › Network › PrusaLink**, see [Other
  printers](#other-printers-experimental).
- **Purchase price** (optional): for the machine costs, see [Settings](#15-settings).
- **No printer found:** If the printer is on a different subnet (e.g. a separate network for smart-home devices),
  enter that subnet like `192.168.2` or the printer’s IP address.

Next, FilMaNH asks what to do with prints that are already on the SD card:

![Prints on the SD card](images/03-setup-karte.png)

- **Start from now:** older prints are left out.
- **Add earlier prints to the history:** they show up in History and Models, but nothing is deducted from spools,
  and they don’t count in Statistics.

Finally, FilMaNH asks for the **electricity price** per kWh (for the electricity cost of prints) and whether to
**launch at login** – recommended, so FilMaNH follows every print.

**Set up later** skips the setup; you can add printers any time under Settings › Printers.

## 3. How FilMaNH works

- Every spool has a number (#001, #002 …) and a remaining amount.
- A spool in the AMS or on the external holder is assigned to that slot. **Bambu spools with RFID** are created
  automatically when loaded. For any other spool FilMaNH asks once which spool it is.
- **When a print ends**, FilMaNH reads from the print file how much filament each slot used and deducts it from
  the spool, including the flushing for colour changes. If a print is cancelled, only the layers actually printed
  are deducted. If the printer reports no layer, FilMaNH estimates the share from the print time. If two filaments of the file are in the same slot, the printer skips the change between them including the flushing; FilMaNH does not deduct that flushing (a prime tower is printed anyway and counts).
- **If your computer was off or asleep**, FilMaNH catches up when it wakes up or starts next with whatever the printer
  did in the meantime. If the printer cannot be reached then, FilMaNH decides from the start and the planned duration:
  once the expected end is well past, it deducts; if the printer later reports otherwise, it corrects that.
  Anything it cannot settle for sure appears as a notice that you confirm with one click.
- **Not deducted?** If a print is over but not deducted (e.g. because no spool was assigned), a red **Not deducted**
  banner appears at the top of every page until it is settled, and you get a notification.
- **Weighing** makes the stock exact. From your weighings FilMaNH learns how far the real consumption of each
  filament differs from the calculation and takes that into account from the second weighing on (can be switched
  off under Settings › Tracking).
- **“~”** in front of a weight means estimated, may be slightly off. Weighing makes it exact again.

## 4. Overview

![Overview](images/01-uebersicht.png)

- **Printers** on the left, printing ones first: for the current print a progress bar with time left, end, layer
  and estimated cost; notices about this print (wrong material, different colour, abrasive filament, spool won’t
  last) right below. Then the slots of each AMS: every spool as a ring in its colour with number, colour and remaining
  amount, the loaded slot marked, a slot with filament but no assigned spool dashed; plus the AMS humidity and
  temperature and a running drying cycle. Next to it the external spool. Click a printer to open it. The card’s
  header shows the state and total print hours, on the right **Light** and **Live** (see [Printers](#6-printers)).
- **Key figures:** stock in kilograms, plus this month’s prints, costs and print time. Click to open the spools or the
  statistics.
- **Recently printed** with amount and cost.
- **To do** on the right, each with the matching action:
  - A print whose end is unknown ([End unknown](#end-unknown)): **Finished** deducts it with one click if all spools
    of the print are known, otherwise **View**.
  - Prints not deducted, including those whose print file could not be obtained.
  - Slots that don’t match what the printer reports ([Matching with the printer](#matching-with-the-printer)).
  - [Maintenance](#maintenance) that is due, with **Done**.
  - Spools in a printer that have been open too long ([Moisture](#moisture)), with **Dried**.
  - Spools in a printer without a price, with **Enter price** – only once any spool has a price.
  - Bambu spools whose remaining amount according to RFID differs from the calculated one by 15 percentage points or
    more: **Weigh** or **Ignore**. Spools weighed in the last 7 days are left out.
  - Tax returns that are due ([Tax](#tax)), at most three, with **Open**; red once the deadline has passed.
  - Supplier invoices that need paying or whose early payment discount is about to expire: **Pay**
    ([Expenses](#expenses)).
  - Invoices to remind – overdue, last reminder deadline passed, no **Final reminder** yet, no dunning block:
    **Dunning run**.
  - Orders whose delivery date is within the next 7 days or has already passed and that haven’t been delivered yet:
    **View**.
  - Recurring invoices that are on hold or whose last invoice was not issued, with **View**; drafts from recurring
    invoices with **Check**.
  - Due follow-ups for customers, at most three, with **Show**.
  - Almost empty spools; **Show** opens them in the spool list.

The most urgent items come first. If there are many, **Show all …** shows the rest.

### Customize overview

![Customize overview](images/01b-anpassen.png)

Right-click the page › **Customize overview**, or use the button at the very bottom:

- **Move:** drag a card, also into the other column. With the keyboard: select a card, then use the arrow keys.
- **Hide:** click the minus, or drag the card down into the tray.
- **Add:** click a card in the tray or drag it onto the page. You can also choose **Print plan**, **Want to print**,
  **Almost empty**, **Costs per month** and – once your company is set up – **Open invoices**. A card with nothing to
  show stays away until it has something.
- **Sidebar:** the minus next to a page hides it. **Overview** and **Settings** always stay. Only the entry is hidden,
  the data remains.

**Done** ends customizing, **Reset** brings back the original layout. The layout applies to this computer.

### Game

![Game](images/90-spiel.png)

**Game** in the sidebar: Lola, Mandy and Rico bring filament to the printer and keep dust mice, moths and spaghetti away
from the print. 18 levels in three workshops. The game is an alpha version: playable, but still in the works.

- **Arrow keys** or **WASD**: walk, push spools. **Space**: jump, press again in mid-air for a flip.
- **X**: grab, build, shoot. **1**, **2**, **3**: switch character. **Esc**: pause, **M**: sound off. A game controller
  works too.
- Three stars per level: completed, four out of five filament scraps collected, present found.
- At the **Workbench** (the vise in the level select room) you trade filament scraps for upgrades.

The picture frames show your latest prints. The game doesn't change spools, history or printers, and your progress stays on
this computer. To hide the entry in the sidebar, use [Customize overview](#customize-overview).

## 5. Spools

![Spools](images/05-spulen.png)

Filter by state (Full, Opened, Almost empty, Empty, Archive), material, brand and location; search; view as **Grid**
or **List**. Full means nothing has been printed from the spool yet. **Print labels** (icon at the top) prints labels for all spools shown.
**Missing labels** appears as soon as new spools have no label yet (including spools created on a phone) and prints
exactly those.
In the grid, spools look like their brand’s own spool; if FilMaNH doesn’t know it, a neutral one is shown.
**Clear** (to the right of the filters) shows them all on a clear spool that makes it easy to see how much is left;
**Original** brings back the brands’ spools.

The **sort order** (number, fill level in either direction, name, brand, material, last used, newest first) is
remembered. Click a spool to show it to the right of the list; filters, search and scroll position stay as they
are.

### New spool

![New spool](images/04-neue-spule.png)

Type brand, material or colour into the search field, e.g. “sunlu petg white”. Filaments you already have are listed
first under **Existing**, below them the **Catalog** with more than 7,000 filaments; picking one fills in colour, net
weight and empty spool weight. Optionally add the price (gross or net), location and **Quantity**: 3 creates three
spools, each with its own number. If a filament is not in the catalog: **Without catalog** and enter it yourself. Your
own filament presets from Bambu Studio and OrcaSlicer are in the catalog too.

**Number:** leave it empty and the spool gets the next never-used number. For your own storage system, enter it
yourself – also the number of an empty (archived) spool, whose old label goes with it. The number of a spool in stock
is taken. With several spools, the first gets the number you entered, the others the next free ones.

**Remaining now** is for a spool that is already in use; empty means full. **Empty spool** is the empty weight from
the catalog. If it is wrong, enter the right one: FilMaNH remembers it and uses it for every new spool of this
filament, in other colours too. Existing spools stay as they are.

With a scale connected, the scale button next to **Remaining now** and **Empty spool** takes the weight; for
**Remaining now** FilMaNH subtracts the empty spool weight.

Under **More details**: net weight, VAT, purchase date, shop, batch and EAN.

![Choose a colour](images/04c-farbe.png)

The **Color** then comes from more than 80 filament colours, sorted by **Standard**, **Matte**, **Silk**, **Galaxy**,
**Transparent** and **Multicolor** – or you set it yourself. **+** adds more colours (up to eight) for gradient and
multicolour filament.

The search field also takes an **EAN** (barcode on the spool or box) and a **shop link**:

- **EAN:** scan or type it and press Enter. The first time, pick the filament and FilMaNH remembers the EAN. Next
  time the filament is already selected, with price and shop of the last spool.
- **Shop link:** paste the link to the product page. FilMaNH reads name, price and shop from the page and suggests
  matching filaments from the catalog; price (in your currency) and shop are filled in. This doesn’t work with every
  shop – some don’t provide this data.

![Shop link](images/04b-shop-link.png)

After creating, FilMaNH offers to print the label right away. Bambu spools with RFID don’t need to be created – just
load them.

### Spool details

![Spool](images/06-spule.png)

Remaining amount, location (slot or shelf; click to change it), material, price, moisture, **Rating** and every
deduction in the history. If the remaining amount is only estimated, **Not weighed since …** appears.
**More** shows the remaining value and price per kg, accuracy, batch, when the spool was added, opened and dried,
Bambu ID, EAN, the learned **Correction** (applies from the second weighing), minimum stock and note.

Click an entry in the history to see its source and accuracy. Weighings and corrections can be reverted there with
**Undo**, prints in the print with **Undo deduction**.

If the spool is almost empty or below 30 %, **Use up the rest** lists single-colour models in the same material that
you have printed before and that the remaining filament is still enough for.

![Spool menu](images/07-spule-mehr.png)

**Weigh** and **Print label** are below the remaining amount, **Close** (×) hides the spool. In the **…** menu: Edit,
Correct remaining, Change location, Another spool like this, NFC tag, Add photo (or change and remove it), Archive (or **Unarchive**) and Delete. A **photo** applies to all spools of
this filament and shows the real colour in the circle at the bottom right of the spool; without a photo, the circle shows the filament’s
texture in its colour – glossy for silk, sparkling for galaxy.

**Delete** removes a spool for good, e.g. one created by mistake or an empty one that’s no longer needed. This only
works as long as no print in the **History** is deducted from it; once those prints are deleted there, the spool can
be deleted too. Otherwise **Archive** – that keeps history and costs.

The **Rating** (1–5 stars) applies to the filament, i.e. to all spools of that kind; clicking the same star again
clears it. Under **Edit** you can enter EANs by hand, several separated by commas (e.g. with spool and refill). You
can also change the **Brand**, **Product**, **Material** and **Color** there (with the same colour choice as when
creating); this applies to all spools of this filament.

Under **Edit** you can also change the **Number**, with the same rules. The label then counts as missing and appears
under **Missing labels**. If you bring back an empty spool with **Unarchive** whose number another spool now has, it
gets a new number.

If a spool only gets a **price** later, FilMaNH recalculates the costs of the prints already deducted from it.
If an existing price changes, past costs stay as they were – unless you tick **Recalculate costs of past prints
with the new price**.

### Weigh

![Weigh](images/08-wiegen.png)

Weigh the spool including the reel and enter the weight. FilMaNH subtracts the empty spool weight and takes over
the rest. This needs the empty spool weight – if it is missing, enter it under **Edit** at **Empty spool**. If the
result differs clearly from the calculated amount, FilMaNH tells you (is a print missing? is the empty spool weight
right?). If you correct the empty spool weight later, FilMaNH recalculates the rest from the last weighing with the new value.

**With a USB scale:** If a scale is connected to the computer (e.g. Dymo M5), FilMaNH fills in its weight itself.
Below it you see **Scale · stable** or **Scale · settling**; **Apply** only works once the value is stable. Typing
yourself takes precedence, **Use the scale reading** switches back. Dymo scales turn themselves off after 3 minutes;
then it says **Scale off – press the button on the scale**. There is nothing to set up; FilMaNH always works in grams,
even if the scale shows ounces. On Windows this has not been tested with a real scale yet.

**Correct remaining** sets the remaining amount directly, optionally with a reason.

### Labels

![Labels](images/09-etiketten.png)

On the label: number, colour (with the material in front unless the product name already contains it), brand and
product, when the spool was opened, and a QR code with the number (can be switched off: **QR code with the spool
number**). Unopened spools get “Opened” with a line to fill in by hand. Under **On the label** you can add **Print
temperature** (from the filament catalog, where known), **Location**, **Purchase date**, **Price**, **Net weight** and
**Remaining** in an extra line; the label then gets slightly smaller, and a line that is too long is shortened. **Net
weight** is the full spool, **Remaining** is what is left on it when the label is printed (“930 g left”). FilMaNH
remembers your choice.

Under **Print via:**

- **Brother QL via USB** (Mac, e.g. QL-570): FilMaNH prints directly, no driver needed. **Format** lists every roll
  the printer supports; the loaded one is marked. If the chosen format does not match the loaded roll, FilMaNH says
  so and does not print; after changing the roll, **Check again**. The label adapts to the format, and the preview
  shows exactly what is printed.
- **System printers:** every installed printer with its name and model; the default printer is marked. FilMaNH
  prints directly to it, without another dialog – label printers (Brother, Dymo, Niimbot, Phomemo, Zebra, Rollo) as
  well as an office printer for label sheets.
- **System print dialog …** opens the usual dialog, e.g. to save as PDF.

The preview shows all labels or all sheets exactly as they are printed.

![Label sheets](images/09b-etiketten-bogen.png)

**Template** lists label rolls plus A4 sheets from Avery Zweckform and Herma and US Letter sheets from Avery, each
with its product number (equivalent ones combined), size and labels per sheet. If none fits, **Custom size …** sets up
a single label or a sheet with columns, rows, margins and gaps. A single label is always laid out in landscape; if the
printer driver lists it in portrait (such as Dymo 36 × 89 mm), FilMaNH prints across it.

**Copies per spool** prints several identical labels, **Start at label** reuses partly used sheets. **Print
outlines** adds the outlines – to align on plain paper first. Keep the scale at 100 % in the print dialog. FilMaNH
remembers which spools have a label.

**NFC tag** in the **…** menu of a spool shows the content for a tag as a QR code (open format OpenSpool), along with
material, print temperature and size. The Android app and the station with an NFC reader write tags directly; for other
NFC apps, scan the QR code or take the content with **Copy**. **Show right after adding** opens the window after every
new spool. The spool’s view shows how many tags and built-in chips it has.

### Moisture

PETG, PCTG and PET show a notice after 30 days open, TPU and TPE after 14 days, PA, PPA, PC, PVA and BVOH after
7 days. The time counts from opening or the last drying. A spool in an AMS below 20 % humidity gets no notice.
**Dried** (on the notice or in the spool) resets the time.

## 6. Printers

![Printer](images/10-drucker.png)

The sidebar lists all printers, with progress while printing; click one to open its page.

The current print in 3D in the colours of the assigned spools – the part already printed solid, the rest
see-through – plus progress, layer, remaining time and when it will be done. Below, the filaments of the print with
the spool in each slot (number as on the label); click one to reassign, and the model changes colour right away.

The layer being printed glows. The camera circles the model on its own and now and then flies to the nozzle; FilMaNH
estimates where the nozzle is from the print speed. Drag to rotate, use the mouse wheel to zoom, double-click to reset;
after 15 seconds without input the camera moves on. If “Reduce motion” is on in the system, it stays still. If the
computer can’t show the view smoothly, FilMaNH uses a simpler one made of lines.

FilMaNH calculates the **remaining time** more accurately than the printer: it knows from previous prints how long
preparation takes, and from 10 % on it notices whether this print runs faster or slower than the slicer predicted. It then
says **adjusted**; hover over it to see the printer’s own figure too. For each printer this only happens after three prints
and only if it is measurably more accurate there.

When a print starts, FilMaNH checks:

- **Wrong material or different colour** than the print file expects, with the slot. **Assign spool** opens the
  selection for this slot with suggestions matching the print file; **Ignore** hides the hint for this print
  everywhere.
- **Spool will run out:** with the time it will be empty and whether a spare spool is in the AMS.
- **Abrasive filament** (with carbon or glass fibre, glow) on a stainless steel or brass nozzle: the nozzle wears,
  a hardened one is better. The printer reports which nozzle is installed.

![AMS](images/11-drucker-ams.png)

Further down: the printer and each AMS as a picture. Every spool sits in its window in its colour, with the
material on the feeder; the loaded slot is marked, a slot with filament but no assigned spool is dashed. Below that
number, name and remaining amount; click a slot to open the [assignment](#assign-a-spool). Humidity and temperature
are shown on the AMS, on the AMS HT in its display; a running drying cycle with its time left above. Without a
connection FilMaNH shows the saved assignments. Then the humidity of the last 7 days with the last drying, and the
external spool. H2D and H2C have two external holders (left and right); an empty one without an assigned spool is not
shown. Drag a spool from **Spools on the shelf** onto a slot to assign it. Also on the page: the
[maintenance](#maintenance), the latest prints of this printer, and at the very bottom model, firmware and IP address.
**Setup** at the top right opens the printer settings.

On the H3C, the AMS 3H appears with its nine slots as a picture and as tiles below it; the external inputs are called
**external 1** to **external 9**. The P3C with the AMS 3P (seven slots) is built in the same way but has not been checked
on a real printer yet. If a printer has nozzles of different sizes, the size is shown at the slot, e.g. “7 · ⌀ 0.6” – not
yet checked on an H3C with mixed nozzles.

![Live](images/10c-live.png)

**Live** at the top right shows the camera image while the page is open; if it stalls, the top left shows how old it is.
On the Overview, **Live** on the printer card opens the page with the image right away. X1, H2D, H2S, H2C and P2S
deliver video, A1, A1 mini, P1P and P1S still images. For video, **LAN Mode Liveview** must be on at the printer
(printer settings; often off by default). If it is off, the printer page says so and the Overview shows no **Live**.
If the image stops, **Try again** reconnects. With Bambu printers, FilMaNH only watches; on some
others it turns the camera on for the image.

Clicking the running image pops it out: it then runs only in its own window without a title bar. Drag to move the
window, drag its edges to resize; a click on the image opens the menu with **Always on top** and **Close**. **Back
into the app** on the printer page brings it back.

During a print, the bottom of the window shows the time left, the layer and – for multicolor prints – the time until
the next color change, with a dot in the color that comes next. **Time left**, **Layer** and **Next color change** in
the menu show or hide each of them.

**Storage** shows, after **Show**, what is on the printer's SD card or internal storage: camera recordings,
timelapses and print files, each with count and size. **Delete …** removes a whole category; expanded, you can select
single files. FilMaNH asks first and only deletes while the printer is connected and not printing – never the
printer's system files or logs. Timelapses of prints in FilMaNH are saved to the print's folder first, print files too
with **Keep print files**, as far as the storage limit allows. **saved in FilMaNH** means the file is already on your
computer.

**Light** at the top right turns the printer’s chamber light on or off (on the H2C both chamber lights); in the
Overview, the bulb icon on the printer card does the same. It only appears while the printer is connected and reports
a chamber light. Apart from the chamber light, FilMaNH only switches the camera for **Live** on some brands.

### Snapmaker U1

![Snapmaker U1](images/10d-u1.png)

FilMaNH also reads the Snapmaker U1, with the original and with the Extended firmware. The search finds it via mDNS,
also on another network if the router forwards mDNS; otherwise enter its IP address. It needs no access code. Only if
the printer requires a login (Extended firmware with “Require Login”) does FilMaNH ask for the **API key**. It
connects on port 80 or 7125.

The four toolheads are listed under **Heads** as **T1** to **T4**, each with its spool. Snapmaker spools with a chip
are created automatically when loaded, with type, colour and net weight from the chip. Every filament of a print is
deducted from the spool in the head it ran on. If a spool runs out and the U1 continues with a head holding the same
spool (auto refill), FilMaNH splits the usage between both. Prints that ran while FilMaNH was off are caught up from
the U1's print history: finished prints are deducted, cancelled ones appear as **End unknown**.

If Spoolman is set up on the U1 (Extended firmware, your own Spoolman server), it reports the Spoolman spool in each
head. FilMaNH then puts the spool imported from Spoolman into that head; one it doesn’t know yet is read from Spoolman
via the printer and created, like spools with a chip. If FilMaNH is connected to the same Spoolman (Settings › Data ›
**Spoolman**), the U1 reports its consumption to Spoolman itself; FilMaNH deducts the print from the print file and
doesn’t send it again. NFC stickers you assign to a spool in FilMaNH then also appear in Spoolman, where the Extended
firmware looks for them. Without a connection FilMaNH changes nothing in Spoolman.

**Live** shows the camera video smoothly with the Extended firmware (25 frames per second); with the original firmware
about one frame per second, for which FilMaNH requests the camera only while the image is open. **Light**
switches the chamber light, **Storage** lists the print files on the U1 and deletes them on request. FilMaNH does not
fetch timelapses from the U1.

### Other printers (experimental)

FilMaNH also reads Klipper printers, Creality, Prusa, Anycubic, Elegoo and Flashforge. These connections are built from the sources of open projects
and checked in the simulator, but not yet tried on a real device; such printers are marked **experimental**. A short
[report](https://github.com/NikolausH76/FilMaNH/issues) helps.

- **Klipper** (Moonraker, e.g. Qidi, Sovol, Elegoo Neptune 4, Voron): the search finds it on port 7125; it needs no
  access code. FilMaNH only asks for an **API key** if the printer requires a login. It suggests the printer’s host name
  as the name. A single extruder is the external spool, several are listed under **Heads**; multi-material systems
  appear as **MMU** (Happy Hare), **AFC** or **QIDI Box**. **Light** is there if an output or LED on the printer is
  named as a light (e.g. `caselight`); **Live** shows the first camera Moonraker knows. Spoolman on the printer works as
  with the U1.
- **Creality** (K1 family, K2 family with CFS, Hi, Ender-3 V3, K3): through the printer’s WebSocket, without login and
  without any setting on the printer. The CFS slots are called **A** to **D**, as on the printer. FilMaNH takes the
  usage from the printer’s file list, since the printer does not hand out the G-code itself; cancelled prints are
  estimated from the progress. **Live** only with older firmware (still images); newer firmware only has WebRTC.
- **Prusa** (MK3.5, MK3.9, MK4/MK4S, MINI, XL, CORE One) via PrusaLink: FilMaNH asks for the **Password**, found on the
  printer under **Settings › Network › PrusaLink**. Only then does FilMaNH know the serial number. The MMU3 appears as
  **MMU**, the XL under **Heads**. PrusaLink has neither camera nor light; FilMaNH books cancelled prints by print time.
- **Anycubic** (Kobra 3, Kobra 4, Kobra S1, Kobra X): only in **LAN mode**, turned on at the printer under **Settings ›
  Network › LAN Mode**; it needs no access code. In LAN mode the Anycubic app and printing via the cloud don’t work;
  with newer firmware it also removes the printer from your Anycubic account, and it stays removed after you turn LAN
  mode off. The slots appear as **ACE 1** with **Slot 1** to **4**, without an ACE as the external spool. The printer
  reports the usage, often only after the end; FilMaNH estimates cancelled prints from the layer. **Light** works on the
  Kobra S1. For the live image FilMaNH turns the camera on and off again afterwards; meanwhile the printer turns its
  light on, and the first picture takes a few seconds. Kobra 2 and older don’t work.
- **Elegoo** (Centauri Carbon): no login, nothing to set up on the printer. The four slots of the Canvas appear as
  **Canvas** with **Slot 1** to **4**; without a Canvas the spool is external. The printer doesn’t hand over the print
  file while printing: grams and booking follow shortly after the end, cancelled prints up to the last layer. For files
  from a USB drive you enter the usage by hand. **Light** and **Live** work; the printer has only a few places for the
  image – if it stays off, close other programs that show it.
- **Elegoo Centauri Carbon 2**: only in **LAN mode**, turned on at the printer under **Settings › Network › LAN Mode**.
  If an **Access code** is set there, FilMaNH asks for it. In LAN mode the Elegoo app and printing via the cloud don’t
  work. Canvas, usage, **Light** and **Live** as with the Centauri Carbon. A print that ran while FilMaNH was off and
  was cancelled appears as **End unknown**: the printer doesn’t say how far it got.
- **Flashforge** (Adventurer 5M and 5M Pro, AD5X, Creator 5 and 5 Pro, Guider 4): usually only in **LAN mode**, turned
  on at the printer in its network settings. The **Access code** is there too (“Check Code”, eight digits and lower-case
  letters). In LAN mode the Flashforge app and printing via the cloud don’t work. The slots of the AD5X appear as
  **IFS** with **Slot 1** to **4**, the holder next to it as the external spool; the Creator 5 is listed under
  **Heads**. Only the AD5X reports grams per filament, the others the total: if more than one spool is possible on the
  Creator 5, you enter the usage by hand. FilMaNH estimates cancelled prints from the progress. **Light** works on the
  5M Pro and the Creator 5, **Live** only if the printer has a camera.

If the camera of an Elegoo or Flashforge printer is off, FilMaNH turns it on for **Live** and off again afterwards.

Except for Flashforge, **Storage** shows the print files and deletes them on request, never during a print. What ran
while FilMaNH was off is caught up from the printer’s print history for Klipper, Creality and Elegoo; Prusa, Anycubic
and Flashforge keep none.

### Assign a spool

![Assign spool](images/12-zuordnen.png)

Clicking a slot asks **Which spool is in this slot?** Above the list it shows what is assigned in FilMaNH and what the
printer reports. The list shows matching spools first, then those not in any printer, then those in other slots – each
with its number, location or slot, and what is left. A spool from another slot moves here. **Slot is empty** clears
the assignment.

If the spool is not in stock yet, **New spool …** creates it and assigns it to this slot right away – during a print
it counts for that print. The search starts with the material and colour from the printer or the print file.

### Matching with the printer

![Matching](images/11b-abgleich.png)

Every Bambu printer reports for each slot what is set (material, colour, the RFID chip for Bambu spools) and whether
filament is loaded. FilMaNH compares this with the assigned spool, even when nothing is printing:

- **Which spool is in there?** The printer reports a different material, a clearly different colour or a different
  RFID chip than the assigned spool – or none is assigned yet. Below it shows what is **In FilMaNH** and what the
  **Printer reports**. The buttons are the answers: **#… is in there** for the current spool or the one that matches
  the report; **Other spool …** or **Choose spool …** opens the picker.
- **… is empty. … taken out?** The printer reports the slot as empty. **Yes, taken out** clears the assignment,
  **Still in there** keeps it (e.g. when only the filament was unloaded).

Without a Bambu chip the printer cannot see the colour: it reports what is set for the slot on the printer or in Bambu
Studio (**as set on the printer**). That can differ from the spool that is loaded – the printer still prints whatever
is in the slot.

An answer applies until the printer reports something else; so does assigning by hand. Nothing is assigned without a
click – automatically only Bambu spools with RFID, as only their ID is unique.

### Maintenance

![Maintenance](images/10b-wartung.png)

The printer page shows the maintenance plan: each task with its interval in print hours or in days, weeks or months,
and what is left until the next one. FilMaNH counts the print hours from the prints it has recorded, without pauses. The first time,
it creates suggestions for the model:

- **Check nozzle, clean hotend:** every 200 print hours
- **Clean and oil the guides** and **Lubricate the Z lead screws:** every 3 months
- **Check belt tension:** every 6 months
- **Clean the carbon rods** (X1 and P1): every 30 days
- **Check the air filter** (enclosed printers): every 6 months

**Done** starts counting again from now. **Change** edits the name and interval or deletes the task, **Add task**
creates your own. Tasks that are due also appear on the overview, there with **Done** as well.

## 7. Check print file

![Check print file](images/13-druckdatei.png)

Find out before printing whether the filament is enough: in Bambu Studio or OrcaSlicer export the sliced plate as
`.gcode.3mf` and drop it onto the FilMaNH window or choose it via **Check print file**. FilMaNH shows for each
filament which spools are enough and estimates the cost (material, electricity, machine). If prints on this
printer usually take longer or shorter than the slicer says, the expected duration is shown before the slicer’s. If no single spool is enough
but two identical ones are, it shows **enough together** with both numbers. If the filament is abrasive and the nozzle
is stainless steel or brass, a warning is shown. **Selling price** (expand) calculates a price from the costs, as in
[projects](#10-projects). If the file contains several plates, choose the plate at the top.

**Schedule …** adds the file to the [Print plan](#8-print-plan).

## 8. Print plan

![Print plan](images/57-druckplan.png)

The print plan spreads prints across your printers and shows what is up next. FilMaNH only plans; you still start
prints in the slicer or at the printer.

![Plan a print](images/58-einplanen.png)

**Plan a print …** takes a sliced file (`.gcode.3mf` from Bambu Studio or OrcaSlicer); on this page you can also drag
it into the window. Add **Quantity**, **Finish by**, **Order** (sets the delivery date, 6 pm) and **May run
overnight**. Below you see at once which printer the print would go to and when, whether it will be done in time and
whether there is enough filament. **Just note it** stores it without a time; without a file, a name is enough for
that.

- **Up next**: the next print per printer and whether its filament is loaded. **Open** opens the file in the slicer,
  **Shopping list** appears when filament is missing.
- **Timeline**: one row per printer, quiet hours hatched, due dates dashed. Drag a print to move it, also to another
  matching printer; it then stays there until you choose **Schedule automatically**. **List** shows the same by day.
- **Filament for the plan**: what all planned prints need together, whether it is enough and what will be left.
- **Not scheduled yet**: noted prints. **Choose file …** adds the print file, **Schedule** gives the print a time.

Right-click a print for **Open in slicer**, **Edit …**, **Mark as printed**, **Remove only this print** (if there are
several copies) and **Remove from plan**.

**How prints are spread:** a file only goes to printers of the model it was sliced for. Prints with a due date come
first. No print starts during quiet hours, but a long one may run into them. Otherwise, prints whose filament is
already loaded and that leave the printer idle the shortest come first. If a print takes longer or a new one is added,
FilMaNH recalculates.

**Ticked off automatically:** when you start a planned print, FilMaNH recognises it by its name or by duration and
weight. Once finished, it leaves the plan; if it is cancelled, it is scheduled again. When a print ends, the
notification names the next one.

## 9. History

![History](images/14-verlauf.png)

Every print with image, printer, time, duration, consumption and cost; if there is a photo of the finished part,
it replaces the preview. Click the image to see the print in 3D. Filter by period, result (Finished, Cancelled,
Running or open, Not deducted), printer and material; search; gross or net. **CSV** exports the list.
Page through at the bottom, **10**, **25** or **50 per page**.
Each day shows its total amount and cost on the right.

**Delete:** tick prints (the box above the list selects all on the page), then **Delete** and **Really delete**. The
entry, print file, photos and timelapse are removed; the usage stays booked on the spools. Running prints cannot be
deleted.

### Print details

![Print](images/15-druck.png)

- **Photo:** the last frame of the timelapse, if “Timelapse” was switched on when sending the print. Without a
  timelapse, the last frame of the camera recording, if the printer records during the print (e.g. P2S). **3D** (in
  the spools’ colours) and **Image** show the print file.
- **Own photos:** below it, as many as you like – with **+** or by dragging images into the window. Without a frame
  from the timelapse or camera, the first one is shown large. A click opens the large view: **←** **→** to browse,
  **Esc** closes, **Delete** removes the photo.
- **Play timelapse.** With **Download timelapses** (Settings › Tracking) it is on your computer after the print;
  otherwise it comes from the printer when you play it. **Save …** keeps a copy; on a Mac an AVI becomes a `.mov`
  that QuickTime plays. If the timelapse was off during the print, this is shown here. Otherwise **Find timelapse**
  fetches it (or the last frame of the camera recording) from the printer afterwards.
- **Filament** per spool with amount (of which flushing) and cost; **Costs** broken down into material, electricity
  and machine, net and gross. During the print, the costs estimated from the print file are shown. If a spool has no
  price, it says **Price missing** or “+ ?” after the known amount (also in the history), with a link to the spool
  below.
- **Spool changed during the print** (e.g. to the spare spool in the AMS): the filament is listed with its sections
  per spool and layer; each section is deducted separately.
- **Open in slicer** opens the kept print file with the program the system uses for 3MF files, e.g. Bambu Studio or
  OrcaSlicer. If the model comes from MakerWorld, **MakerWorld** leads there.
- **Project:** assign the print to a [project](#10-projects) or create one with **New project …**; closed projects are
  not offered. **Selling price** (expand) calculates the price for this print. Below it a **Note**.
- **…** menu: **Mark as waste** (part unusable – counts as a failed print in the statistics; **Not waste** undoes
  it), **Undo deduction** (after that, FilMaNH only deducts again on **Deduct**) and, as long as nothing is deducted,
  **Find print file again**.
- FilMaNH checks every print file against the print: layer count and the filaments the printer actually uses. An
  older file with the same name is not used.
- **Not deducted – choose a spool.** appears when no registered spool fits a filament (the slot it printed from has
  none) or the spool was only put into the slot after the print (it may already be meant for the next print). You
  choose the spool yourself and click **Deduct**.
- Older printers such as the P1S and A1 mini only report which slot they print from when the print starts. If FilMaNH
  wasn't running then, it deducts from the registered spool with the same material and color. If that's wrong: in the
  **…** menu, **Undo deduction**, choose the right spool and click **Deduct**.
- **Print file not available** or without filament data: **Enter usage …** – spool and grams per row, **Another spool**
  for more, then **Deduct**. For Bambu spools FilMaNH suggests the amount from the RFID reading (“from RFID, rough”).
- **Spool ran out:** If the printer reports a spool as used up during a print, FilMaNH sets it to 0 g and removes it
  from the slot. The rest of the print comes from the next spool – the backup spool in the AMS or the one you assign
  to the slot. If FilMaNH doesn’t know it (refilled without RFID), it asks for it and deducts the usage once it’s
  assigned (**Assign spool** on the section). If FilMaNH wasn’t running during the refill, it splits when deducting:
  the old spool supplied what it still had at the start of the print. If a spool that ran out still shows a remaining
  amount, **Set remaining to 0** sets it to 0.
- If objects were skipped on the printer, the full amount of the print file is still deducted; weighing makes the
  stock exact again.
- For cancelled prints the reason is shown at the top. All error messages of the printer during the print are listed
  under **Printer messages**.

### End unknown

![End unknown](images/16-druck-offen.png)

If FilMaNH could not see a print end and could not settle it later either: choose **Finished** or **Cancelled …**
with the layer, and the spool where needed. The deduction follows. If FilMaNH only found the print as a file on the
SD card (the computer was off), there is also **Not printed**.

Prints that ran entirely while FilMaNH was off can only be found through their file on the printer's SD card or USB
drive. If neither is in the printer, the printer page says so; **Keep running in background** there turns on **Launch
at login** and **Keep running when closed**.

## 10. Projects

![Projects](images/17a-projekte.png)

A project groups prints for a job or customer, with totals for filament, time and costs. **New project** creates
one. Prints are added with **Add prints** or in the print under **Project**.

![Project](images/17b-projekt.png)

- **Name**, **Customer** and **Note**.
- **Prints** with date, printer, amount and cost; cancelled prints and waste are marked. **×** takes a print out again.
- **Purchased parts:** whatever is added without being printed – e.g. LED strip, screws, shipping. **Add purchased part**
  with **Name**, **Quantity** and **Unit price (gross)** or **(net)**, depending on how amounts are currently shown.
  A click on the row changes it, **×** removes it. **Total costs** adds up prints and purchased parts.
  **Add photo …** (camera icon) attaches photos, e.g. of the part or the receipt; images can also be dragged onto the
  row. They also appear under **Photos**; a removed purchased part leaves its photos in the project.
- **Selling price:** the print costs (material, electricity, machine) plus **Labour** at the hourly rate from
  Settings › Costs, on top of that the **Failed-print surcharge** and then the **Markup** – net, gross and per
  **piece**. The markup applies per project; left empty, the default from the settings applies. If failed prints (cancelled or waste) belong to the project, they are already in the print costs; the surcharge shrinks by them. Purchased parts are added without the failed-print surcharge; they only get the markup with **Markup** ticked
  (leave it unticked e.g. for shipping). **Save as item …** turns this into an [item](#items) for quotes and
  invoices; the project’s items are listed below with their price.
- **Quote** and **Invoice** at the top create a draft with the selling price. On the right are the **Order** the
  project belongs to ([Orders](#orders)) and the project’s **Documents**.
- **Photos:** the project’s own photos and those of its prints, with a link to the print. **Add photo …** or drag
  images into the window; a click opens the large view.
- **CSV** exports the prints, **Print …** an overview as an A4 page with purchased parts, total and selling price (also as PDF in the
  print dialog).
- **Close** marks the project as closed, **Reopen** undoes that. **Delete project** deletes only the project and its
  photos; the prints stay.

## 11. Models

![Models](images/17-modelle.png)

Your catalog: all your print models in one place, plus the models from the history. Each tile shows the picture and,
for sliced files, the print time and whether there is enough filament.

**Adding:** drag folders or files into the window, or use **Add …** › **Folder …** or **Single files …**. FilMaNH
reads 3MF, STL, STEP and OBJ.

- The files stay where they are. FilMaNH only reads them and never moves or deletes anything there.
- **Use subfolders as collections** turns every subfolder into a collection.
- **Add new files in the folder automatically**: FilMaNH checks at startup and every ten minutes. To check right away,
  use **Scan now** in the **…** menu under **Folders** at the bottom; **Remove from catalog** there only removes the
  entry, not the files.
- Files that are only in the cloud (e.g. iCloud, OneDrive) are listed but not downloaded. Picture and details appear
  once they are on the computer.

**Finding and sorting:** The **Collections** are at the top. Below, filter by **Favorites**, **Want to print**,
**Never printed** and **Enough filament**, and by tag and printer. Right-click a model to plan it, mark it, put it
into a collection, **Select several** or **Hide**.

![Model](images/18-modell.png)

On the left you see the picture, tags, collections, note and source (e.g. the link to the page the model comes from),
on the right prints, cost and duration.

- **Print**: every sliced file with print time, weight, approximate cost and whether there is enough filament.
  **Schedule …** puts it into the [print plan](#8-print-plan), **Open in slicer** opens it. Without slicing there is
  no print time and no cost.
- **Files**: **Attach file …** (or drag files into the window) stores a copy in FilMaNH's data folder. FilMaNH
  suggests files recently opened in the slicer to **Attach**. **3D** shows the real model for STL and 3MF.
- **…** menu: **Rename**, **Merge with another model** (e.g. for two versions) and **Hide**. **Detach** on a print
  removes it from this model.

On the station and in the phone apps you can browse the catalog, mark models and plan them. Adding and sorting is done
on the computer.

### Repairing broken models

![Repair a model](images/18b-reparieren.png)

FilMaNH checks STL and 3MF files that are not sliced yet for errors. If an error gets in the way of slicing, the catalog
shows it, e.g. **3 holes** or **incomplete**, and the **Broken** filter lists all of them. Small things slicers can handle
are only shown next to the file (**minor errors, printable**).

- **Repair …** next to the file shows the model before and after. Drag to turn both, use the mouse wheel to zoom.
- **Save** puts a new file next to the original, e.g. “Rubber duck repaired.stl”. The original stays as it is.
- 3MF projects keep their plates, painting and settings. Only projects from PrusaSlicer become an STL.
- If a lot is missing, e.g. the back of a 3D scan, FilMaNH estimates the surface and shows it in orange. Take a close
  look at the result in that case.

The repair runs on your computer, nothing is uploaded.

## 12. Statistics

![Statistics](images/19-auswertung.png)

Filter by printer (if there are several) and period (**30 days**, the current year, **All**), gross or net. Waste
means prints cancelled after the first layer and prints marked as waste. Earlier prints taken over from the SD card
don’t count.

- **Key figures:** prints, filament, costs with the change from the previous period (the 30 days before, the same
  time last year or the previous month), waste and **purge waste**: filament flushed during color changes (including the
  prime tower), its cost and its share of the filament. If not all prints are deducted or prices are missing, this is
  noted below the costs.
- **Costs per month:** the last 12 months. Click a month to see its days; the whole page then shows that month.
  **Back** returns to the previous period.
- **Filament per month:** the amount in the colours you printed; per day once a month is selected.
- **Where the money goes:** material, purge waste, electricity and machine (printer purchase) as shares of the costs.
- **By material**, **By printer**, the most expensive **Models** and **Purge waste by model**.

![Colors and print times](images/19b-auswertung-zeiten.png)

- **Colors:** the most printed colors, wider the more grams; hover for filament and amount.
- **When you print:** print hours by weekday and time of day (the stronger, the more) and the **utilization** of
  each printer: print hours relative to the hours in the period.
- **Reasons for cancellation:** the most common messages of cancelled prints.

![Humidity and estimate](images/19c-auswertung-feuchte.png)

- **Humidity and failed prints:** the share of failed prints by AMS humidity at print start and by whether all spools
  of the print were dried in the 7 days before. Only from 20 prints with a reading, each row from 5 prints. Prints
  from the external spool have no reading. Can be switched off under Settings › Tracking.
- **Estimate vs. reality:** how much longer or shorter normally finished prints took than the slicer predicted
  (median, from 3 prints per printer), and how much weighed spools differ from the slicer weight (per filament, from
  all weighings).
- **By month** or **By day:** the figures behind the chart.
- **Stock:** the current stock, regardless of the period: value of the remaining filament, spools without use for
  more than 6 months, and spools that have been open for more than 60 days and not dried since.

## 13. Shopping list

![Shopping list](images/20-einkauf.png)

Set a **Minimum stock** in spools for a filament (under Spool › Edit or here under **Almost empty, no minimum
stock**). When the stock falls below it, the filament is listed under **Reorder** with shop and last price; almost
empty spools don’t count. **Purchased** creates the new spool with the data of the last purchase. **Copy list**
copies the shopping list. Stars show your rating of the filament.

**Running out soon** lists filaments that, at the usage of the last 90 days, will be used up in less than 4 weeks –
even without a minimum stock. Each filament shows roughly how long the stock will last.

**Almost empty, no minimum stock** lists almost empty spools whose filament has no minimum stock; you can enter one
right there.

## 14. Sales

Customers, items and orders, plus quotes, order confirmations, delivery notes, pro forma invoices, invoices and credit
notes with your own letterhead, for businesses in Germany and Austria. Every invoice is also an e-invoice (ZUGFeRD,
profile EN 16931): a PDF/A with embedded invoice data that people can read and accounting software can import. Also
payments and bank statements, reminders, expenses, revenue, the VAT returns and the archive for tax audits. FilMaNH
creates the documents and prepares the figures; bookkeeping and tax returns stay with you or your accountant.

**Sales** appears in the sidebar as soon as a name is entered under Settings › **Company**. If a station is the main
device, customers, orders and documents are kept there; this computer shows and edits them as usual. Viewing invoices,
recording payments, viewing orders and customers and ticking off follow-ups also works in the phone apps
([iPhone](iphone.md), [Android](android.md)) and on the [station](station.md).

### Company

![Company](images/32-einst-firma.png)

Settings › **Company:** name, **Owner or managing director**, address (Germany or Austria), **Commercial register**
and **Contact**. Under **Tax**, **Small business** or **With VAT**, plus **Tax number** and **VAT ID** (Austria: **VAT
ID (UID)**). **Bank** with IBAN and BIC is on every invoice, next to a GiroCode that banking apps can scan. **PayPal**
(email address or paypal.me link) appears on invoices and reminders as a further way to pay, or as the only one
without a bank account.

With VAT, **Tax** also holds the details for the VAT return and other filings:

- **Taxation basis:** **Accrual basis** (by agreed consideration) or **Cash basis** (by payments received, § 20 UStG).
- **VAT return:** **monthly**, **quarterly** or **none, annual only**.
- **Permanent filing extension** (Germany only): the VAT return is due one month later. With monthly returns, also the
  **Special advance payment** set by the tax office; it is deducted in the return for December (Kz 39).
- **EC Sales List** (Germany only, with your own VAT ID): **monthly** or **quarterly**. In Austria it follows the
  period of the VAT return.
- **Distance sales in the EU:** new documents for customers without a VAT ID in other EU countries get the tax case
  **EU distance sale, VAT of destination country** with that country’s VAT rates; they are reported through the
  One-Stop-Shop (OSS).

If a setting no longer fits your revenue, e.g. **Cash basis** with more than €800,000 revenue in the previous year
(Austria €110,000), a note appears under **Tax** › **Deadlines**. The **EORI number** (for exports) is copied into
every document to which you add **Shipping and customs**.

Under **Payment**, besides bank and PayPal:

- **Creditor ID:** for SEPA direct debits; FilMaNH checks the check digits. Plus **Direct debit lead time** (2 to
  30 days, default 14): a new invoice with direct debit sets the collection date this many days later. The invoice
  also serves as the pre-notification.
- **Other accounts:** **Add account** with name and **IBAN (optional)**, e.g. a savings account. Together with **Bank
  account**, PayPal and **Cash** they can be chosen when you record a payment or import a bank statement; payments
  from a bank statement with their IBAN count towards that account.

Further down:

- **Letterhead:** **Logo** (PNG, JPG or SVG) and **Color** for name, title and lines; **Black** resets it.
- **Design:** **Design letterhead …** opens the designer ([Letterhead designer](#letterhead-designer)).
- **Texts:** **Text templates** › **Edit …** opens the [text templates](#text-templates); below it is the number of
  your own templates.
- **Numbers:** the next number per document type, for orders and for supplier invoices; **Change …** sets the format:
  a template such as RE-2026-0001 or RE-2612-001, or your own text with **Year**, **Year, two digits**, **Month** and
  **Sequential number**, plus **Digits**, **Restarts** (**Every year**, **Every month** or **Never**) and **Next
  number**. If you wrote documents with another program before, enter the next free number there. **Changes** lists
  when the format or the next number was changed – the record behind a jump in the numbers.
- **Defaults:** **Language of documents**, **Payment term**, **Early payment discount** for new invoices (rate and
  period in days), **Quotes valid** in days, **Reminder deadline** and **Reminder fee** (from the second reminder).
- **Gross prices for consumers:** new documents for private customers start with prices including VAT.
- **Default notice for consumers** (Germany only): invoices to private customers carry the notice under § 286 (3) BGB.
  This puts private customers in default 30 days after the due date even without a reminder.

On the right is a sample invoice with the current details.

### Email

Under **Settings › Email** you set up the mailbox FilMaNH uses to send documents, reminders and messages to customers.
Without a mailbox, FilMaNH opens your mail app instead.

- Enter **Email address** and **Password**; FilMaNH finds the **Mail server** itself for most providers, **Change …**
  lets you enter it by hand. Some providers require a separate password for mail apps (app password), such as Gmail,
  iCloud and Yahoo. Outlook.com and Hotmail addresses don’t work: Microsoft no longer accepts a password for them.
- **Sender name** appears in front of the address at the recipient.
- **Keep a copy in “Sent”** also files every message in the mailbox. FilMaNH never fetches any mail.
- **Send test email** sends a message to your own address.
- **Sender by purpose:** separate addresses for **Contact**, **Quotes and orders**, **Invoices** and **Reminders**. An
  address in the field goes through the same mailbox (your provider has to allow it), **…** next to it sets up a
  separate mailbox. If empty, the mailbox above is used.

Before sending, a window shows **From**, **To**, **Subject**, text and attachments. Everything can be changed, **Cc**
adds more recipients, **Attach file …** more files. Only **Send** sends the message; **Open in mail app** hands it
over there instead.

The password is stored in the computer’s keychain. If a station is the main device, it sends the messages and keeps
the password encrypted.

### Letterhead designer

![Letterhead](images/33-briefbogen.png)

**Design letterhead …** shows the page exactly as it will print, with sample items and your company details. Every
change is saved straight away and applies to new documents; issued documents keep their look.

- **Page 1** and **Following pages** switch the page. The menu next to them shows the sample as another document type
  or in another **Document language**.
- **Insert:** **Text**, **Image …** (PNG, JPG, WebP or SVG), **Line**, **Shape**, **Footer** and **Logo** (the last
  two while they are missing).
- Drag to move; the handles on the frame resize. Edges and centres snap to margins, page centre, address field and
  other elements; hold ⌘ (Windows: Ctrl) to move freely, ⇧ to keep to one direction. Arrow keys move by 0.5 mm, with ⇧
  by 5 mm. **Grid** shows a 5 mm grid and rounds to whole millimetres.
- Double-click a text or press Enter to edit it right on the page; Esc ends.
- **Insert field** adds details from the company data, e.g. phone or IBAN; they follow every change there. Click the
  field for **With label “Phone”** or **Remove**. A line whose fields are all empty is left out.
- **Layers** (left): what is at the top lies in front; drag to change the order. Elements below **Document content**
  lie behind text and items. The eye hides, the lock locks.
- **Address field**, **Info block** and **Text and items** stay fixed per DIN 5008 so the window envelope fits. An
  element inside the address field or covering the info block or text has a red outline.
- On the right are the settings of the selected element: font, size, colour, alignment, position in millimetres and
  **Appears on**. With nothing selected: **Address field** (**Form A** or **Form B**), **Fold and punch marks**,
  margins, **Stationery**, font and **Accent color** of the document, look of the items.
- **Template:** **Classic**, **Modern**, **Compact** or **Empty** as a starting point; accent colour, stationery and
  loaded fonts stay.
- ⌘Z and ⇧⌘Z (Windows: Ctrl+Z, Ctrl+Y) undo and redo, ⌘D duplicates, ⌫ or Del deletes; ⌘+, ⌘− and ⌘0 or ⌘ with the
  scroll wheel zoom.

**Fonts:** Inter, Source Sans 3, Source Serif 4, IBM Plex Sans, IBM Plex Serif and Lora are included. **On this
computer** lists the installed fonts that allow embedding; FilMaNH copies the one you choose so every PDF looks the
same. **Load font …** adds TTF or OTF files, several styles at once if you like.

**Stationery:** under **Stationery** › **Page 1**, choose your printer's PDF or an A4 image. Page 2 of the PDF is used
for the following pages, otherwise **Same as page 1** or a separate one. FilMaNH takes PDFs over as an image at
300 dpi so the e-invoice stays valid.

**Logo:** **Replace …** on the logo also changes it in the company details. An SVG stays a vector graphic. Without a
logo, the company name takes its place.

### Text templates

![Text templates](images/40-textvorlagen.png)

Settings › **Company** › **Text templates** › **Edit …**: your own texts for the **Introduction** and **Closing** of
documents and for the **Subject** and **Text** of the email. On the left are the purposes: every document type, for
invoices also advance payment, partial and final invoices, the four reminder levels from **Payment reminder** to
**Final reminder**, plus **Open items** and **Statement** (see [Customer file](#customer-file)). Under each purpose
are your own templates and **Built-in**, the texts that come with FilMaNH. The menu at the top selects the language.

- **+** (**New template**) and **Create own template from this** start with the built-in texts of the purpose;
  **Duplicate** copies one of your own.
- **Name**, **Applies to** (the purpose) and **Language**.
- **Default for new documents:** at most one per purpose and language; a new default replaces the previous one.
  Without a default of your own, **Built-in** applies.
- **Document:** **Introduction** and **Closing**.
- **Email:** **Subject** and **Text**. Left empty, the built-in ones apply; their text begins with the customer’s
  letter greeting.
- **Save** (for new ones **Create**), **Discard** and **Delete …**.

On the right is the **Preview** with the values of the most recent matching document, whose number is shown above it;
if there is none, with sample values.

New documents start with the introduction and closing of the default for their purpose in the document’s language. In
the document and under **Send reminder …**, the menu next to **Texts** picks another template as soon as you have your
own for that purpose and language; **Default** brings back the default. The texts can still be changed afterwards.
**Email** on the document takes the subject and text of the chosen template, otherwise of the default. Reminders by
email take the template chosen under **Send reminder …**, otherwise the default of their level; statements the default
of their type.

**Placeholders:** **{ }** (**Insert placeholder**) inserts a placeholder at the cursor of the field used last, in the
text templates as well as in the document and under **Send reminder …**; the menu only shows what fits the purpose. In
the preview and when issuing, FilMaNH fills in the placeholders with the values of the document; after that the values
are fixed. A **Copy as draft** gets the placeholders back. A placeholder without a value stays empty, an unknown one
is left as it is. Upper and lower case don’t matter, and the German names (`{Kunde}`, `{Fällig}` …) work as well.

- **Customer:** `{salutation}` (letter greeting without comma, e.g. “Dear Dr. Muster”), `{customer}`,
  `{customer_number}`, `{contact}` (businesses only).
- **Document:** `{number}`, `{date}`, `{due}` (invoices with a payment term; in reminders the due date of the
  invoice), `{valid_until}` (quotes), `{subject}`, the customer’s `{order_ref}`, `{order_no}` and `{project}` (from
  **Our order number** and **Project** under **References**), `{service_period}`, `{month}`, `{quarter}` and `{year}`
  of the supply (without a date of supply, of the document date), `{delivery_date}` (quote, order confirmation,
  delivery note).
- **Amounts:** `{amount}` (to pay; in reminders the open invoice amount), `{net}`, `{open}` (for an issued invoice the
  remaining open amount, in reminders including interest and fees, in a statement the total), `{discount}` (rate),
  `{discount_amount}` (amount after deduction), `{discount_date}`.
- **Print:** `{material}`, `{weight}` and `{print_time}` of the finished prints, without failed prints, from the
  document’s project.
- **Reminder:** `{dunning_level}`, `{invoices}` (numbers), `{fee}` (including flat-rate compensation), `{interest}`,
  `{deadline}` and `{several}` (only set in a combined reminder).
- **Statement:** `{period}`.
- **Company:** `{company}`, `{sender}` (owner or managing director, otherwise the company name).

The document shows the letter greeting above the introduction anyway; `{salutation}` is meant for the email text.

**Conditional text:** `{if discount}…{else}…{/if}` shows the first part if the placeholder has a value, otherwise the
part after `{else}`, which may be left out. `{if not order_ref}` reverses the condition; conditions can be nested. If
a paragraph drops out, no double blank line remains. Example:
`{if discount}If you pay by {discount_date}, deduct {discount}.{else}Payable by {due} without deduction.{/if}`. A
reminder template of your own applies to single and combined reminders; `{if several}` tells them apart.

### Customers

![Customers](images/34-kunden.png)

**Customers** lists businesses and private customers with number, town, **Last document**, **Revenue** and amount
outstanding, in red for overdue invoices; **Businesses**, **Private** and **Archive** narrow the list, as do the tags
next to them (a second click removes the filter). Right-clicking a tag: **Edit …** changes its name and colour,
**Delete …** removes it – both for all customers and orders. Clicking a column header sorts, clicking again reverses
the order. The search field (⌘F or Ctrl+F) finds customers by any detail, including customer number, email, VAT ID,
contact persons and tags; arrow keys select, Enter opens for editing. At the top is how many customers have open
invoices and how many follow-ups are due.

**+** (⌘N or Ctrl+N) adds a customer, a double-click edits one. The details are spread over tabs:

![Edit customer](images/41-kunde-bearbeiten.png)

- **Customer:** **Business or authority** with **Name**, or **Private** with **Salutation** (**Ms**, **Mr** or
  **none**), **Title**, **First name** and **Last name**; plus address, **Email**, **Phone**, **Mobile**, **Website**,
  for businesses the **VAT ID** and for German public authorities the **Leitweg ID**. **Tags:** Enter adds one, known
  ones are suggested, FilMaNH picks the colour. FilMaNH assigns the **Customer no.** if you leave it empty.
- **Contact person** (businesses only): as many as you like with salutation, title, first and last name, **Role or
  department**, email, phone and mobile. The **Main contact** appears below the company name in new documents, in the
  letter greeting and in the e-invoice; in the document, the **Contact person** field picks another one.
- **Delivery addresses:** different addresses with **Label** (e.g. warehouse) and **Recipient**. The one marked
  **Default for new documents** goes into new documents automatically (except credit notes) and appears there as
  “Delivery address”; in the document, **Delivery address** picks another one.
- **Terms:** apply to new documents for this customer (list below).
- **Note:** only for you.

Under **Terms**:

- **Language of documents** and **Payment term:** **as company** or empty means the default from Settings ›
  **Company**.
- **Early payment discount:** **as company**, **no early-payment discount** or **custom** with **Rate** and **Within**
  (days). Only for invoices, and only if the period fits within the payment term.
- **Discount** in percent on the whole document, except on delivery notes.
- **Prices:** **as company**, **net** or **gross**.
- **Tax case:** **automatic** (by country and VAT ID) or always the same, e.g. reverse charge.
- **Payment method:** **Bank transfer** or **Direct debit**. With direct debit, a new invoice carries the customer’s
  active SEPA mandate (see [Customer file](#customer-file)), without early payment discount. This needs the **Creditor
  ID** in the company details; if it is missing, a note appears below.
- **Delivery:** **Email with XRechnung** attaches the XRechnung when sending by email. In an issued document that
  hasn’t been sent yet, the matching button is highlighted: **Email** for **Email** and **Email with XRechnung**,
  **PDF** for **Post**; with post, FilMaNH offers **Mark as sent** after the PDF has been saved.
- **Invoice email** and **Copy to** (several separated by commas): invoices, credit notes, reminders and statements go
  to this address instead of the general one, with a copy to the others. Other documents go to the document’s contact
  person if they have an email address.
- **Letter greeting:** if empty, FilMaNH builds it in the document’s language from salutation, title and last name of
  the private customer or main contact, e.g. “Dear Ms Muster,” or with a title “Dear Dr. Muster,”; without a
  salutation “Dear Erika Muster,”, for businesses without a contact person “Dear Sir or Madam,”. The field shows it in
  grey. It appears above the introduction of every document and at the start of the built-in email texts.
- **Dunning block** with **Reason** and, if you like, **To**: while it applies, the customer’s invoices can’t be
  reminded; under **Payments** › **Dunning run** they are marked **Dunning block** and can’t be selected.

Email addresses, VAT ID, postcode and Leitweg ID are checked when you leave the field; if a customer with the same
name, email or VAT ID already exists, a note appears below.

**Check** next to the VAT ID asks the EU (VIES) whether the number is valid – only when you click; the number and, if
entered, your own VAT ID are sent to the EU. The result is shown with its date at the customer; the tooltip shows name
and address from the register and, with your own VAT ID, the **Confirmation number** as proof. If the number changes,
the check no longer applies.

**Import and export** (…) at the top: **Import …** reads customers from a CSV file (from Lexware Office, sevdesk or
Excel, for example) or a vCard from your address book. FilMaNH detects separator and character set and assigns the
columns by their headings, including salutation, title, first and last name (for businesses as main contact), invoice
email, mobile, website, payment term and tags; **Columns** lets you change that. The **Preview** shows what will be
imported and marks customers that **already exist** (same name, email or VAT ID) – they are left out unless you
include them explicitly. **Export as CSV …** and **Export as vCard …** save the customers shown with the same details;
the vCard carries customer number, VAT ID, Leitweg ID and invoice email as separate fields.

On the right is the [customer file](#customer-file) with **Quote** and **Invoice** for this customer. **More** (…)
next to them and right-clicking a customer offer **Edit …**, **Write email**, **Statement …**, with open invoices
**Statement of claim …**, **Merge …**, **Archive** or **Restore from archive**, **Export personal data …** and,
depending on the state, **Restrict (data protection) …**, **Anonymise …** or **Delete …**; the right-click also **New
quote** and **New invoice**. **Merge …** cleans up customers entered twice: documents, orders, projects, activities,
SEPA mandates and known accounts move to the chosen customer, missing details, contact persons, delivery addresses and
tags are added there, and the duplicate is deleted. Customers with documents can only be archived or merged, not
deleted.

In a project, the **Customer** field suggests your customers. **Quote** and **Invoice** at the top of the project
create a draft with the project’s selling price; **Documents** lists all documents of the project.

### Customer file

![Customer file](images/39-kundenakte.png)

To the right of the customer list is the file of the selected customer. At the top are the tags and, if set, **Dunning
block** (the tooltip gives the reason) or **Restricted until …**. Below are the key figures from documents in the
currency of the settings:

- **Revenue** in the current year and **Total revenue:** net from invoices less credit notes.
- **Open** and **Overdue** (red).
- **Avg. days to pay:** days from the invoice date to the last payment, averaged over the paid invoices.
- **Last payment** and, after an overpayment, **Credit**.

Then the details with **Invoice email**, the result of the last VAT ID check and **Terms**; email addresses and phone
numbers can be clicked. Then **Contact person** with **Main contact**, **Delivery addresses** with **Default**, **SEPA
mandates**, **Known accounts**, **Activities**, **Orders**, **Documents** with drafts and status, **Payments** (the
last five, **Show all …** shows all of them) and the **Change log**. Clicking an order, document or payment opens it.

- **SEPA mandates:** appear with payment method direct debit. **+** (**Add SEPA mandate**): **Mandate reference**
  (suggested from the customer number and a sequential number, e.g. K-1001-01; up to 35 characters without spaces,
  unique), **Signed on**, **Account holder**, **IBAN**, **BIC**, **Core direct debit** or **B2B direct debit** and
  **Recurring** (off: one-off). Status: **active**, **used** (a one-off mandate after its debit), **expired** (36
  months without a debit) or **revoked**. New invoices take the newest active mandate; an invoice with a mandate that
  is no longer active can’t be issued. An unused mandate can be changed with **Edit …** or removed with **Delete**, a
  used one only with **Revoke**; for new details, add a new mandate.
- **Known accounts:** IBANs the customer has paid from. FilMaNH remembers them when matching a bank statement and
  recognises the customer by them; **Forget** removes one.
- **Activities:** **+** (**Add activity**) records a **Note**, a **Call**, an **Email**, a **Meeting** or a
  **Follow-up** with date and text. A follow-up also has the day it is due and a checkbox to tick it off; due ones are
  red. A click on the text changes an entry, × deletes it. Due follow-ups of all customers also appear in the overview
  under **To do** (the first three; **Show** opens the customer), at the top of **Customers** and under **Revenue** ›
  **Key figures**.
- **Change log:** expands to show when which field was changed from which value to which, plus creating, archiving,
  merging, mandates and restrictions. It cannot be changed.

**Statement …** (under **More** or on a right-click) compiles a customer’s invoices with your letterhead and in their
language, the selection on the left, the PDF on the right:

- **Open items:** all invoices open as of today with due date, amount and remaining amount, overdue ones with the
  number of days; credit from overpayments is deducted. Below is the total, with a GiroCode for euros and an IBAN
  entered.
- **Period** with **From** and **To** (default 1 January to today): invoices, credit notes, payments and adjustments
  with debit, credit and balance, starting with the balance on the first day.

**Save as PDF …** or **Send by email**: a new message to the invoice email with its copy recipients and the PDF
attached. Introduction, closing and email come from the [text templates](#text-templates) **Open items** or
**Statement**. Documents in a currency other than the one in the settings are not included.

**Data protection:**

- **Export personal data …** (Art. 15 GDPR): a ZIP file with `Stammdaten.json` (master data with contact persons and
  delivery addresses, mandates, activities, change log), `Stammdaten.csv`, all issued documents and reminders as PDF
  and `Auskunft.txt` with controller, purposes, legal bases, recipients, retention period and rights. For customers
  with a language other than German, this text is in English (`Information.txt`).
- **Restrict (data protection) …** (Art. 18 GDPR, § 35 (3) BDSG): for customers whose documents still have to be kept.
  Phone, mobile, email addresses, website, note, letter greeting, contact persons, delivery addresses, tags, dunning
  block and activities are deleted immediately. Name, address and documents remain until the end of the longest
  retention period; until then the customer is listed as restricted in the **Archive**, read-only and in no selection.
  **Lift restriction** undoes this; whatever was deleted stays deleted.
- **Anonymise …:** only once all retention periods have ended. Permanently deletes all of the customer’s documents
  with payments, reminders and files, their activities, mandates and the change log; only the customer number remains.
- **Delete …:** only for customers without issued documents; drafts are kept without a customer.

The periods are the same as for **Keep until** in the document: in Germany 8 years for invoices and credit notes,
6 years for quotes, order confirmations and pro forma invoices, in Austria 7 years, each from the end of the year.

### Items

![Items](images/42-artikel.png)

**Items** in the sidebar keeps goods and services that appear on documents again and again, with **Number**,
**Category**, **Price** per unit, **Margin** and how often they are used in documents (**Used**, the tooltip gives the
date of last use); items with tiered prices are marked **Tiered**, those from a project **Project**. **Active** and
**Archive** switch the list, the categories next to them narrow it; at the top are the number of items and of price
checks. Columns sort as for customers. The search field (⌘F or Ctrl+F) also finds items by description, EAN/GTIN,
commodity code, storage place and note; arrow keys select, Enter or a double-click opens the item’s page.

**+** (⌘N or Ctrl+N) adds an item:

- **Name**, **Item number**, **Category** (suggests existing ones) and **Description**. If the number is left empty,
  FilMaNH assigns the next free one (highest existing plus one, starting with A-1001); each number exists only once.
- **Price** as **net** or **gross**, **Unit** and **VAT**.
- **Tiered prices:** **Add tier** sets from which quantity a different unit price applies, in the same price basis as
  **Price**. The highest tier reached applies.
- **Cost per unit (net):** gives the **Margin** on the net price.
- **EAN/GTIN** (FilMaNH checks the check digit), **Commodity code** (customs tariff number, digits only, e.g. 3926 90
  97) and **Country of origin** for e-invoice, pro forma invoice and customs.
- **Note:** only for you, not on documents.

**Price check:** if the price or a tiered price is below cost, **below cost** appears next to the margin, and the list
shows it in red. If it doesn’t cover the costs plus the **Markup** from Settings › Costs, **Price check** appears next
to it, and the list shows the margin in orange.

Right-clicking an item offers **Edit …**, **Duplicate …** (copy with a new number), **Label …**, **Open project** (for
items from a project), **Archive** or **Restore from archive**, and **Delete …**. Only items that are not used in any
document can be deleted; archive the others. FilMaNH no longer suggests archived items.

**Import and export** (…) at the top: **Import …** reads items from a CSV file (from Lexware Office, sevdesk or Excel,
for example). FilMaNH detects separator and character set and assigns the columns by their headings; **Columns** lets
you change that, one column must be **Name**. Units may be given as a word (“Stück”, “Std.”, “pcs”), tax rates as “19”
or “19 %”. The **Preview** shows what will be imported. Rows without a name or with an unknown unit, unknown tax rate,
invalid price or unknown country are left out, as are items that **already exist** (same number or same name) – unless
you include them explicitly, then with a new number. Tiered prices go in a **Tiered prices** column as “quantity:
price”, several separated by “|” (e.g. “10: 11.50 | 50: 10”). **Export as CSV …** saves the items shown, including
tiered prices.

**From a project:** in the project under **Selling price**, **Save as item …** creates an item with the project’s
name. The price is the net selling price per piece (**Pieces**), the costs are the cost price per piece without markup
– provided all prints are deducted and all spools have a price. After that, the item’s costs follow the project (new
prints, prices, labour). The project lists its items with price and price check against the project’s markup; **Open
project** on right-clicking the item leads back.

**In documents:** while you type the name of a line, matching items come first (searched by name, number, EAN/GTIN,
category and description), followed by lines from earlier documents; ↓ and Enter or a click take one over. An item
brings its name, description (if still empty), unit, tax rate, price, item number, EAN/GTIN, commodity code and
country of origin. FilMaNH converts the price to the document’s price basis (net or gross); with tiered prices it
follows the quantity as long as you don’t change it by hand. For a line without an item, **More** (…) next to it or a
right-click with **Save as item …** creates one, prefilled with its details; after that the line belongs to it. The
lines of an order suggest items too, there with net prices.

The command palette (⌘K or Ctrl+K) finds items by name, number, category and EAN/GTIN and offers **New item**.

#### Stock and storage place

![Item with stock](images/63-artikel-bestand.png)

If you print ahead, turn on stock on an item’s page with **Track stock …** and enter how many there are right now.
Items without stock, such as services, stay as they are.

- **Take out …**, **Put in stock …** and **Count …** change the stock, with a **Note** if you like. **Count …** sets it
  to the counted quantity.
- **Storage place** and **Minimum stock** open with a click on them. The storage place is free text and suggests
  existing places.
- The **History** shows every movement with the stock after it. **Undo** reverses one with a counter-entry.
- **More** (…) › **Stop tracking stock …** ends it, the history is kept.

**Reprint:** **Link print file …** picks a model from the [catalog](#11-models) or from the history, just one plate if
you like, and the **Quantity per print**. An item can have several print files. **Schedule …** puts the print in the
[print plan](#8-print-plan), as often as it takes to reach the minimum stock again. Items below the minimum stock are
listed under **Reprint**.

The stock changes **by itself** like this:

- A finished print of a linked print file adds the quantity per print (can be turned off with **Put finished prints in
  stock automatically**). Aborted prints and scrap don’t count; if a print becomes scrap later, its quantity is taken
  off again.
- An issued delivery note takes the items out, an invoice only what no delivery note has taken yet. Drafts change
  nothing, a cancellation puts them back.
- If there isn’t enough stock, the document can still be issued; the stock is then negative.

**Label …** prints a label with name and number, optionally with **Price**, **Storage place**, **QR code**,
**Description** and **Barcode (EAN)**. Printers and templates are the same as for [spools](#labels). Scanning the QR
code or the EAN opens the item – on the computer, the station and in the phone apps.

![Label for an item](images/64-artikel-etikett.png)

### Orders

![Orders](images/43-auftraege.png)

An order keeps together everything that belongs to a customer’s order: quotes, order confirmation, delivery notes,
invoices, projects with their prints, time and files. **Orders** in the sidebar counts the open ones, in red as soon
as one has passed its delivery date.

At the top are **Order backlog** (what ordered jobs still have to invoice), **In prospect** (value of inquiries and
quotes), **Outstanding receivables** (unpaid invoices of all orders) and **Overdue**. **Open** shows all running
orders, next to it each status that occurs with its count, **Closed** the paid, cancelled and lost ones; the tags
below narrow the list.

The list shows **Number**, **Order** with priority (! high, !! urgent), tags and a clock while time is running,
**Customer**, **Due** (red if passed), **Value** net, **To invoice** and **Status**, with partial deliveries marked
**partly delivered**. By default it is sorted by due date; columns sort as for customers. The search field (⌘F or
Ctrl+F) also finds orders by the customer’s order number, note, tags and lines; arrow keys select, Enter or a
double-click opens. The right-click offers **Open**, **Mark as cancelled**, **Mark as lost** (for inquiries and
quotes), **Status from documents** (after a manual change) and **Delete …**. Deleting only works without issued
documents; drafts and projects remain, just without an order.

**+** (⌘N or Ctrl+N) adds an order: **Title**, **Customer** (a new name can be added as a customer right away) and
**Delivery date**; **Create** opens it. FilMaNH assigns the number immediately from its own number range, default
AU-2026-0001, adjustable under Settings › **Company** › **Numbers** (**Order**).

An issued quote or order confirmation becomes an order with **Create order** under **More** (…) in the document or on
right-clicking it in the list. The order takes over the subject as title, customer, contact person, the customer’s
order number, delivery address, project and contract reference, the date of supply as delivery date and the lines with
net prices, without optional and alternative items; the document then belongs to the order. If a document already
belongs to an order, **Open order** appears there instead.

Orders also appear in the customer file (with status), in the project on the right under **Order** and in the document
under **Order**. The command palette (⌘K or Ctrl+K) offers **New order** and finds orders by number, title, customer,
the customer’s order number and tag. The overview reports orders that are due in the next 7 days or already overdue
and not yet delivered.

#### In the order

![Order](images/44-auftrag.png)

Every change is saved immediately.

- **Title**, **Customer**, **Contact person** (one of the customer’s or **Customer default**), **Customer’s order
  number**, **Received**, **Delivery date** and **Priority** (**Normal**, **High**, **Urgent**).
- **Tags:** type and press Enter; orders and customers share the tags, new ones get a colour.
- **Note:** only for you.
- **More details:** **Delivery address** (if the customer has any), **Hourly rate for time entries** (empty means the
  **Hourly rate for your work** from Settings › Costs), **Project reference (for e-invoices)** and **Contract
  reference**.

Below are **Order value** (the lines net; without lines the order confirmation, otherwise the latest quote not
declined), **Invoiced** (invoices including advance payments less credit notes, net), **Paid** with the amount
outstanding and **Still to invoice**.

**Status:** it follows the order’s documents, prints and time:

- **Inquiry:** no document issued yet.
- **Quoted:** a quote has been issued.
- **Ordered:** order confirmation issued, quote accepted or an invoice issued, including an advance payment invoice.
- **In progress:** a print in one of the order’s projects, a time entry, a partial delivery or an invoice other than
  an advance payment invoice.
- **Finished:** the projects have prints, none is running, and all projects are closed.
- **Delivered:** all lines have been delivered.
- **Invoiced:** all lines have been invoiced.
- **Paid:** everything is invoiced and no invoice is open any more.
- **Lost:** all quotes have been declined.

Clicking the status at the top sets it by hand, including **Cancelled** or **Lost**; a dot after the status shows
this. It then stays until **Status from documents (…)** lets it follow again. Every change is recorded in the history.

**Items** with **Product**, description, **Quantity**, **Unit**, **Unit price (net)**, **VAT** and **Total**; the name
suggests items and earlier lines as in a document. **Add item** adds a line. Under **Progress**, two bars show how much
has been delivered (issued delivery notes) and how much invoiced (invoices less credit notes). Delivered or invoiced
lines can no longer be removed. The progress per line is tracked by the documents created in the order via **Document**
and their follow-up documents. For items with [stock](#stock-and-storage-place), the line below shows how many are in
stock, where, and how many are still missing; **Schedule …** reprints the missing ones.

**More** (…) at the top: **Create project**, **Assign documents …** and, as long as no document has been issued,
**Delete order …**.

#### Documents from the order

**Document** (at the top or under **Documents**) creates a draft and opens it:

- **Quote** and **Order confirmation:** all lines, the delivery date as date of supply.
- **Delivery note:** whatever has not been delivered yet.
- **Invoice for the remainder:** whatever has not been invoiced yet.
- **Advance payment invoice …:** **Share** of the order value (default 30%) or **Net amount**; **Create draft** writes
  “Advance payment for order …” as a line, split by the tax rates of the lines.
- **Partial invoice …:** the open lines are ticked, with **Net total**; **Create draft** invoices what is still open
  of the ticked ones.
- **Final invoice** (as soon as an advance payment invoice has been issued): whatever has not been invoiced yet, with
  the order’s issued advance payment invoices deducted (§ 14 (5) UStG, see [Quotes and
  invoices](#quotes-and-invoices)).
- **Pro forma invoice:** whatever has not been invoiced yet.

Each document takes over customer, contact person, delivery address, the title as subject, the customer’s order
number, the order number, project and contract reference and the order’s first project. If everything has already been
delivered or invoiced, FilMaNH says so instead of creating an empty document. Follow-up documents from a document of
the order, such as the invoice from the order confirmation, also belong to it.

**Documents** lists all of the order’s documents with status and amount and names the drafts; a collective invoice
covering several orders is marked **Collective invoice**. The right-click offers **Open**, for a delivery note in
draft **Attach material traceability**, and **Remove from order**. **Assign documents …** adds existing documents of
the same customer that don’t belong to an order; they count in the totals but don’t change the progress per line.
**Record supplier invoice** creates an expense for this order; supplier invoices then appear under **Supplier
invoices** and count in the post-calculation.

#### Production and time

**Production** shows the order’s projects with the state of their prints (e.g. “2 of 3 done · 1 running”) and the
number of prints at the top. **Create project** creates a project with the order’s title and customer and opens it;
**Assign project …** adds an open project that doesn’t belong to any order yet. A project belongs to at most one
order; **×** takes it out. If some prints are finished and others not, and not everything has been delivered yet,
**Partial delivery possible** appears next to it.

**Time:** type an **Activity** and click **Start**. The stopwatch keeps counting even if you leave the page or quit
FilMaNH; **Stop** rounds up to whole minutes. At most one runs per order. **Record time** adds an entry afterwards:
date, **Activity**, **Duration** (1:30, 1.5 h or minutes), **billable** and **Hourly rate**, preset from the order or
the settings. A double-click changes an entry, **×** removes it.

**Bill (…)** turns all open billable time into a draft invoice: one line in hours per activity and hourly rate
(without an activity “Labour”), with the first to last day as service period. Billed time shows its invoice and can no
longer be changed; if the draft is deleted, the time is open again.

#### Post-calculation

![Post-calculation](images/45-nachkalkulation.png)

**Post-calculation** compares **Plan** and **Actual**:

- **Net revenue:** planned the order value, actual what has been invoiced.
- Less **Material** (including failed prints) and **Power and machine** from the prints of the projects, **Purchased
  parts** of the projects and **Supplier invoices** for the order (net, gross for small businesses): **Contribution
  margin I**.
- Less **Labour in projects** and **Time on the order**: **Contribution margin II**.
- **Costs:** in the plan from the costs of the items in the lines – only if every line has an item with costs.
- **Margin:** contribution margin divided by revenue.

Labour and time cost the **Hourly rate for your work** from the settings, including non-billable time; without an
hourly rate, labour doesn’t count as a cost. **Costs above plan** appears if the costs exceed the plan by more than
10%, **Loss** if the actual contribution margin is below zero. If not all prints are deducted or not all spools have a
price, “Incomplete” appears below. [Revenue](#revenue) shows the contribution margin of all orders.

#### Files and history

**Files:** **Add file …** attaches drawings, 3D files, photos or the customer’s purchase order, up to 25 MB per file.
They are stored in the database and thus in every backup. **Save …** stores a copy, **×** removes the file.

**History:** when the order was created, every status change (automatic or by hand), documents, projects and files
that were added or taken out, and billed time. It cannot be changed.

#### Collective invoice

Several delivery notes of one customer, even from different orders, can be billed in one invoice. In **Quotes**,
right-clicking an issued delivery note that hasn’t been invoiced yet offers **Collective invoice …**: the dialog shows
all of this customer’s delivery notes not yet invoiced, with the chosen one ticked. **Create invoice** turns them into
a draft invoice: per delivery note a heading “Delivery note … of …” with its lines and, with several lines, a
subtotal. The service period runs from the day of the first to the day of the last delivery note; order number and
delivery address come from the first. Each order involved counts its share.

Invoiced delivery notes are marked **invoiced** in the list, also after **Create invoice** from a delivery note. If
the invoice is deleted or cancelled, they are open again.

#### Material traceability

For a delivery note that belongs to an order or project, the material traceability shows what was used for printing:
per finished print of the projects (without failed prints) part, date, printer, manufacturer, material and colour,
spool, **Batch** and usage in grams, at the end the total per material. The PDF carries the letterhead, the delivery
note number and the order; the batch comes from the spool’s details.

In the delivery note draft under **Material traceability**: **Attach** adds it to the delivery note as an attachment
(replacing an older one), **Save …** saves it as PDF. For an issued delivery note: **More** (…) › **Save material
traceability …**.

### Quotes and invoices

![Invoices](images/35-rechnungen.png)

**Quotes** shows quotes, order confirmations, delivery notes and pro forma invoices, **Invoices** shows invoices and
credit notes, each with totals, filter and year. Filters in **Invoices**: **All**, **Open**, **Overdue**, **To
remind**, **Paid**, **Drafts** and **Series** (see [Recurring invoices](#recurring-invoices)); in **Quotes**: **All**,
**Open**, **Accepted** and **Drafts**. Columns: **Number**, **Customer**, **Date**, **Due** or **Valid until**,
**Amount** and **Status**. Next to the customer are the document type (e.g. delivery note or final invoice), the
subject and, for delivery notes already included in an invoice, “invoiced”. Columns sort as for customers; the search
also finds amounts and customer numbers, and below the list are the count, total and amount outstanding of the
documents shown.

Right-clicking a document offers **Open**, **Save PDF …**, **Send by email …**, **Record payment …**, **Send reminder
…**, **Copy as draft**, **Open order** or **Create order** (see [Orders](#orders)), for drafts **Delete draft** and
for issued documents **Cancel**. For a delivery note, **Collective invoice …** combines it with other open delivery
notes of the same customer into one invoice (**Create invoice**): one heading per delivery note, a subtotal with
several lines, and the first to last delivery note as service period. The delivery notes then count as invoiced until
the invoice is deleted or cancelled.

An invoice that has been reminded shows the last reminder level next to its status, with an overpayment “Credit”; **To
remind** shows overdue invoices whose last reminder deadline has passed. **+** selects the document type: in
**Quotes** **New quote**, **New order confirmation**, **New delivery note** or **New pro forma invoice**, in
**Invoices** **New invoice** or **New series …**. ⌘N or Ctrl+N starts a quote or an invoice straight away. Credit
notes are created from an invoice.

#### Draft

![New invoice](images/36-rechnung.png)

A new document is a **Draft** and is saved as you type; on the right is a preview of the PDF.

- **Customer:** typing searches by name, number, town or email; with nothing typed, the most recently used customers
  come first, and a new name can be added as a customer right away. **Without customer record** enters the address in
  this document only; **Change for this document** changes it for this document only. The document takes over the
  customer’s address, tax case, language and payment term and their terms: early payment discount, discount, net or
  gross prices, the delivery address marked **Default for new documents** and, for payment by direct debit, the valid
  mandate. Choosing another customer resets them.
- **Contact person** (businesses with contact persons): one of them or **none**. They appear in the address and in the
  e-invoice; the email for quotes, order confirmations, delivery notes and pro forma invoices goes to their address.
- **Date:** invoices and credit notes carry the date they are issued; an older draft moves to today, the payment term
  and the collection date with it. Quotes, order confirmations, delivery notes and pro forma invoices can be dated
  freely. **Date of supply** as a **Day** or **Period** (for delivery notes **Delivery date**), for quotes **Valid**
  in days.
- **Type** (invoice): **Invoice**, **Advance payment invoice**, **Partial invoice** or **Final invoice** (see [Advance
  payment and final invoice](#advance-payment-and-final-invoice)).
- **Payment** (invoice): **Not yet paid** with **Payable** in days and, if needed, an **Early payment discount** with
  rate and period; the invoice states the date and the reduced amount. Already paid: **Received in cash, recorded in
  the till**, **Received by card**, **Received online, e.g. PayPal** or **Received by bank transfer** – the invoice
  then confirms receipt instead of stating a payment term, and it is paid as soon as it is issued. For cash, the
  payment then appears on the invoice with the account **Cash**. FilMaNH is not a till and keeps no cash book: record
  cash receipts in your till; the invoice only records that the money arrived there.
- **Default notice** (invoice to a private customer in Germany): the notice under § 286 (3) BGB, preset from the
  company details and switchable off here for this invoice.
- **Subject**, the customer’s **Order number**, **Tax** (with VAT, small business, intra-Community supply, reverse
  charge, export, **Service outside the EU, not subject to VAT**, such as design work for a company in Switzerland, or
  **EU distance sale, VAT of destination country** – the matching note goes on the document), **Language** and
  **Project**.
- **Prices:** **Net** or **Gross**. With Gross you enter prices including VAT; the amount stays exact to the cent, and
  the document shows the net amount and the VAT included below it. Switching converts the prices.

**Distance sales in the EU (OSS):** if the switch **Distance sales in the EU** is on under Settings › **Company**
(with VAT only), the tax case **EU distance sale, VAT of destination country** is available; new documents for
customers without a VAT ID in another EU country start with it. The lines take the VAT rates of the country of
destination; a rate that doesn’t exist there becomes its standard rate. Businesses with a VAT ID get an
intra-Community supply instead. Threshold and return are under **Tax** › **OSS**.

#### Line items

![Quote with heading and optional item](images/46-angebot-positionen.png)

- **Items** with **Quantity**, **Unit**, **Unit price (net)** (or **Unit price (gross)**) and, if needed, their own
  tax rate; **Discount** below the totals applies to everything. Enter in the price of the last line starts a new one.
  **More** (…) next to a line, or a right-click: **Move up**, **Move down**, **Duplicate**, **Insert item below** and
  **Remove item**; **Undo** brings a removed line back.
- **Suggestions:** while you type a name, FilMaNH first suggests items (name, number or EAN), then lines from earlier
  documents with unit and price; ↓ and Enter take one over. An item brings price, unit, tax rate, item number, GTIN,
  commodity code and origin; with tiered prices the price follows the quantity as long as it hasn’t been changed by
  hand. **Save as item …** in the menu turns the line into an item (see [Items](#items)).
- **More lines** (⌄ next to **Add item**) or **Insert heading below**, **Insert text below**, **Insert subtotal
  below** and **Insert page break below** in the menu: a **Heading** structures the lines, a **Text** is a paragraph
  without a price, a **Subtotal** adds up the lines since the last heading or subtotal, a **Page break** starts a new
  page in the PDF. Only items get numbers. **Remove line** deletes such a line.
- **Discount, item number …** in a line’s menu opens **Discount** in percent for this line only, **Item number**,
  **GTIN**, **Commodity code** (customs tariff number) and **Origin** (country). Discount, item number, commodity code
  and origin appear on the document below the name, everything together in the e-invoice. **Remove details** deletes
  these details again.
- **Optional item** (extra, if wanted) and **Alternative item** (instead of another one) exist only in quotes, in a
  line’s menu; **Fixed item** reverses this. They don’t count towards the total: the document shows them with
  “(optional)” or “(alternative)” and a grey amount, with a note below that they are not included in the total. When
  the quote becomes an order confirmation, delivery note, invoice or pro forma invoice, FilMaNH asks **Which optional
  and alternative items should be included?**: ticked ones become fixed items, the others are dropped. **Copy as
  draft** keeps them.
- **Texts:** **Introduction** and **Closing**. If there are templates of your own for this document type and language
  under Settings › **Company** › **Text templates**, the menu next to them picks one of them or the **Default**; it
  also applies to the email. **{ }** inserts a placeholder, e.g. `{salutation}` or `{due}`; it is filled in when
  issuing.

#### More details

**Add details** below the texts extends the draft; × removes a detail again.

- **Delivery address:** a different address, if you like via **Choose a customer address …** from the customer’s
  delivery addresses. It appears on the document below the title and in the e-invoice.
- **References:** **Our order number**, **Project**, **Contract** and, for invoices and credit notes, **Delivery
  note**; they appear in the info block and in the e-invoice.
- **Foreign currency:** **Currency** (e.g. CHF, USD or GBP) and **Rate** as “1 EUR = …” with **Source**. Invoices,
  credit notes and pro forma invoices with VAT need the rate; the document states it and the VAT additionally in euros
  (§ 16 (6) UStG). GiroCode, direct debit and small-amount invoices are only available in euros.
- **SEPA direct debit** (invoice with **Not yet paid**): **Mandate reference**, **Mandate dated**, **Account holder**,
  IBAN, BIC, **Collection date** (suggested: document date plus **Direct debit lead time** from Settings ›
  **Company**), **B2B direct debit** and **Creditor ID** from the company details. The invoice announces the
  collection with amount, date, shortened IBAN, mandate reference and creditor ID, without GiroCode. If the customer
  pays by direct debit and has a valid mandate, it is already filled in for new invoices to them (with a creditor ID
  in the company details). The file for the bank is created under [Payments](#payments).
- **Shipping and customs:** **Shipping method**, **Tracking number**, **Packages**, **Weight** net and gross in kg,
  **Incoterms** with place, **Reason for export** and **EORI number** (from the company details). They appear in one
  line below the items. A delivery note takes them over from the document it is created from and passes them on to the
  invoice made from it.
- **Attachments:** **Attach file …** takes PDF, PNG, JPEG, CSV, XLSX or ODS, at most 20 files, up to 10 MB each, 20 MB
  in total. The document lists them below the items; when issuing, FilMaNH embeds them in the PDF, for invoices and
  credit notes also in the e-invoice.

#### Advance payment and final invoice

**Type** in an invoice draft; introduction and closing change with it as long as you haven’t edited them. Advance
payment, partial and final invoices share the invoice number range. They can also be created directly from an order
(see [Orders](#orders)).

- **Advance payment invoice:** before the work is done; the document notes that it will be settled with the final
  invoice.
- **Partial invoice:** for a finished part of the work; it is not deducted in the final invoice.
- **Final invoice:** **Deduct advance payment …** below the totals selects issued advance payment invoices of the same
  customer in the same currency. The document deducts each one with number, date, net amount and VAT and states the
  **Balance due**; early payment discount, GiroCode, direct debit and e-invoice refer to this remainder. A final
  invoice is issued as **Not yet paid**.

#### Pro forma invoice and delivery note

- **Pro forma invoice:** listed in **Quotes**, with its own number range (default PF-2026-0001). It carries the note
  “not a VAT invoice, for customs purposes only, not payable”, has no payment term and no e-invoice. Customs details:
  **Shipping and customs** under **Add details** and commodity code and origin per line. From a quote or order
  confirmation **Create pro forma invoice**, from the pro forma invoice **Create invoice** or **Create delivery
  note**.
- **Delivery note:** lines and quantities without prices, discounts, subtotals and totals, plus **Delivery date** and,
  if entered, **Shipping and customs**. The prices in the draft carry over to the invoice made from it. If the
  delivery note belongs to an order or project, **Attach** in the **Material traceability** row attaches the record
  (manufacturer, material, colour, batch and spool per printed part), **Save …** saves it as PDF.

#### Issuing

**Before issuing** lists what is still missing, e.g. the customer’s VAT ID for a supply within the EU. A small-amount
invoice up to €250 gross (Austria €400) needs no recipient; without one it carries no e-invoice data. This only
applies in euros and with **With VAT** or **Small business, no VAT**, not to final invoices, direct debits and
distance sales (OSS, § 33 sentence 3 UStDV).

**Issue** shows the number, recipient, date, amount and payment for a final check, then assigns the number and locks
the document: after that it can be neither changed nor deleted. FilMaNH fills in the placeholders in introduction and
closing and files the PDF in today’s letterhead, for invoices and credit notes with e-invoice; attachments are
embedded. An invoice that is already paid gets its payment straight away. A direct debit mandate from the customer
file must still be valid. If an order confirmation or invoice is issued from a quote, the quote is marked
**Accepted**. A wrong invoice is corrected with a **Credit note**; if it covers the whole amount, the invoice is
marked **Cancelled** (see [Cancelling](#cancelling)).

#### Issued documents

- **PDF** saves the PDF.
- **Email** opens the finished message with subject and text from the text template in the document’s language and the
  PDF attached; **Send** sends it through your [mailbox](#email) and marks the document as sent. Invoices and credit
  notes go to the customer’s invoice email with its copy recipients, other documents to the selected contact person,
  otherwise to the customer’s email. Public authorities and customers with delivery **Email with XRechnung** also get
  the XRechnung. Without a mailbox your mail app opens and you send the message there yourself; if it can’t take an
  attachment, an empty message opens along with the folder containing the file.
- **Paid …** records a payment with date, amount, **Payment method** and **Account**, partial payments too; within the
  discount period, **With discount: …** suggests the reduced amount. If it arrives by the deadline, the invoice is
  paid. If something is still open after the payment term, the invoice is marked **Overdue**; a quote past its
  validity is marked **Expired**.
- **Send reminder …** appears as soon as an invoice is overdue (see [Payment reminders](#payment-reminders)).
- Under **More** (…): from a quote **Create order confirmation**, **Create delivery note**, **Create invoice** or
  **Create pro forma invoice** (from an order confirmation the last three), from a delivery note **Create invoice**,
  from an invoice **Create credit note** or **Create delivery note**; also **Copy as draft**, for invoices of the type
  **Invoice** **Make recurring …** (see [Recurring invoices](#recurring-invoices)), for invoices and credit notes
  **Save XRechnung …**, for delivery notes **Save material traceability …**, for quotes and order confirmations
  **Create order**, for quotes **Accepted**, **Declined** and **Open again**, **Mark as sent**, **Send reminder …**,
  **Settle without payment …**, with a credit **Refund credit …** and **Offset against another invoice …** (see
  [Payments](#payments)) and, last, **Cancel**.
- **History:** when the document was issued, sent, paid, reminded or cancelled and which follow-up documents came from
  it, plus series, order and submitted direct debits. It cannot be changed.
- **Note:** only for you, not on the document.
- **Keep until:** the end of the statutory retention period – in Germany 8 years for invoices and credit notes,
  6 years for quotes, order confirmations and pro forma invoices, in Austria 7 years, each from the end of the year.
  In Germany, delivery notes only have to be kept until the invoice and have no entry. Issued documents can’t be
  deleted anyway.

### Cancelling

Issued documents are never deleted, and their numbers stay gap-free. **Cancel** under **More** (…) or on a
right-click:

- **Invoice:** **Cancel …** shows the credit note number, customer and amount; **Reason** is optional and is printed
  on the credit note. **Cancel invoice** immediately issues a credit note for the whole amount that refers to the
  invoice; the invoice is then marked **Cancelled**. Anything already paid appears on the credit note as a refund, and
  **Refunded …** records the repayment. If the invoice already has a credit note for part of it, record the rest as a
  **Credit note** as well. Together, the credit notes must not exceed the invoice amount.
- **Quote, order confirmation, delivery note, pro forma invoice:** marked **Cancelled** afterwards. **Undo** in the
  message restores the previous status, **Open again** under **More** sets the document to open.

### Recurring invoices

![Series](images/47-serien.png)

FilMaNH creates recurring invoices, e.g. for a maintenance contract, on schedule. **Invoices** › **Series** lists them
with **Customer**, **Interval**, **Next** (date), **Amount** per invoice and **Status** (**running**, **paused**,
**ended**), below them the running series net per month. Next to them are drafts still to be checked and **Problem**
if the last invoice could not be issued.

A series is created from an issued invoice with **More** (…) › **Make recurring …** – a copy of the invoice with its
attachments becomes the template – or empty via **+** › **New series …** in **Invoices** (also in the command palette,
⌘K) with **Customer**; the lines are then added via **Edit template**:

- **Name**, suggested from the subject or customer.
- **Interval:** **Weekly**, **Every 2 weeks**, **Every 4 weeks**, **Monthly**, **Every 2 months**, **Quarterly**,
  **Half-yearly** or **Yearly**. If the series starts on the last day of a month, every date stays on the last day of
  the month.
- **First date:** the next first of the month is suggested. If it lies in the past, only the invoice for the current
  period is created, not all past ones.
- **End:** **Open-ended**, **On a date** with **Last date** or **After a number** with the number of **Invoices**.
- **Service period:** **From the date (in advance)** – from the date until before the next one –, **Up to the date (in
  arrears)** – from the previous date until before this one – or **On the invoice date**.
- **When due:** **Check as draft** or **Issue right away**.
- **Note:** only for you.

On the right, **Upcoming dates** lists the next five dates with service period; if the first is today or earlier, it
says “The first invoice is created right away.” FilMaNH fills in `{service_period}`, `{month}`, `{quarter}` and
`{year}` in the subject and lines of the template with the period of each invoice: “Maintenance {month}” becomes
“Maintenance December 2026”, `{quarter}` becomes “Q4 2026”. Month, quarter and year are based on the start of the
service period. Placeholders in introduction and closing are filled in when issuing.

FilMaNH creates due invoices 90 seconds after starting and then every hour, one invoice per date. It carries the date
of the day it is created and a payment term with as many days as in the template. Address and direct debit mandate
come fresh from the customer details each time, contact person, delivery address and attachments from the template. If
FilMaNH was not running, it catches up on missed dates, up to 24 at once per series, the rest an hour later. If
issuing fails with **Issue right away**, the invoice stays a draft and the series shows **Last one not issued** with
the reason. If no invoice can be created from the template, e.g. because the customer is restricted, FilMaNH stops the
series (**On hold**).

The page of a series shows **Next invoice**, the amount per invoice, **Created** and **Issued**, below them the
**Invoices** of the series, **Upcoming dates**, **Settings** (**Change …**) and the **History**.

- **Edit template** opens the template like a draft, without date and date of supply; it is never issued.
- **Create now** brings the next date forward; the one after moves up.
- **Pause** skips the dates until **Resume**; it resumes from today.
- **More** (…): **Settings …**, **End** and **Delete series …**. Deleting removes the template; invoices already
  created remain, open drafts as ordinary drafts.
- If the **First date** (then **Dates from**) or **Interval** of a series with invoices changes, it continues from
  today at the new interval. A later **End** continues an ended series.

Drafts from series count towards the **Invoices** menu item. The overview reports recurring invoices to check
(**Check**) and series on hold (**View**); the menu item then turns red. With **Notifications** (Settings ›
**General**), you get a notification when invoices have been created or a series is on hold. If the station is the
main device, it creates the due invoices and reports them on the station and in the phone apps; this computer shows
and edits the series as usual.

### Payments

![Payments](images/48-zahlungen.png)

**Payments** in the sidebar has the tabs **Statement**, **Open items**, **Dunning run** (see [Payment
reminders](#payment-reminders)) and **Direct debits**. The number next to it gives overdue invoices for which no
reminder deadline is running any more.

#### Bank statement

**Import bank statement …** takes the transactions from an online banking file (up to 60 MB):

- **camt.052, camt.053, camt.054:** as XML or as ZIP with several statements. Pending transactions are skipped;
  FilMaNH splits batch bookings with single items (e.g. collected direct debits) into the individual transactions.
- **MT940** (.sta, .mt940, .txt).
- **CSV** from any bank and from PayPal: FilMaNH detects separator, character set, header row and columns itself. In
  the **Import bank statement** dialog everything can be changed: **Delimiter**, **Header row**, **Account** (for
  PayPal **PayPal**), **Currency** and the column per field, e.g. **Booking date**, **Amount** or **Debit (outgoing)**
  and **Credit (incoming)**, **Name**, **IBAN** and **Reference text** (also from several columns). Below are the
  first transactions as they will be imported; **Import** takes them over.

Transactions that are already there are not imported a second time, even if statements overlap; two identical bookings
on the same day stay two. The message afterwards says how many were new, already there or pending.

The list shows **Open**, **Matched**, **Hidden** or **All** transactions with **Date**, **Bank transaction** (name and
reference text), **Amount** and **Match**. For each open transaction FilMaNH looks for suggestions and names what
fits:

- **Invoice number:** appears in the reference text; several numbers make a **Combined payment**.
- **Amount** equal to the open amount, or **Amount less discount** if the booking date is within the discount period.
- **Known account:** an IBAN the customer has paid from before, or that of their SEPA mandate; otherwise the **Name**
  counts.
- **Combined payment:** the amount covers everything open for a customer.
- **Partial payment** or **Overpayment:** invoice number given, amount different; distributed by due date.
- For outgoing payments: **Returned debit** (return reason from the bank or “Rücklastschrift” in the reference text),
  **Refund** of a credit, refund for a **Credit note**, open supplier invoices and **Own transfer** from a transfer
  file (see [Expenses](#expenses)).

A suggestion is sure (green dot) if invoice number and amount match, or if the amount comes from a known account and
fits exactly one invoice or everything open for the customer. If two suggestions fit equally well, neither is sure.
**Accept … sure matches** matches all sure ones at once.

- **Apply** in the row matches the best suggestion.
- **Other …** or **Match …** (or a double-click) opens **Match transaction**: the **Suggestions** at the top, below
  them **Manually** with search by number, name or amount. Incoming payments go to open invoices (the customer’s
  first) or credit notes from suppliers, outgoing ones to refunds, returned debits or open supplier invoices, each in
  the same currency. The amount per invoice can be changed; for what is then missing: **Rest stays open**, **Rest as
  discount** or **Rest as bank fee** (e.g. charges for a foreign transfer; not for supplier invoices). **Assign**
  records the payments.
- **Hide** for transactions without an invoice (account fees, private items); **Show again** brings them back.
- Right-click: also **Undo match**, which removes the recorded payments again, and **Delete** for transactions without
  a match.

Every match is a payment on the invoice marked “Statement”. As **Payment method**, **Direct debit** applies if a
mandate or a return is involved, **PayPal** for the PayPal account, otherwise **Bank transfer**; as **Account** the
matching one from the **Other accounts** in [Company](#company), otherwise **Bank account**. FilMaNH remembers the
payer’s IBAN with the customer (customer file › **Known accounts**, where **Forget** removes it), and a supplier’s if
none is stored with them yet. A **Returned debit** reverses the payment on the invoice; the invoice is open again. A
partly matched transaction shows what is still open of it.

#### Payments on the invoice

**Paid …** on the invoice or **Record payment …** on a right-click opens **Record payment**:

- **Type:** **Payment**, **Bank fee**, **Early payment discount**, **Allowance**, **Bad debt**; for overpaid invoices
  also **Refund**. Everything except payment and refund is a settlement without money, at most the open amount.
- **Date** (not in the future) and **Amount**; **With discount: …** sets the reduced amount before the first payment
  until the end of the discount period.
- **Payment method** (**Bank transfer**, **Direct debit**, **PayPal**, **Card**, **Cash**, **Other**) and **Account**
  (**Bank account**, **PayPal**, **Cash** and the **Other accounts**): only for payment and refund.
- **Reason** for allowance and bad debt (required), otherwise **Note**.

**More** (…) › **Settle without payment …** opens the same dialog as **Record adjustment**, with early payment
discount preselected. If the reduced amount arrives within the discount period, FilMaNH records the rest as discount
itself; if the payment is reversed, this discount goes too. With the accrual basis, discount, allowance and bad debt
reduce the VAT in the month in which they are recorded (§ 17 UStG).

Under **Payments** in the document, each payment is listed with date, type, payment method, account and note. **×**
removes it together with the discount recorded with it; a matched bank transaction is then open again.

If the customer has paid too much, **Customer credit** appears there. Under **More** (…), **Refund credit …** records
the repayment (at most the credit); **Offset against another invoice …** opens **Offset credit**: **Invoice** (open
invoices of the same customer in the same currency), **Date**, **Amount**, then **Offset**. Both invoices record the
offset with a reference to the other. If a credit note has something to refund, **Refunded …** records the repayment.

#### Open items

![Open items](images/49-offene-posten.png)

**Open items** shows all invoices that were open on the **Cut-off date**; payments and credit notes count up to that
day. At the top is the ageing: **Not due**, **1–30 days**, **31–60 days**, **61–90 days** and **Over 90 days** overdue
plus **Total open**; clicking a band filters the list. Amounts in other currencies appear only in the list. It is
grouped by customer, with **Invoice**, **Date**, **Due**, **days** overdue, **Reminder level**, **Amount** and
**Open**; a double-click opens the invoice.

- **PDF:** the list per customer with ageing, e.g. for the annual accounts.
- **CSV:** customer, customer number, invoice, date, due date, days overdue, currency, amount and open amount.

#### Direct debits

Invoices can be collected by SEPA direct debit. This needs:

- in [Company](#company) the **Creditor ID** and the company’s IBAN; **Direct debit lead time** (default 14 days) sets
  how long after the invoice date the amount is collected; when issuing, the collection date moves with the invoice
  date.
- a mandate from the customer (customer file › **SEPA mandates**, see [Customers](#customers)). New invoices to a
  customer with a mandate carry the direct debit automatically, without early payment discount. Otherwise it is added
  via **Add details** › **SEPA direct debit**: **Mandate reference**, **Mandate dated**, **Account holder**, IBAN,
  BIC, **Collection date**, **B2B direct debit** and, if needed, a different **Creditor ID**.

The invoice then states amount, collection date, IBAN, mandate reference and creditor ID; this is the
pre-notification.

**Direct debits** lists the open invoices with direct debit: **Invoice**, **Customer**, **Collection date**,
**Mandate** (reference, IBAN, B2B or CORE, **one-off** or **recurring**) and **Amount**. If something is missing
(creditor ID, IBAN, mandate; revoked mandate; currency other than euro), the reason appears in the row and the invoice
can’t be selected. All others are preselected.

**Create direct debit file …** saves a file (pain.008) for upload to online banking. If a collection date is too
early, FilMaNH takes the next bank working day (excluding weekends, New Year’s Day, Good Friday, Easter Monday, 1 May
and 25/26 December). With **Record payments on the collection date**, the invoices count as paid on that day (direct
debit, bank account); otherwise the payment comes with the bank statement. Below:

- **Submitted, still open:** invoices in a file that are not paid yet.
- **Direct debit files:** each file with **Save …** and **Discard …**. After discarding, its invoices can be collected
  again; payments already recorded remain.

### Payment reminders

![Send reminder](images/37-mahnen.png)

**Send reminder …** shows the details on the left and the letter on the right, as it will print:

- **Level:** **Payment reminder**, **First reminder**, **Second reminder** or **Final reminder**; the next one is
  suggested. Introduction and closing change with it as long as you haven’t edited them.
- **Payable by:** the new deadline, suggested from the **Reminder deadline** under **Settings › Company**.
- **Reminder fee:** from the second reminder, the default from the company details. Fees and the flat-rate
  compensation are only possible once the customer is in default; the first reminder, which only puts the customer in
  default, must not cost anything.
- **Default interest** at the statutory rate: in Germany 9 percentage points above the base rate between businesses, 5
  for consumers (§ 288 BGB); in Austria 9.2 points above the base rate of 1 January or 1 July of the half-year between
  businesses (§ 456 UGB), 4% for consumers. FilMaNH calculates per period, with every change of the base rate and
  after every part payment; credit notes reduce the amount from the start. Suggested start: in Germany 30 days after
  the due date (between businesses only), in Austria the day after the due date; after a reminder, the day after its
  deadline if that is earlier. For consumers in Germany only after a reminder, unless the invoice carries the
  **Default notice for consumers** from **Settings › Company** (§ 286 (3) BGB): then also 30 days after the due date.
  **from** can be changed. If a new base rate is missing, the dialog says so; an update of FilMaNH brings it.
- **Flat-rate compensation €40.00:** between businesses only; the reminder fee is offset against it (§ 288 (5) BGB,
  § 458 UGB).

If the customer has other overdue invoices, they are listed under **Other overdue invoices**. Ticked, they go into the
same letter (a combined reminder): each with its own interest from its statutory start and, between businesses, its
own flat-rate compensation; the reminder fee is charged once. Every invoice records the reminder in its history.

Under **Texts** are the **Introduction** and **Closing** of the letter. `{ }` (**Insert placeholder**) inserts values
such as `{invoices}`, `{deadline}`, `{interest}` or `{fee}`, plus conditional text; `{if several}…{/if}` only appears
in a combined reminder. You create your own texts per level under **Settings › Company** › **Text templates**; the
template marked **Default for new documents** then applies to every reminder of that level, also in the dunning run.
If there are templates of your own, **Text template** chooses between them and the **Default**; the chosen one also
applies to the email.

Below are the invoice amount, anything already paid, interest, fees and **Amount due**; the letter adds a GiroCode.
**Create** files the reminder so it can no longer be changed. It then appears under **Reminders** in the document,
with PDF and email; once sent, or attached in the mail app, it counts as sent. A reminder is a letter, not an invoice:
no VAT and no e-invoice.

**Dunning block:** in the customer details under **Terms**, **Dunning block** stops reminders for a customer, with
**Reason** (optional) and **To** (empty: indefinitely). While it applies, no reminder can be created; the customer
file shows **Dunning block until …**, in the dunning run the invoices can’t be selected, and they don’t count under
**To remind**.

#### Dunning run

![Dunning run](images/50-mahnlauf.png)

**Payments** › **Dunning run** collects all overdue invoices with an open amount, grouped by customer: **Invoice**,
**Due** with the days since, **So far** (last level, with a running deadline **Deadline …**), **Next level** and
**Open**. All whose last reminder deadline has passed are ticked, except after a **Final reminder** – then the
[statement of claim](#statement-of-claim) is the next step. Invoices with **Dunning block** can’t be selected. The
overview reports “… invoices to dun” and leads here with **Dunning run**.

- **One letter per customer** (default): the selected invoices of a customer go into one combined reminder, at the
  highest pending level. Unticked, and for invoices without a customer from the customer list, each invoice gets its
  own letter.
- **Create … reminders** creates them all at once, with the defaults of the reminder dialog: deadline from the
  **Reminder deadline**, from the second reminder onwards, once the customer is in default, reminder fee and default
  interest, between businesses in euros also the flat-rate compensation.
- Afterwards: **Save all as PDF …** puts all letters in one PDF for printing; **Email** opens a message with the PDF
  to the customer for each letter and marks it as **sent**. Whatever could not be created is listed below with the
  reason. **Done** shows the list again.

#### Statement of claim

If a customer doesn’t pay despite reminders, right-clicking them in **Customers** (or **More** (…) in their file)
offers **Statement of claim …** as soon as something is open for them – for a debt collection agency, a lawyer or the
online application for a court order for payment (Online-Mahnantrag). Their overdue invoices as of the date under **As
of** are available to choose from. Per invoice FilMaNH calculates the **Principal**, **Default interest** from the
statutory start as when sending reminders, **Reminder costs** from the reminders and, between businesses in euros, the
**Flat-rate compensation** (reminder costs are offset against it); below that the **Total**.

- **Save as PDF …** and **Send by email:** the statement with the customer’s address, in their language.
- **Copy text for the court claim:** principal claims, interest (points above the base rate, with period), costs and
  total as text to transfer into the online application.

### Expenses

![Expenses](images/51-ausgaben.png)

**Expenses** in the sidebar manages supplier invoices, i.e. the invoices from your suppliers. The number next to it
gives invoices to be paid by transfer that are overdue, due in the next three days or whose discount expires by then;
in red if one is overdue. The overview reports them with **Pay**. Tabs: **Supplier invoices**, **Pay**, **Suppliers**
and **Cash-basis profit**.

**Supplier invoices** shows **Amount due**, **Overdue** and the year’s expenses net at the top. Only invoices you pay
by transfer yourself count as **Overdue**; direct debit, card and PayPal are paid automatically. Filters **All**,
**Open**, **Overdue**, **Paid**, **Cancelled**, plus the year and **Search**; the columns **Number**, **Supplier**,
**Date**, **Due**, **Amount** and **Status** can be sorted. **Credit note**, e-invoices, invoices with **no receipt**
and those **in transfer** are marked. **CSV** saves the list with all amounts, also in euros. The right-click offers
**Open**, **Record payment …** and **Cancel …**; only an invoice without payments can be cancelled, with a **Reason**.
⌘N or Ctrl+N starts a new supplier invoice.

#### Recording a supplier invoice

![Supplier invoice](images/52-ausgabe.png)

Drag the invoice as PDF, e-invoice (XML) or photo (PNG, JPG, WebP, HEIC) onto the window or choose **Read receipt …**:

- **E-invoices** (XRechnung and ZUGFeRD or Factur-X, as CII or UBL, also the XML in a ZUGFeRD PDF) are read in full:
  supplier with address, VAT ID and bank details, number, dates, amounts per tax rate, tax case, payment method and
  early payment discount. FilMaNH checks mandatory details, totals and tax; deviations are shown at the top.
- **PDFs without an e-invoice and photos** are attached; you enter the details.

If the supplier is already known (same VAT ID, IBAN or name), their defaults apply; otherwise it says “New supplier:
created on save.” **Record supplier invoice** starts without a file; it is then added with **Receipt …** or by
dragging.

- **Supplier:** from the list or new; **Edit …** or **Create …** opens their details.
- **Country** and **Supplier’s VAT ID** (needed for acquisitions and § 13b).
- **Invoice number**, **Invoice date**, **Service from**, **Service to**, **Due on**.
- **Credit note from supplier:** money comes back instead of you paying.
- **Subject** and **Category**, e.g. **Materials and goods**, **Spare parts, tools, maintenance**, **Electricity and
  energy**, **Software and subscriptions**, **Low-value assets** or **Fixed assets**.
- **Tax case:** **By country: …** (same country as the company: domestic; EU: acquisition; otherwise § 13b) or fixed
  **Domestic with input tax**, **Intra-Community acquisition**, **Reverse charge (§ 13b UStG)** (in Austria § 19
  UStG), **Import (import VAT)** or **Without input tax**.
- **Currency**, for a foreign currency with **Rate: 1 EUR =**.
- **Amounts:** per row **Description**, **Category** (**as above**), **Rate**, **Net**, **Tax** and **Gross**; FilMaNH
  calculates the others from one amount. **Another rate or category** adds a row. Below are **Net**, **Input tax**
  (for acquisitions and § 13b the tax you owe yourself, which is input tax at the same time; for imports the import
  VAT paid to customs), **Amount due** and **Open**.
- **Payment:** **Payment method** (**Bank transfer**, **Direct debit**, **Card**, **PayPal**, **Cash**, **Offset**),
  **Reference text**, **IBAN**, **BIC**, **Discount (%)** (at most 20) and **Discount until** with the deduction.
- **Order:** the invoice counts in the order’s post-calculation (see [Orders](#orders)); there, **Record supplier
  invoice** creates it with the reference right away.
- **Note:** only for you.

Notes at the top point out anything unusual: tax doesn’t match the rate, no file, VAT ID missing, low-value assets
above the limit (€800 net, Austria €1,000) or fixed assets below it. If the invoice number already exists for the same
supplier, “This invoice has already been recorded:” shows the existing one; FilMaNH doesn’t accept the same file a
second time.

**Record** or **Save** (⌘S or Ctrl+S) files the invoice with its own document number (ER-2026-0001 …). On the right is
the file, an e-invoice as a readable view; **Save readable view …** saves that as PDF. **File …** attaches further
files (up to 25 MB). All files are stored unchanged; the imported invoice cannot be removed.

**Record payment …** (for credit notes **Record refund …**) offers **Type** (**Payment**, **Early payment discount**,
**Allowance**), **With discount: …**, **Payment method**, **Account** and **Note**; if you pay the reduced amount
within the period, FilMaNH records the discount itself. Payments from the bank statement are marked as such. The
**History** records when the invoice was recorded, changed, paid or cancelled and which files were added.

#### Suppliers

**Suppliers** lists **Active** or **Archived** suppliers with **Number**, **Name**, **Invoices**, **Open**, **This
year (net)** and **Last** (date of the last invoice). When an e-invoice is imported, the supplier is created
automatically, likewise when a supplier invoice with a new name is saved. **New supplier** or a click opens their
details:

- **Supplier:** **Name**, **Supplier no.** (**automatic**: L-1001 …), address, **VAT ID**, **Tax number**, **Contact
  person**, **Email**, **Phone**, **Website**, **Our customer no. there**.
- **Bank:** **IBAN**, **BIC**, **Account holder**.
- **Defaults** for new supplier invoices: **Category**, **Tax case**, **Payment method**, **Payment term (days)**,
  **Discount (%)** and **Discount period (days)**.
- **Note**.

Right-click: **Edit …**, **Archive** or **Reactivate**, **Delete** (only without invoices).

#### Pay

**Pay** lists open supplier invoices with **Supplier** (account holder, IBAN, reference text), **Invoice**, **Due**,
**Early payment discount** and **Amount**, by discount period and due date. Ticked are those due in the next 7 days or
already overdue, or whose discount expires within 7 days; the discount is ticked as long as it is offered.

- **Execute on:** the day of the transfer, at the earliest the next bank working day. The discount only applies if
  this day is within the discount period.
- **Record payments on the execution date:** the invoices then count as paid, with discount; otherwise the payment
  comes with the bank statement.
- **Create transfer file …** saves a SEPA bulk transfer (pain.001) for upload to online banking; this needs your own
  IBAN in the **Company details**.

Invoices paid by direct debit, card or PayPal are listed under **Without transfer (direct debit, card, PayPal …)**; if
the IBAN is missing or invalid or the invoice is not in euros, the reason appears in the row. **In a transfer file,
not yet paid** and **Transfer files** with **Save …** and **Discard …** work as for direct debits; discarding also
removes the payments recorded with the file that have no bank transaction. In the bank statement FilMaNH recognises
the transfers from the file (**Own transfer**), individually or as a batch booking.

#### Cash-basis profit

**Cash-basis profit** shows for the current year and the two before it **Income**, **Expenses** and **Result** by
payment date: per **Month** **Income (net)**, **VAT**, **Expenses (net)**, **Input tax** and **Result**, below that
**Expenses by category** and **Fixed assets**, which are depreciated over their useful life and are not included in
the result. For small businesses the overview calculates gross. **PDF** saves it as provisional: without depreciation,
private withdrawals and contributions, payments to the tax office and expenses without a supplier invoice. It does not
replace a tax return.

Supplier invoices flow on: the input tax (for acquisitions and § 13b also the tax you owe yourself, for imports the
import VAT) goes into the VAT return under **Tax**; early payment discount and allowance reduce it in the month of
payment. The package for the accountant contains the files unchanged in the folder “Eingangsrechnungen” with a list,
and the DATEV export books them to creditors and expense accounts per category (see [For the
accountant](#for-the-accountant)).

### Revenue

![Revenue](images/38-umsatz.png)

**Revenue** in the sidebar shows per **Year** the **Net revenue** from issued invoices less credit notes, the **VAT**
(small businesses: progress towards the **Small business threshold**), **Received** by payment date and **Open** with
the overdue part. Below are the revenue per month as a chart and table, and **Per customer** with **Share** and the
amount outstanding; clicking a customer opens it.

Next to it are the tabs **Contribution margin** and **Key figures**; the year at the top right applies to all three.
Documents in the currency under Settings › **Costs** are counted; how many of the year’s documents in another currency
are missing is shown at the top. **CSV** next to a heading saves the table below it as a CSV file.

#### Contribution margin

![Contribution margin](images/53-deckungsbeitrag.png)

At the top **Net revenue** from the lines of the year’s invoices less credit notes, **Costs**, **Contribution margin**
and **Margin**. Contribution margin and margin only use the revenue for which costs are known; **Costs** names the
rest as “without costs: … revenue”.

**Customers**, **Items** and **Orders** switch the table:

- **Customers:** invoices, revenue, costs, contribution margin and margin per customer. Invoices of an order carry its
  actual costs from the post-calculation pro rata by revenue, other lines the costs of their item.
- **Items:** quantity, revenue and costs from the item (current values). Lines without an item appear under their name
  with “no item”, advance payment invoices in a separate row without costs.
- **Orders:** orders with invoices in the year, revenue and costs over the whole order as in the post-calculation
  ([Orders](#orders)). **Contribution margin I** deducts material, machine, purchased parts and supplier invoices,
  **Contribution margin II** also labour; the **Margin** refers to II. Without recorded actual costs, the costs of the
  items apply, marked **Plan**. Clicking the number opens the order.

A **!** at the costs means incomplete: more than 5% of revenue without costs, a line without costs, a print not
deducted or a spool without a price – the tooltip says what is missing. Negative values are red. Clicking a column
header sorts, clicking again reverses the order; by default the highest contribution margin comes first.

#### Key figures

- **As of today:** **Open items**, **Overdue**, **To remind** (as in the dunning run), **Orders due in 7 days**,
  **Follow-ups due**, **Tax returns due** and **Recurring invoices in 7 days**, regardless of the year. A click opens
  the matching list.
- **Quotes** of the year by status (**Accepted**, **Declined**, **Expired**, **Open**, **Cancelled**) with count and
  net amount. The **Quote conversion** is the share of accepted quotes among accepted, declined and expired ones, **by
  count** and **by value**.
- **Payment time** of the invoices paid in full during the year: **Avg. to payment** from the invoice date to the last
  payment, weighted by amount, plus **Avg. payment terms** and **Paid on time**. Below are the ten customers who take
  longest, with **Avg. days** (red if longer than the average payment term) and **Late**.
- **Top customers and items:** the ten with the highest **Net revenue** each, with their **Share**.

### Tax

![Tax](images/54-steuer.png)

**Tax** in the sidebar prepares the returns to the tax office, for businesses in Germany and Austria: **Deadlines**,
**VAT return** (Austria: **UVA**), **ESL** (EC Sales List), **OSS** and [Archive](#archive). FilMaNH doesn’t submit
anything itself: you enter the figures in Mein ELSTER or FinanzOnline and upload files there. The number at the menu
item gives returns that are due, in red as soon as a deadline has passed.

They are based on the details under Settings › **Company** › **Tax**:

- **Taxation basis:** **Accrual basis** (by agreed consideration) or **Cash basis** (by consideration received).
- **VAT return:** **monthly**, **quarterly** or **none, annual only**.
- **Permanent filing extension** (Germany only): every VAT return one month later. With monthly returns also the
  **Special advance payment**; FilMaNH deducts it in the return for December (Kz 39).
- **EC Sales List:** **monthly** or **quarterly**, as soon as a VAT ID is entered. In Austria it follows the period of
  the UVA.
- **Distance sales in the EU:** invoices to consumers in other EU countries with the VAT of the country of destination
  (One-Stop-Shop).

When an amount counts:

- **Accrual basis:** with the supply (date of supply, for a period its end, otherwise the invoice date); credit notes
  on their date; early payment discount, allowance and bad debt on the day they are recorded (§ 17 UStG). Advance
  payments only count when paid.
- **Cash basis:** with the money, partial payments too; FilMaNH works out the VAT from the payment.
- Always by invoice or supply: intra-Community supplies (invoice date, at the latest the end of the month after the
  supply) and services to businesses in other EU countries.
- Documents in another currency count in euros at their rate.

#### Deadlines

**Deadlines** lists all returns per year with period, deadline and status: **Running**, **Open**, **Overdue**,
**Nothing to file** (ESL and OSS without transactions), **Filed on …** or **Changed since filing**. **Open** or a
double-click shows the return. The OSS return appears there as soon as **Distance sales in the EU** is on or there are
distance sales in the year.

- **VAT return Germany:** on the 10th of the following month, with permanent filing extension one month later; with
  **none, annual only** on 31 July of the following year.
- **UVA Austria:** on the 15th of the second month after the period.
- **EC Sales List:** in Germany on the 25th of the following month, in Austria at the end of the following month.
- **OSS return:** at the end of the month after the quarter.

If a deadline falls on a weekend or a nationwide public holiday (Austria: also Good Friday and 24 December), the next
working day applies – except for the OSS return.

At the top are notes on thresholds, each with **Settings**:

- **Small business:** threshold exceeded – in Germany €25,000 in the previous year or €100,000 in the current year, in
  Austria €55,000 or €60,500 – or more than 80% reached in the current year.
- **Cash accounting** with more than €800,000 revenue in the previous year (Austria €110,000).
- **VAT return monthly:** in Germany with more than €9,000 VAT in the previous year, in Austria with more than
  €100,000 revenue. **Quarterly** instead of annually in Germany with more than €2,000.
- **EC Sales List monthly** if the intra-Community supplies in the current or one of the four previous quarters exceed
  €50,000.
- **Distance sales** over €10,000 while **Distance sales in the EU** is off.

Instead of the returns, small businesses see **Turnover last year** and **Turnover this year** with the respective
limit; VAT return and EC Sales List don’t apply.

Each return shows its deadline at the top. Once the period is over, **Mark as filed …** with **Submitted on** and
**Note** (e.g. transfer ticket) records that the return has been filed and remembers its figures. If they change
afterwards, e.g. through an invoice with a date of supply in the period or a payment with the cash basis, it says
“Changed since filing: please file a corrected return”, in Germany with “(field 10 = 1)”. **Record correction …**
records the corrected return, **Remove note** (×) takes a note back.

Returns not marked as filed whose period is over appear in the overview and at the menu item until 45 days after the
deadline; so do filed ones that have changed since.

#### VAT return

![VAT return](images/55-voranmeldung.png)

Year and period at the top; the last completed period is preset. The table shows the fields of the form (Kz) with
**Taxable amount** and **Tax**: sales by tax rate, exempt and non-taxable sales, in Germany for information
**Included: reduction for bad debts** (Kz 50). Under **Deductible input tax** are input tax, intra-Community
acquisitions and § 13b from the supplier invoices ([Expenses](#expenses)). At the bottom **VAT**, **Input tax** and
Kz 83 **Advance payment** or **Refund** (Austria: KZ 095 **Tax payable**). In Germany the taxable amounts are in whole
euros, and FilMaNH calculates the tax for Kz 81 and 86 from them as the form does; Austria calculates with cents.

Clicking a field shows the entries behind it: date, document, type (invoice, payment, discount, allowance, bad debt),
customer, amount and tax; the number opens the document. Documents that can’t be evaluated, e.g. in a foreign currency
without a rate, are listed as a note below.

- **Document list** saves all entries of the period as CSV, with field, tax case and supplier invoices.
- **PDF** saves the VAT return for transferring and filing: fields, result and below them the documents per field,
  always in German.
- **File for FinanzOnline** (Austria) saves the UVA (U30) as XML for upload. This needs the **Tax number** with 9
  digits (tax office and tax number) under Settings › **Company**.

#### EC Sales List

**ESL** shows per VAT ID and type (**Intra-EU supply** or **Service**) the total in whole euros, with customer and
number of documents. With monthly filing in Germany, services appear in the last month of the quarter, for the whole
quarter. Below a number it says what is missing: “VAT ID missing.”, “Invalid VAT ID.”, “VAT ID invalid according to
the EU check.” or “VAT ID not verified.” – the number is checked at the customer with **Check**
([Customers](#customers)).

**File for ELSTER** saves the return as CSV for upload to Mein ELSTER, in Austria **File for FinanzOnline** as XML
(without Austrian UID numbers, with the tax number as above).

#### OSS

At the top **Distance sales last year** and **Distance sales this year** – net, to consumers in other EU countries –
next to the **Threshold** of €10,000. If a value is above it and **Distance sales in the EU** is off, FilMaNH points
this out. Below, the OSS return of the quarter per **Country** and **Tax rate** with **Taxable amount** and **Tax**;
**CSV** saves it for transfer to the portal (Germany: BZSt, Austria: FinanzOnline). In the VAT return these sales
appear under Kz 45.

### Archive

![Archive](images/56-archiv.png)

Tax › **Archive** collects what tax audits and retention require.

**Data export for tax audit** (§ 147 (6) AO): choose the period with the buttons (previous year, the three previous
years, this year, **All**) or with **From** and **To**; the previous year is preset. **Export …** saves a ZIP
following the German tax authority’s description standard: `index.xml` with DTD and 13 tables as CSV – documents,
lines, VAT, history, payments, reminders, customers, supplier invoices with lines and payments, suppliers, bank
transactions and number ranges. Documents count by document date, payments and reminders by their date. Audit software
such as IDEA reads the ZIP. Afterwards it shows how many records each table has.

**Process documentation:** a prefilled draft from company details, number ranges and settings – processes,
immutability, logs, data backup, retention and internal control system, always in German. **PDF …** sets it in your
letterhead, **Text (Markdown) …** saves it for further editing. You complete the parts in square brackets yourself.

**All sales data:** **Export …** saves a ZIP with all sales data as JSON (company, customers, items, documents,
orders, payments, supplier invoices, bank transactions, tax returns and more) and all files: issued documents,
reminders, supplier invoices in the original and the orders’ files. `LIESMICH.txt` describes the structure.

**Retention** shows per type the **Retention period**, **Legal basis**, **Count**, the oldest record, how many have
expired (**Period ended**) and the **Next end of period**:

- **Germany:** 8 years for invoices, credit notes, supplier invoices and bank statements, 6 years for quotes, order
  confirmations, pro forma invoices and reminders, 10 years for the process documentation; delivery notes without a
  period.
- **Austria:** everything 7 years (§ 132 BAO).

The period starts at the end of the calendar year and does not end while the tax assessment period is still running.
FilMaNH never deletes anything on its own.

**Customers whose periods have ended** lists customers none of whose documents still need to be kept, with **Retain
until**; restricted ones are marked. Their personal data must then be erased (Art. 17 GDPR) unless something else
requires keeping it: **Anonymise …** opens the customer ([Customers](#customers)).

### For the accountant

**For the accountant …** (button at the top of **Invoices**): **Last quarter**, this or last year, or a period with
**From** and **To**. **Save …** writes a ZIP file with all issued documents of the period as PDFs, in folders by
document type, the reminders in the folder `Mahnungen`, the period’s supplier invoices unchanged in the folder
`Eingangsrechnungen` and these lists (column names in German):

- `Belege.csv`: type, number, date, period of supply, due date, customer with number, country and VAT ID, tax case,
  reference (e.g. the invoice of a credit note), amounts, paid, status, file and checksum. Reminders are listed there
  with the invoice as reference, without amounts.
- `Umsatzsteuer.csv`: net amount and VAT per tax rate from invoices and credit notes, credit notes negative.
- `Eingangsrechnungen.csv` (if there are any): own number and invoice number, date, supplier with VAT ID and country,
  category, tax case, amounts in the invoice currency and in euros, paid, open, status and due date.

Companies in Germany add the folder `DATEV` for import into DATEV with **DATEV booking batch**. The details come from
the accountant and are kept:

- **Adviser number**, **Client number**, **Chart of accounts** (SKR 03 or SKR 04), **Financial year starts**.
- **Debtors**: **One collective account** for all customers (default 10000) or **One account per customer**. The
  account is then the number under **Account + customer number** plus the digits at the end of the customer number
  (K-1001 → 11001); documents without a customer number go to the number itself. `EXTF_Debitoren.csv` with name,
  address and VAT ID is added.
- Creditors for supplier invoices follow the same choice: **Creditors: collective account** (default 70000) or
  **Creditors: account + supplier number** plus the digits at the end of the supplier number, then with
  `EXTF_Kreditoren.csv` (name, address, VAT ID and bank details).
- **Accounts**: **G/L account length** and different accounts, including separate ones for **Supplier invoices**.
  Empty means the account of the chart of accounts (grey in the field); there is no default for 0% VAT.

`EXTF_Buchungsstapel_….csv` contains one booking per invoice and tax rate, gross to the revenue account (DATEV works
out the VAT): debtor on the debit side, on the credit side for credit notes, cash payments to **Cash**.
Intra-Community supplies and services to businesses in the EU carry the customer’s VAT ID, distance sales (OSS) the
country of destination and the tax rate. A final invoice only books the remainder; the advance payments are in the
batch with their own invoices.

FilMaNH always books allowances and bad debts in the period, to sales deductions or bad debt losses. Payments,
discounts and bank fees are only included with **Also book payments, cash discounts and bank charges**, also for
invoices from earlier periods, with **Bank**, **Cash** or **PayPal** as cash account; otherwise the accountant books
them from the bank statements.

Supplier invoices dated within the period go gross, with the creditor on the credit side, to the account of their
category, the input tax via the BU key (9 for 19%, 8 for 7%); acquisitions, § 13b and import VAT to separate accounts,
for small businesses gross without input tax. Cancelled ones are left out. An allowance always reduces the expense;
payments to suppliers and discounts are only included with **Also book payments, cash discounts and bank charges**.

The batch is not finalised; the accountant does that after checking it. If the period spans two financial years, there
is one file per year. Documents in a currency other than euros appear in the batch with currency, rate and euro
amount; if one lacks the rate, saving stops with a note.

## 15. Settings

**Settings** is in the sidebar below **Shopping list**, on the Mac also in the FilMaNH menu (⌘,).

**General:** **Appearance** (System, Light, Dark), **Colors** (**Colorful** or **Neutral**: symbols and cards without a color of their own), **Language** (as the system, Deutsch,
English, Español, Français, Italiano, Nederlands, Polski; if the system uses none of them, English), **Keep running
when closed**, **Launch at login** (recommended), **Notifications** (print finished, spool will run out, new spool
detected), **Sounds** (print finished, cancelled or printer error) with **Volume**; **Choose file …** sets
your own sound for **Finished** and **Error** (MP3, WAV, AIFF, M4A, FLAC or OGG, 15 seconds max), **Standard** goes back to
the built-in one, ▶ plays it as a preview.

**Printers:** connected printers with model, address and status; **Remove** takes one out. **Search network** finds
more printers, also in another subnet if you like (**also in subnet**); **Use new address** takes over a printer that
is already set up under a new address. Or add one by IP address with name, access code and optionally its **purchase
price**. If the printer is already set up, the button reads **Update**: it takes over a new address and a new access
code, and the assignments stay.
**Print hours so far:** per printer, the value from its display. Total print hours (overview, printer page) are
this value plus the prints recorded since; without a value, only those recorded by FilMaNH.

**Chamber light:** per printer, **Turn off after the print** – never, immediately or after 1, 5, 10 or 30 minutes.
This only applies to a finished print; after a cancel or failure the light stays on. If a new print starts during the
wait or someone switches the light, it stays as it is. **On at print start** turns the light on when each print
begins. Both only while FilMaNH is running and connected to the printer.

**Print plan**: no planned print starts during **Quiet hours** (10 pm to 7 am by default, can be turned off). **Time
to change over** is the break between two prints, 15 minutes by default. See [Print plan](#8-print-plan).

![Printer settings](images/22-einst-drucker.png)

**Costs:** currency, VAT and whether prices are shown **Gross** or **Net**. All amounts on this page are shown and
entered that way; internally FilMaNH calculates net. The VAT applies to electricity, printer purchase, selling
price and new spools; each spool keeps its own rate. Booked prints keep the rate and currency from booking for their electricity. On a new installation, currency and VAT are preset for the
system’s country (USA and Canada 0 %, since sales tax there varies by state or province; for a country FilMaNH
doesn’t know, euro and 0 %; with no country at all, euro and 19 %).

- **Electricity:** **Electricity price** per kWh and the power of each printer. Without your own value FilMaNH uses
  Bambu’s measured average for the model and the print’s material (e.g. A1 mini with PLA 80 W, P2S 200 W) – not the
  maximum power, which the printer only needs briefly while heating up. Without a measured value (e.g. Snapmaker U1), **Power missing** appears next to the printer and in the cost of its prints. Electricity counts the whole duration of a print, pauses included.
- **Printer purchase:** **Purchase price** and **Service life** per printer (default 5,000 print hours); next to them
  is what that comes to **per print hour** (e.g. €799 over 5,000 h = €0.16). This amount times the print time (without pauses) is added to every booked print, older ones too, always with the current purchase price. With **Include in costs** off, the purchase
  counts nowhere.
- **Selling price:** **Hourly rate for your work**, default **Markup** (can be changed per project) and **Failed-print
  surcharge** – for the price calculator in projects, prints and Check print file. The hourly rate only applies to the
  **Labour** time you enter there, never to the print time.

![Costs](images/23-einst-kosten.png)

**Company:** sender, letterhead, numbers and defaults for quotes and invoices, see [Sales](#14-sales).

**Email:** mailbox and senders for sending documents and reminders, see [Email](#email).

**Tracking:** threshold for “almost empty”, learn correction from weighings, humidity in statistics, create Bambu spools with RFID
automatically, keep print files (file and image, or image only), download timelapses and the maximum space print
files and timelapses may use.

![Tracking](images/24-einst-erfassung.png)

- **Download timelapses:** once after the print, as soon as the printer has finished writing it. Photo, playback
  and saving then no longer need the printer.
- **Take print files from the slicer:** when you print from Bambu Studio or OrcaSlicer on this computer, the slicer
  briefly stores the print file and FilMaNH takes it. This way usage is booked even if the printer does not provide
  the file. Nothing to set up.
- **Humidity in statistics:** shows “Humidity and failed prints” in Statistics. FilMaNH always records the
  humidity at print start, even when the switch is off.

**Phone:** pairing with the FilMaNH app for iPhone or Android (the iPhone app is coming soon to the App Store).
**Show QR code** starts pairing: tap **Pair with computer** in the app and scan the code. You can pair as many phones
as you like; each one is listed under **Paired devices** and can be removed there with **Remove**. The connection stays
on your home network and is encrypted. When you pair for the first time, macOS or Windows asks whether FilMaNH may
accept connections: **Allow** (on Windows for private networks). On Windows, the **Windows Firewall** row shows
whether the phone app gets through; if not, **Allow** sets that up.

As long as no phone is paired, **Phone app** appears at the bottom of the sidebar: a click shows what the apps do,
with a QR code to download the Android app. **Hide** removes the hint.

![Phone](images/28-einst-iphone.png)

![Pair phone](images/29-iphone-koppeln.png)

What the apps can do is described in the handbooks for [iPhone](iphone.md) and [Android](android.md).

**Station:** pairing with the FilMaNH Station, a touch display with scale and label printer next to the printers
([image and case](https://github.com/NikolausH76/FilMaNH-Station/blob/main/README.en.md)). Turn on **Allow station**, then choose the computer on the station. Computer and station show the same
six-digit code; if it matches, click **Allow** in the **Pair station** window. Paired stations are listed under
**Paired stations** and can be removed there with **Remove**. The station needs no phone and is allowed independently
of it. On Windows, the **Windows Firewall** row shows whether the station can find the computer; otherwise **Allow**
sets that up. What the station can do is described in the [handbook for the station](station.md).

![Station](images/30-einst-station.png)

![Pair station](images/31-station-koppeln.png)

**Main device:** a FilMaNH Station that works on its own can be the main device. It then connects the printers and
keeps the inventory; this computer only shows it and brings it the print files from Bambu Studio and OrcaSlicer.
**Search for station** finds it on your home network, **Pair** shows a code that you allow on the station. If it is
not found, for example on another network segment, enter its **IP address** (your router shows it) and click **Search**.

A new station without a screen is listed as **new, no display**. **Set up** pairs it without a code and then asks about
transferring the data, see [Station without a display](station.md#without-a-display).

Once a station is paired, its **Network** with **Choose Wi-Fi …**, **Language**, **Country and time zone**, its version
with **Update** and the buttons **Restart** and **Shut down** appear below, also for a station with a display (Station
0.9.5 or later).

- **Transfer …** sends all data of this computer to the station: inventory, prints with their print folders (without
  timelapse videos), photos, filament catalog and access codes. Only once the station confirms the takeover does
  FilMaNH restart, and the station is the main device. This computer can still do everything:
  whatever you change here, the station carries out. You pair phones here or on the station; they connect to the
  station. Live view and notifications then come through the station, and costs and “almost empty” are as set there;
  if the station can’t be reached or has a different version, it says so at the top. If it is newer, **Update** next to it
  leads to the update of FilMaNH on this computer.
- If the station is off, this computer connects to the printers itself after about 15 seconds: you see the current print
  and the live view; nothing else works without the station. Nothing is saved or booked meanwhile; once the station is
  back, everything comes from it again. The computer fetches the access codes for this while both are connected.
- **Bring back …** makes this computer the main device again: all of the station's data comes here, timelapse videos
  included, FilMaNH restarts, and the station works with this computer again, without pairing anew.
- **Bring back and unpair …** does the same, but the station is no longer used afterwards: it is unpaired and records
  nothing.
- If the station is gone, **Continue without the station** carries on with its latest data, which this computer kept a
  copy of every 30 seconds. Photos and timelapses of prints since the transfer stay on the station.

Settings such as language, timelapse or autostart stay with each device; prices and costs move along.

**Data:**

- **Backup:** daily and automatic, the last 14; **Back up now** creates one right away, **Open folder** shows them.
  **Restore …** brings a backup back, and FilMaNH then restarts.
- **Export** of all data as JSON; **Import** replaces the current data, which is kept as a backup.
- If a backup or import lacks documents that have already been issued (because the backup is older, for example),
  FilMaNH lists them under **Issued documents missing**. **Restore anyway** goes back to that state; the numbers of
  the missing documents won’t be assigned again, and the number ranges record the gap.
- **Print history** as CSV with all costs, net and gross; **Data folder** › **Open** shows the app’s folder.
- Backup and export contain the database: spools, bookings, prints and settings – not photos, print files, 3D views,
  timelapses and source files. Those are in the data folder (`drucke`, `fotos`, `modelle`); copy it along when moving
  to another computer.
- The backups are in the data folder as well, on the same disk. **Second folder** › **Choose folder …** also copies
  every backup to a second place – another drive, a USB stick or a cloud folder; the last 14 versions are kept there
  too. If the folder can’t be reached, FilMaNH tells you and copies the missing backups later. Versions that exist
  only there appear in the list as well and can be restored – after a reinstall, for example.
- If a station is the main device, **Backup** shows its backups on the SD card and on a plugged-in USB stick. **Back
  up now** and **Restore …** act there, and the station restarts to restore; **Import** also replaces its data.
  **Copies on this computer** are this computer's daily backups of the station's data.
- **Spoolman** connects FilMaNH to a Spoolman server for good: enter the address, **Check** shows what will be added
  in which direction, **Connect** backs up and syncs. From then on the main device syncs every minute, or right away
  with **Sync now**:
  - New spools go to the other side, with filament and manufacturer. In Spoolman the FilMaNH number is in the field
    **FilMaNH**.
  - Consumption goes both ways: prints from FilMaNH to Spoolman, and what other printers or programs deduct in Spoolman
    to FilMaNH (shown as **From Spoolman** in the spool’s history).
  - Location, lot, note, used up and NFC stickers are synced too. If both sides change at the same time, FilMaNH wins.
  - If you delete a spool in FilMaNH, it also disappears from Spoolman, provided FilMaNH created it there and none of
    it has been used there since. Otherwise it stays there. Spools deleted in Spoolman stay in FilMaNH.
  - Spools with a diameter other than 1.75 mm stay in Spoolman.
  - **Disconnect** stops syncing; whatever happens until you connect again is caught up then.
- **Import from Spoolman** reads spools from a Spoolman server (enter the address, **Check**) or a Spoolman export
  file (**File …**). First it shows what was found, then a second click imports the new spools. Archived spools and
  spools with a diameter other than 1.75 mm are left out; importing again creates no duplicates.

![Data](images/25-einst-daten.png)

**About FilMaNH:** version, filament catalog with its date (**Update** loads the latest), updates, **Diagnostics ›
Copy** (for support, without serial numbers, addresses and codes), licenses.
**GitHub › Open** takes you to the project page; **Recommend › Copy link** puts its link on the clipboard – to share wherever you like. **Support FilMaNH › Open** takes you to the Ko-fi page: FilMaNH stays free, and anyone who likes can buy a coffee.

![About FilMaNH](images/26-einst-ueber.png)

**Updates:** With **Check for updates automatically** (on by default) FilMaNH checks for a new version every hour;
**Check for updates** checks right away. If there is one, **Update …** appears in the sidebar and **New in …** shows
what changes. **Download updates in the background** (on by default) fetches it ahead of time: it is then installed the
next time FilMaNH starts, or right away with **Install version …**. With the switch off, FilMaNH downloads and installs
only when you click. Every update is checked for authenticity first.
The filament catalog also refreshes itself once it is a week old.

**Help:** this handbook in the app’s language, plus the handbooks of the phone apps, with search across all chapters.
**F1** opens it from anywhere. Under **Tour**, **Whole tour** starts the tour from the beginning and a chapter next to
it starts in the middle; **Start tour** in the command palette does the same.

## 16. Running in the background

Closing the window doesn’t quit FilMaNH – prints keep being tracked (Settings › General › **Keep running when
closed**, on by default).

- **macOS:** icon at the top right of the menu bar. During a print it shows a spool in the colour of the filament
  being printed, with the progress next to it; when several printers print, there is one spool per printer and the
  percentages in the same order. Quit completely with ⌘Q or **Quit** in the icon’s menu.
- **Windows:** icon at the bottom right in the notification area, during a print in the colour of the filament (one
  spool per printer); the tooltip lists all printers with progress. Windows 11 first puts new icons under the **^**
  arrow; you can drag it from there onto the taskbar. Quit completely with **Quit** in the icon’s menu (right-click).

With **Launch at login** (Settings › General) FilMaNH starts in the background right after you log in.

## 17. Keyboard and scanner

![Commands](images/27-befehle.png)

- **⌘K** (Mac) or **Ctrl+K** (Windows): search spools, printers, prints, models, customers, items, orders, recurring
  invoices, documents and commands, e.g. **New order**, **Dunning run** or **Tax**.
- In **Customers**, **Items**, **Orders**, **Quotes** and **Invoices**: **⌘F** or **Ctrl+F** searches, **⌘N** or
  **Ctrl+N** adds, arrow keys select, Enter opens, a right-click shows the context menu. In **Expenses**, **⌘N** or
  **Ctrl+N** adds a supplier invoice.
- **F1**: [help](#15-settings).
- **⌘[** or **⌘←** (Mac) or **Alt+←** (Windows), the back button of the mouse or the arrow before the page title: one
  step back along the way you came; **⌘]** or **Alt+→** or the forward button of the mouse goes forward again.
- Drop a `.gcode.3mf` onto the window: check print file. Drop images onto a print or project: add them as photos.
  Drop files onto a model: attach them as source files.
- A barcode scanner reading the QR code of a FilMaNH label opens that spool directly.
- The QR code on an item’s label and its EAN open the [item](#stock-and-storage-place).
- Scanning the EAN of a spool or its box opens **New spool** – for a known EAN with the filament already selected.

## 18. Data and privacy

- All data stays on your computer, including print files, photos and timelapses, in the app’s data folder
  (Settings › Data › **Data folder** › **Open**).
- With **Take print files from the slicer**, FilMaNH reads the print files Bambu Studio and OrcaSlicer store while
  printing on this computer – nothing else.
- No account, no cloud. FilMaNH reads from the printers. It only switches the chamber light, when you click or as you
  set it, and on some printers the camera for **Live**. On a printer's storage it only deletes files you select under
  **Storage** and confirm. Access codes and mail passwords are stored in the system keychain.
- The camera image (**Live**) only comes on a click, directly from the printer into the window, and is not saved.
- As long as a phone is paired or the pairing QR code is open, FilMaNH accepts encrypted connections on your local
  network (port 47474, or one of the next nine if it is in use); only paired phones get any data. Once no phone is
  paired any more, the service stops after a few minutes. Nothing goes to the internet.
- While **Allow station** is on, this service also runs for stations, and FilMaNH answers a station’s search on your
  local network (UDP, port 47474). Only paired stations get any data.
- If a station is the main device, the data including access codes go to it over the paired, encrypted connection,
  and this computer fetches its inventory every 30 seconds. It also fetches the access codes and stores them in its own
  keychain.
- FilMaNH only goes online to check for updates, to update the catalog, for a Spoolman import if
  you start one, for the Spoolman connection if you set one up (only to the address you entered),
  for email if you set up a mailbox (only to your mail provider), for a customer’s VAT ID when you click **Check** (it and your own go to the EU service VIES), and for a shop link when
  you paste one or scan it with your phone (then FilMaNH fetches exactly that page – never an address on your own
  network).

The full privacy statement for the program and the apps: [DATENSCHUTZ.md](../DATENSCHUTZ.md) (German and English).

## 19. FAQ

**The printer isn’t found.** Is it switched on and on the same network? If it is on a different subnet, enter the
subnet (“also in subnet”) or the IP address under Settings › Printers. If a printer from that subnet is already set
up, FilMaNH searches there automatically.

**A printer shows “connecting …” although it is switched on.** Printers accept only a few direct connections from the
network at the same time. These include Bambu Studio or OrcaSlicer (when they are connected directly to the printer),
Home Assistant and similar programs – but not the Bambu Handy app, which goes through Bambu’s cloud. FilMaNH keeps
trying by itself and catches up on the print once it is connected again; the print itself is not affected. If it stays
that way, close another connected program or update the printer’s firmware.

**“macOS denies FilMaNH access to the local network”.** System Settings › Privacy & Security › **Local Network**: turn
on FilMaNH (the **Open System Settings** button on the overview and when adding a printer takes you there), then
restart FilMaNH. If it is already on, switch it off and on once.

**The printer got a new IP address.** If a printer is unreachable for a few minutes, FilMaNH looks for it on the
network itself and connects to the new address. If that doesn’t work: under Settings › Printers **Search network** and
**Use new address**, or enter the new IP address and **Update** – name, assignments and history are kept.

**“Wrong access code”.** The code on the printer has changed (e.g. after a reset). Under Settings › Printers enter
the IP address and the new code and click **Update** – assignments and history are kept.

**Do I have to switch on LAN-only mode or developer mode on the printer?** No. Only the video under **Live** needs **LAN
Mode Liveview** on (see [Printers](#6-printers)). Anycubic, Flashforge and the Elegoo Centauri Carbon 2 need LAN mode
(see [Other printers](#other-printers-experimental)).

**Live shows no image.** “Video over LAN is off on the printer”: switch on **LAN Mode Liveview** at the printer.
“Camera busy”: close other live views, e.g. in Bambu Studio. If there is a firewall between computer and printer,
ports 322 and 6000 must be open.

**The stock is off.** Weigh the spool. Over time FilMaNH learns from your weighings and calculates more precisely.

**The costs say “Price missing”.** A spool of the print has no price. Enter it under Spool › Edit; FilMaNH then
recalculates the costs of prints already deducted.

**My computer was off or asleep during a print.** FilMaNH catches up on the print when it wakes up or starts next and
deducts it – even if the printer has been switched off in the meantime.

**How do I get a photo of the finished part?** Switch on the timelapse in Bambu Studio when sending the print – it
is set for each print (**Print plate › Timelapse**).
If the printer records with its camera, you get the photo even without a timelapse. Otherwise add your own photos in
the print details.

**Something doesn’t work.** On GitHub, fill in the form **Fehler melden / Report a bug** under
[Issues](https://github.com/NikolausH76/FilMaNH/issues/new/choose). The diagnostics help: in the app under Settings ›
About FilMaNH › **Diagnostics** › **Copy**, then paste them into the form – without serial numbers, addresses and
codes. Best done right after it happened: the diagnostics show what the printers last reported and what FilMaNH made of it
(print added, ended, deducted), plus the end of the error log. These don’t contain serial numbers, addresses or print
names either. If the station is the main device, its part comes from there. The logs themselves are `ablauf.log` and
`fehlerprotokoll.log` in the data folder.

---

© 2026 N. Hass. FilMaNH is an independent project and not affiliated with any printer manufacturer.
