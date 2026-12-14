# FilMaNH – User guide

*[Deutsch](../handbuch/README.md) · English · [iPhone app](iphone.md) · [Android app](android.md) · [Station](station.md)*

FilMaNH keeps track of your filament spools and deducts what every print uses, automatically. It runs locally on
your computer and reads from the printers on your network (Bambu Lab, Snapmaker U1, experimentally also Klipper, Creality and Prusa); on a printer it only deletes files you
confirm.

1. [Installation](#1-installation)
2. [First setup](#2-first-setup)
3. [How FilMaNH works](#3-how-filmanh-works)
4. [Overview](#4-overview)
5. [Spools](#5-spools)
6. [Printers](#6-printers)
7. [Check print file](#7-check-print-file)
8. [History](#8-history)
9. [Projects](#9-projects)
10. [Models](#10-models)
11. [Statistics](#11-statistics)
12. [Shopping list](#12-shopping-list)
13. [Sales](#13-sales)
14. [Settings](#14-settings)
15. [Running in the background](#15-running-in-the-background)
16. [Keyboard and scanner](#16-keyboard-and-scanner)
17. [Data and privacy](#17-data-and-privacy)
18. [FAQ](#18-faq)

---

## 1. Installation

Download from [Releases](https://github.com/NikolausH76/FilMaNH/releases/latest).

**macOS** (Apple Silicon and Intel): open `FilMaNH_…_universal.dmg` and drag FilMaNH into “Applications”. The app
is notarized by Apple; on first launch just confirm that you want to open an app downloaded from the internet. Don’t
run it directly from the DMG – updates can’t be installed there. If FilMaNH does run from the DMG, the overview offers
**Move to Applications**.

**Windows 10/11** (64-bit): run `FilMaNH_…_x64-setup.exe`. If you see “Windows protected your PC”:
**More info › Run anyway**. No administrator rights needed.

Your computer and printers need to be on the same network. Nothing has to be changed on the printer. FilMaNH
connects to the printer's ports 8883 (status) and 990 (print files), and for the camera image to 322 (video) or 6000
(still images) – if there is a firewall in between, they must be open.

## 2. First setup

On first launch FilMaNH welcomes you and offers a **tour**. It accompanies the setup and then shows step by step what
to enter where – printer, costs and VAT, business, your first spools – and every area of the app. The part being shown
gets a frame, with a voice-over in German and English (the speaker turns it off). **Continue** or → goes to the next
step, **Back** or ← to the previous one, Esc ends the tour. If you already use FilMaNH, it is offered once after the
update.

Then FilMaNH searches your network for printers and asks for each one whether to add it.

![Printer found](images/02-setup-suche.png)

- **Access code:** If Bambu Studio is set up on the computer, FilMaNH takes the code from there. Otherwise you find
  it on the printer under **Settings › WLAN**.
- **Password** (Prusa): on the printer under **Settings › Network › PrusaLink**, see [Other
  printers](#other-printers-experimental).
- **Purchase price** (optional): for the machine costs, see [Settings](#14-settings).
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
  - Almost empty spools; **Show** opens them in the spool list.

## 5. Spools

![Spools](images/05-spulen.png)

Filter by state (Full, Opened, Almost empty, Empty, Archive), material, brand and location; search; view as **Grid**
or **List**. Full means nothing has been printed from the spool yet. **Print labels** (icon at the top) prints labels for all spools shown.
**Missing labels** appears as soon as new spools have no label yet (including spools created on a phone) and prints
exactly those.

The **sort order** (number, fill level in either direction, name, brand, material, last used, newest first) is
remembered. Click a spool to show it to the right of the list; filters, search and scroll position stay as they
are.

### New spool

![New spool](images/04-neue-spule.png)

Type brand, material or colour into the search field, e.g. “sunlu petg white”. Filaments you already have are listed
first under **Existing**, below them the **Catalog** with more than 7,000 filaments; picking one fills in colour, net
weight and empty spool weight. Optionally add the price (gross or net), location and **Quantity**: 3 creates three
spools, each with its own number. If a filament is not in the catalog: **Without catalog** and enter it yourself.
Your own filament presets from Bambu Studio are in the catalog too.

**Number:** leave it empty and the spool gets the next never-used number. For your own storage system, enter it
yourself – also the number of an empty (archived) spool, whose old label goes with it. The number of a spool in stock
is taken. With several spools, the first gets the number you entered, the others the next free ones.

Under **More details**: net weight, **Remaining now** (for a spool that is already in use; empty means full), empty
spool, VAT, purchase date, shop, batch and EAN.

With a scale connected, the scale button next to **Remaining now** and **Empty spool** takes the weight; for
**Remaining now** FilMaNH subtracts the empty spool weight.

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
Correct remaining, Change location, Another spool like this, Add photo (or change and remove it), Archive (or **Unarchive**) and Delete. A **photo** applies to all spools of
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
temperature** (from the filament catalog, where known), **Location**, **Purchase date**, **Price** and **Net weight** in
an extra line; the label then gets slightly smaller, and a line that is too long is shortened. FilMaNH remembers your
choice.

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

### Moisture

PETG, PCTG and PET show a notice after 30 days open, TPU and TPE after 14 days, PA, PPA, PC, PVA and BVOH after
7 days. The time counts from opening or the last drying. A spool in an AMS below 20 % humidity gets no notice.
**Dried** (on the notice or in the spool) resets the time.

## 6. Printers

![Printer](images/10-drucker.png)

The sidebar lists all printers, with progress while printing; click one to open its page.

The current print in 3D in the colours of the assigned spools – the part already printed solid, the rest
see-through – plus progress, layer, remaining time and when it will be done. Below, the filaments of the print with
the spool in each slot (number as on the label); click one to reassign, and the model changes colour right away. **adjusted** means: this printer usually takes longer or shorter than it shows, and FilMaNH takes
that into account. This only happens after three prints and only if it is measurably more accurate.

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

![Live](images/10c-live.png)

**Live** at the top right shows the camera image while the page is open; if it stalls, the top left shows how old it is.
On the Overview, **Live** on the printer card opens the page with the image right away. X1, H2D, H2S, H2C and P2S
deliver video, A1, A1 mini, P1P and P1S still images. For video, **LAN Mode Liveview** must be on at the printer
(printer settings; often off by default). If it is off, the printer page says so and the Overview shows no **Live**.
If the image stops, **Try again** reconnects. FilMaNH only watches and changes nothing on the printer.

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
a chamber light. The chamber light is the only thing FilMaNH switches on the printer.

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

FilMaNH also reads Klipper printers, Creality and Prusa. These connections are built from the sources of open projects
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

For all three, **Storage** shows the print files and deletes them on request, never during a print. What ran while
FilMaNH was off is caught up from the printer’s print history for Klipper and Creality; PrusaLink keeps none.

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

Find out before printing whether the filament is enough: in Bambu Studio export the sliced plate as `.gcode.3mf`
and drop it onto the FilMaNH window or choose it via **Check print file**. FilMaNH shows for each filament which
spools are enough and estimates the cost (material, electricity, machine). If no single spool is enough but two
identical ones are, it shows **enough together** with both numbers. If the filament is abrasive and the nozzle is
stainless steel or brass, a warning is shown. **Selling price** (expand) calculates a price from the costs, as in
[projects](#9-projects). If the file contains several plates, choose the plate at the top.

## 8. History

![History](images/14-verlauf.png)

Every print with image, printer, time, duration, consumption and cost; if there is a photo of the finished part,
it replaces the preview. Click the image to see the print in 3D. Filter by period, result (Finished, Cancelled,
Running or open, Not deducted), printer and material; search; gross or net. **CSV** exports the list.
Page through at the bottom, **10**, **25** or **50 per page**.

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
- **Open in Bambu Studio** opens the kept print file. If the model comes from MakerWorld, **MakerWorld** leads there.
- **Project:** assign the print to a [project](#9-projects) or create one with **New project …**; closed projects are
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

## 9. Projects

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
  (leave it unticked e.g. for shipping).
- **Photos:** the project’s own photos and those of its prints, with a link to the print. **Add photo …** or drag
  images into the window; a click opens the large view.
- **CSV** exports the prints, **Print …** an overview as an A4 page with purchased parts, total and selling price (also as PDF in the
  print dialog).
- **Close** marks the project as closed, **Reopen** undoes that. **Delete project** deletes only the project and its
  photos; the prints stay.

## 10. Models

![Models](images/17-modelle.png)

All prints grouped by model, with count, cost and cancellations; search by name.

![Model](images/18-modell.png)

Cost, material, success rate and all prints of the model.

- **Source files:** **Attach file …** (or drag files into the window) takes project 3MF, STL, STEP and OBJ; FilMaNH
  keeps a copy in the data folder and suggests the files recently opened in Bambu Studio to **Attach**. **3D** shows
  the real model for STL and 3MF, **Open** opens the file with the program the system uses for it.
- **…** menu: **Rename** and **Merge with another model** (e.g. for two versions of the same model). **Detach** on a
  print removes it from this model.

## 11. Statistics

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

## 12. Shopping list

![Shopping list](images/20-einkauf.png)

Set a **Minimum stock** in spools for a filament (under Spool › Edit or here under **Almost empty, no minimum
stock**). When the stock falls below it, the filament is listed under **Reorder** with shop and last price; almost
empty spools don’t count. **Purchased** creates the new spool with the data of the last purchase. **Copy list**
copies the shopping list. Stars show your rating of the filament.

**Running out soon** lists filaments that, at the usage of the last 90 days, will be used up in less than 4 weeks –
even without a minimum stock. Each filament shows roughly how long the stock will last.

**Almost empty, no minimum stock** lists almost empty spools whose filament has no minimum stock; you can enter one
right there.

## 13. Sales

Quotes, order confirmations, delivery notes, invoices and credit notes with your own letterhead, for businesses in
Germany and Austria. Every invoice is also an e-invoice (ZUGFeRD, profile EN 16931): a PDF/A with embedded invoice
data that people can read and accounting software can import. FilMaNH creates the documents; bookkeeping and tax
returns stay with you.

**Sales** appears in the sidebar as soon as a name is entered under Settings › **Company**. If a station is the main
device, customers and documents are kept there; this computer shows and edits them as usual.
Viewing invoices and recording payments also works in the phone apps and on the station.

### Company

![Company](images/32-einst-firma.png)

Settings › **Company:** name, **Owner or managing director**, address (Germany or Austria), **Commercial register**
and **Contact**. Under **Tax**, **Small business** or **With VAT**, plus **Tax number** and **VAT ID** (Austria:
**VAT ID (UID)**). **Bank** with IBAN and BIC is on every invoice, next to a GiroCode that banking apps can scan.
**PayPal** (email address or paypal.me link) appears on invoices and reminders as a further way to pay, or as the only
one without a bank account.

- **Letterhead:** **Logo** (PNG, JPG or SVG) and **Color** for name, title and lines; **Black** resets it.
- **Design:** **Design letterhead …** opens the designer ([Letterhead designer](#letterhead-designer)).
- **Numbers:** the next number per document type; **Change …** sets the format: a template such as RE-2026-0001 or
  RE-2612-001, or your own text with **Year**, **Year, two digits**, **Month** and **Sequential number**, plus
  **Digits**, **Restarts** (**Every year**, **Every month** or **Never**) and **Next number**. If you wrote documents
  with another program before, enter the next free number there. **Changes** lists when the format or the next number
  was changed – the record behind a jump in the numbers.
- **Defaults:** **Language of documents**, **Payment term**, **Early payment discount** for new invoices (rate and
  period in days), **Quotes valid** in days, **Reminder deadline** and **Reminder fee** (from the second reminder).
- **Gross prices for consumers:** new documents for private customers start with prices including VAT.
- **Default notice for consumers** (Germany only): invoices to private customers carry the notice under § 286 (3) BGB.
  This puts private customers in default 30 days after the due date even without a reminder.

On the right is a sample invoice with the current details.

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
- **Layers** (left): what is at the top lies in front; drag to change the order. Elements below **Document content** lie
  behind text and items. The eye hides, the lock locks.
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
for the following pages, otherwise **Same as page 1** or a separate one. FilMaNH takes PDFs over as an image at 300 dpi
so the e-invoice stays valid.

**Logo:** **Replace …** on the logo also changes it in the company details. An SVG stays a vector graphic. Without a
logo, the company name takes its place.

### Customers

![Customers](images/34-kunden.png)

**Customers** lists businesses and private customers with number, town, **Last document**, **Revenue** and amount
outstanding, in red for overdue invoices; **Businesses**, **Private** and **Archive** narrow the list. Clicking a
column header sorts, clicking again reverses the order. The search field (⌘F or Ctrl+F) finds customers by any detail,
including customer number, email and VAT ID; arrow keys select, Enter opens for editing.

**+** (⌘N or Ctrl+N) adds a customer: **Business or authority** or **Private**, name, **Contact person**, address,
email, **VAT ID**, for German public authorities the **Leitweg ID**, **Language of documents** and **Payment term**.
FilMaNH assigns the **Customer no.** if you leave it empty. Email, VAT ID, postcode and Leitweg ID are checked when
you leave the field; if a customer with the same name, email or VAT ID already exists, a note appears below.

**Check** next to the VAT ID asks the EU (VIES) whether the number is valid – only when you click; the number and, if
entered, your own VAT ID are sent to the EU. The result is shown with its date at the customer; the tooltip shows name
and address from the register and, with your own VAT ID, the **Confirmation number** as proof. If the number changes,
the check no longer applies.

**More** (…) at the top: **Import …** reads customers from a CSV file (from Lexware Office, sevdesk or Excel, for
example) or a vCard from your address book. FilMaNH detects separator and character set and assigns the columns by
their headings; **Columns** lets you change that. The **Preview** shows what will be imported and marks customers that
**already exist** (same name, email or VAT ID) – they are left out unless you include them explicitly. **Export as
CSV …** and **Export as vCard …** save the customers shown.

On the right are the details, **Quote** and **Invoice** for this customer and all their documents. Right-clicking a
customer offers **New quote**, **New invoice**, **Edit …**, **Write email**, **Merge …**, **Archive** and
**Delete …**. **Merge …** cleans up customers entered twice: documents and projects move to the chosen customer,
missing details are filled in there, and the duplicate is deleted. Customers with documents can only be archived or
merged, not deleted.

In a project, the **Customer** field suggests your customers. **Quote** and **Invoice** at the top of the project
create a draft with the project’s selling price; **Documents** lists all documents of the project.

### Quotes and invoices

![Invoices](images/35-rechnungen.png)

**Quotes** shows quotes, order confirmations and delivery notes, **Invoices** shows invoices and credit notes, each
with totals, filter and year. Columns sort as for customers; the search also finds amounts and customer numbers, and
below the list are the count, total and amount outstanding of the documents shown. Right-clicking a document offers
**Open**, **Save PDF …**, **Send by email …**, **Record payment …**, **Send reminder …**, **Copy as draft**, for drafts
**Delete draft** and for issued documents **Cancel**. An invoice that has been reminded shows the last reminder level
next to its status; **To remind** shows overdue invoices whose last reminder deadline has passed. **+** (⌘N or
Ctrl+N) starts a new document.

A new document is a **Draft** and is saved as you type; on the right is a preview of the PDF.

![New invoice](images/36-rechnung.png)

- **Customer:** typing searches by name, number, town or email; with nothing typed, the most recently used customers
  come first, and a new name can be added as a customer right away. **Without customer record** enters the address in
  this document only; **Change for this document** changes it for this document only.
- **Date:** invoices and credit notes carry the date they are issued; an older draft moves to today, the payment term
  with it. Quotes, order confirmations and delivery notes can be dated freely. **Date of supply** as a **Day** or
  **Period**, for quotes **Valid** in days.
- **Payment** (invoice): **Not yet paid** with **Payable** in days and, if needed, an **Early payment discount** with
  rate and period; the invoice states the date and the reduced amount. Already paid, for example when selling in
  person: **Received in cash**, **Received by card**, **Received online, e.g. PayPal** or **Received by bank
  transfer** – the invoice then confirms receipt instead of stating a payment term, and it is paid as soon as it is
  issued.
- **Default notice** (invoice to a private customer in Germany): the notice under § 286 (3) BGB, preset from the
  company details and switchable off here for this invoice.
- **Subject**, the customer’s **Order number**, **Tax** (with VAT, small business, intra-Community supply, reverse
  charge, export or **Service outside the EU, not subject to VAT**, such as design work for a company in Switzerland –
  the matching note goes on the document), **Language** and **Project**.
- **Prices:** **Net** or **Gross**. With Gross you enter prices including VAT; the amount stays exact to the cent, and
  the document shows the net amount and the VAT included below it. Switching converts the prices.
- **Items** with **Quantity**, **Unit**, **Unit price (net)** (or **Unit price (gross)**) and, if needed, their own tax rate; **Discount** on
  everything; under **Texts**, **Introduction** and **Closing**. While you type a name, FilMaNH suggests items from
  earlier documents with unit and price; ↓ and Enter take one over. Enter in the price of the last item starts a new
  one. **More** (…) next to an item, or a right-click: **Move up**, **Move down**, **Duplicate**, **Insert item
  below** and **Remove item**; **Undo** brings a removed item back.

**Before issuing** lists what is still missing, e.g. the customer’s VAT ID for a supply within the EU. A small-amount
invoice up to €250 gross (Austria €400) needs no recipient; without one it carries no e-invoice data. **Issue** shows
the number, recipient, date, amount and payment for a final check, then assigns the number and locks the document:
after that it can be neither changed nor deleted. A wrong invoice is corrected with a **Credit note**; if it covers
the whole amount, the invoice is marked **Cancelled** (see [Cancelling](#cancelling)).

An issued document:

- **PDF** saves the PDF.
- **Email** opens a new message to the customer in your mail program, with text in the document’s language and the
  PDF attached (for public authorities also the XRechnung), and marks the document as sent. You send it yourself. If
  the mail program can’t take an attachment, an empty message opens along with the folder containing the file.
- **Paid …** records a payment with date and amount, partial payments too; within the discount period, **With
  discount: …** suggests the reduced amount. If it arrives by the deadline, the invoice is paid. If something is still
  open after the payment term, the invoice is marked **Overdue**; a quote past its validity is marked **Expired**.
- **Send reminder …** appears as soon as an invoice is overdue (see [Payment reminders](#payment-reminders)).
- Under **More** (…): from a quote **Create order confirmation**, **Create delivery note** or **Create invoice**, from
  an invoice **Create credit note**; also **Copy as draft**, **Save XRechnung …**, for quotes **Accepted**,
  **Declined** and **Open again**, **Mark as sent**, **Send reminder …** and, last, **Cancel**.
- **History:** when the document was issued, sent, paid, reminded or cancelled, and which follow-up documents came
  from it. It cannot be changed.
- **Note:** only for you, not on the document.
- **Keep until:** the end of the statutory retention period – in Germany 8 years for invoices and credit notes, 6 years
  for quotes and order confirmations, in Austria 7 years, each from the end of the year. Issued documents can’t be
  deleted anyway.

### Cancelling

Issued documents are never deleted, and their numbers stay gap-free. **Cancel** under **More** (…) or on a right-click:

- **Invoice:** **Cancel …** shows the credit note number, customer and amount; **Reason** is optional and is printed on
  the credit note. **Cancel invoice** immediately issues a credit note for the whole amount that refers to the
  invoice; the invoice is then marked **Cancelled**. Anything already paid appears on the credit note as a refund, and
  **Refunded …** records the repayment. If the invoice already has a credit note for part of it, record the rest as a
  **Credit note** as well. Together, the credit notes must not exceed the invoice amount.
- **Quote, order confirmation, delivery note:** marked **Cancelled** afterwards. **Undo** in the message restores the
  previous status, **Open again** under **More** sets the document to open.

### Payment reminders

![Send reminder](images/37-mahnen.png)

**Send reminder …** shows the details on the left and the letter on the right, as it will print:

- **Level:** **Payment reminder**, **First reminder**, **Second reminder** or **Final reminder**; the next one is
  suggested. Introduction and closing change with it as long as you haven’t edited them.
- **Payable by:** the new deadline, suggested from the **Reminder deadline** under **Settings › Company**.
- **Reminder fee:** from the second reminder, the default from the company details. Fees and the flat-rate
  compensation are only possible once the customer is in default; the first reminder, which only puts the customer in
  default, must not cost anything.
- **Default interest** at the statutory rate: in Germany 9 percentage points above the base rate between businesses,
  5 for consumers (§ 288 BGB); in Austria 9.2 points above the base rate of 1 January or 1 July of the half-year
  between businesses (§ 456 UGB), 4% for consumers. FilMaNH calculates per period, with every change of the base rate
  and after every part payment; credit notes reduce the amount from the start. Suggested start: in Germany 30 days
  after the due date (between businesses only), in Austria the day after the due date; after a reminder, the day after
  its deadline if that is earlier. For consumers in Germany only after a reminder. **from** can be changed. If a new base rate
  is missing, the dialog says so; an update of FilMaNH brings it.
- **Flat-rate compensation €40.00:** between businesses only; the reminder fee is offset against it (§ 288 (5) BGB,
  § 458 UGB).

If the customer has other overdue invoices, they are listed under **Other overdue invoices**. Ticked, they go into the
same letter (a combined reminder): each with its own interest from its statutory start and, between businesses, its
own flat-rate compensation; the reminder fee is charged once. Every invoice records the reminder in its history.

Below are the invoice amount, anything already paid, interest, fees and **Amount due**; the letter adds a GiroCode.
**Create** files the reminder so it can no longer be changed. It then appears under **Reminders** in the document,
with PDF and email; once attached in the mail program, it counts as sent. A reminder is a letter, not an invoice: no
VAT and no e-invoice.

### Revenue

![Revenue](images/38-umsatz.png)

**Revenue** in the sidebar shows per **Year** the **Net revenue** from issued invoices less credit notes, the **VAT**
(small businesses: progress towards the **Small business threshold**), **Received** by payment date and **Open** with
the overdue part. Below are the revenue per month as a chart and table, and **Per customer** with **Share** and the
amount outstanding; clicking a customer opens it.

### For the accountant

**For the accountant …** (button at the top of **Invoices**): **Last quarter**, this or last year, or a period with
**From** and **To**. **Save …** writes a ZIP file with all issued documents of the period as PDFs, in folders by
document type, the reminders in the folder `Mahnungen` and two lists (column names in German):

- `Belege.csv`: type, number, date, period of supply, due date, customer with number, country and VAT ID, tax case,
  reference (e.g. the invoice of a credit note), amounts, paid, status, file and checksum. Reminders are listed there
  with the invoice as reference, without amounts.
- `Umsatzsteuer.csv`: net amount and VAT per tax rate from invoices and credit notes, credit notes negative.

Companies in Germany add the folder `DATEV` for import into DATEV with **DATEV booking batch**. The details come from
the tax office and are kept:

- **Adviser number**, **Client number**, **Chart of accounts** (SKR 03 or SKR 04), **Financial year starts**.
- **Debtors**: **One collective account** for all customers (default 10000) or **One account per customer**. The
  account is then the number under **Account + customer number** plus the digits at the end of the customer number
  (K-1001 → 11001); documents without a customer number go to the number itself. `EXTF_Debitoren.csv` with name,
  address and VAT ID is added.
- **Accounts**: **G/L account length** and different accounts. Empty means the account of the chart of accounts (grey
  in the field); there is no default for 0% VAT.

`EXTF_Buchungsstapel_….csv` contains one booking per invoice and tax rate, gross to the revenue account (DATEV works out
the VAT): debtor on the debit side, on the credit side for credit notes, cash payments to **Cash**. Intra-Community
supplies and services to businesses in the EU carry the customer's VAT ID. Payments are not included; the tax office
books them from the bank statements. The batch is not finalised; the tax office does that after checking it. If the
period spans two financial years, there is one file per year. Documents in a currency other than euros cannot be
transferred.

## 14. Settings

**Settings** is in the sidebar below **Shopping list**, on the Mac also in the FilMaNH menu (⌘,).

**General:** **Appearance** (System, Light, Dark), **Language** (as the system, Deutsch,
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

**Company:** sender, letterhead, numbers and defaults for quotes and invoices, see [Sales](#13-sales).

**Tracking:** threshold for “almost empty”, learn correction from weighings, humidity in statistics, create Bambu spools with RFID
automatically, keep print files (file and image, or image only), download timelapses and the maximum space print
files and timelapses may use.

![Tracking](images/24-einst-erfassung.png)

- **Download timelapses:** once after the print, as soon as the printer has finished writing it. Photo, playback
  and saving then no longer need the printer.
- **Take print files from Bambu Studio:** when you print from Bambu Studio on this computer, Bambu Studio briefly
  stores the print file and FilMaNH takes it. This way usage is booked even if the printer does not provide the
  file. Nothing to set up.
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
keeps the inventory; this computer only shows it and brings it the print files from Bambu Studio. **Search for
station** finds it on your home network, **Pair** shows a code that you allow on the station.

- **Transfer …** sends all data of this computer to the station: inventory, prints with their print folders (without
  timelapse videos), photos, filament catalog and access codes. Only once the station confirms the takeover does
  FilMaNH restart and show **FilMaNH Station is the main device.** at the top. This computer can still do everything:
  whatever you change here, the station carries out. You pair phones here or on the station; they connect to the
  station. Live view and notifications then come through the station, and costs and “almost empty” are as set there;
  if the station can’t be reached or has a different version, it says so at the top.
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
  - Deleted spools stay on the other side. Spools with a diameter other than 1.75 mm stay in Spoolman.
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
what changes; **Install version …** downloads, verifies, installs and restarts. Nothing is installed without your
click.

**Help:** this handbook in the app’s language, plus the handbooks of the phone apps, with search across all chapters.
**F1** opens it from anywhere. Under **Tour**, **Whole tour** starts the tour from the beginning and a chapter next to
it starts in the middle; **Start tour** in the command palette does the same.

## 15. Running in the background

Closing the window doesn’t quit FilMaNH – prints keep being tracked (Settings › General › **Keep running when
closed**, on by default).

- **macOS:** icon at the top right of the menu bar. During a print it shows a spool in the colour of the filament
  being printed, with the progress next to it; when several printers print, there is one spool per printer and the
  percentages in the same order. Quit completely with ⌘Q or **Quit** in the icon’s menu.
- **Windows:** icon at the bottom right in the notification area, during a print in the colour of the filament (one
  spool per printer); the tooltip lists all printers with progress. Windows 11 first puts new icons under the **^**
  arrow; you can drag it from there onto the taskbar. Quit completely with **Quit** in the icon’s menu (right-click).

With **Launch at login** (Settings › General) FilMaNH starts in the background right after you log in.

## 16. Keyboard and scanner

![Commands](images/27-befehle.png)

- **⌘K** (Mac) or **Ctrl+K** (Windows): search spools, printers, prints, models, customers, documents and commands.
- In **Customers**, **Quotes** and **Invoices**: **⌘F** or **Ctrl+F** searches, **⌘N** or **Ctrl+N** adds, arrow keys
  select, Enter opens, a right-click shows the context menu.
- **F1**: [help](#14-settings).
- **⌘[** or **⌘←** (Mac) or **Alt+←** (Windows), the back button of the mouse or the arrow before the page title: one
  step back along the way you came; **⌘]** or **Alt+→** or the forward button of the mouse goes forward again.
- Drop a `.gcode.3mf` onto the window: check print file. Drop images onto a print or project: add them as photos.
  Drop files onto a model: attach them as source files.
- A barcode scanner reading the QR code of a FilMaNH label opens that spool directly.
- Scanning the EAN of a spool or its box opens **New spool** – for a known EAN with the filament already selected.

## 17. Data and privacy

- All data stays on your computer, including print files, photos and timelapses, in the app’s data folder
  (Settings › Data › **Data folder** › **Open**).
- With **Take print files from Bambu Studio**, FilMaNH reads the print files Bambu Studio stores while printing on
  this computer – nothing else.
- No account, no cloud. FilMaNH reads from the printers and never controls them – except the chamber light, which it
  switches only when you click or as you set it. On a printer's storage it only deletes files you select under
  **Storage** and confirm. Access codes are stored in the system keychain.
- The camera image (**Live**) only comes on a click, directly from the printer into the window, and is not saved.
- As long as a phone is paired or the pairing QR code is open, FilMaNH accepts encrypted connections on your local
  network (port 47474, or one of the next nine if it is in use); only paired phones get any data. Once no phone is
  paired any more, the service stops after a few minutes. Nothing goes to the internet.
- While **Allow station** is on, this service also runs for stations, and FilMaNH answers a station’s search on your
  local network (UDP, port 47474). Only paired stations get any data.
- If a station is the main device, the data including access codes go to it over the paired, encrypted connection,
  and this computer fetches its inventory every 30 seconds.
- FilMaNH only goes online to check for updates, to update the catalog (when you click), for a Spoolman import if
  you start one, for the Spoolman connection if you set one up (only to the address you entered), and for a shop link when you paste one or scan it with your phone (then FilMaNH fetches exactly that
  page – never an address on your own network).

The full privacy statement for the program and the apps: [DATENSCHUTZ.md](../DATENSCHUTZ.md) (German and English).

## 18. FAQ

**The printer isn’t found.** Is it switched on and on the same network? If it is on a different subnet, enter the
subnet (“also in subnet”) or the IP address under Settings › Printers. If a printer from that subnet is already set
up, FilMaNH searches there automatically.

**A printer shows “connecting …” although it is switched on.** Printers accept only a few direct connections from the
network at the same time. These include Bambu Studio or Orca Slicer (when they are connected directly to the
printer), Home Assistant and similar programs – but not the Bambu Handy app, which goes through Bambu’s cloud.
FilMaNH keeps trying by itself and catches up on the print once it is connected again; the print itself is not
affected. If it stays that way, close another connected program or update the printer’s firmware.

**“macOS denies FilMaNH access to the local network”.** System Settings › Privacy & Security › **Local Network**: turn
on FilMaNH (the **Open System Settings** button on the overview and when adding a printer takes you there), then
restart FilMaNH. If it is already on, switch it off and on once.

**The printer got a new IP address.** If a printer is unreachable for a few minutes, FilMaNH looks for it on the
network itself and connects to the new address. If that doesn’t work: under Settings › Printers **Search network** and
**Use new address**, or enter the new IP address and **Update** – name, assignments and history are kept.

**“Wrong access code”.** The code on the printer has changed (e.g. after a reset). Under Settings › Printers enter
the IP address and the new code and click **Update** – assignments and history are kept.

**Do I have to switch on LAN-only mode or developer mode on the printer?** No. Only the video under **Live** needs
**LAN Mode Liveview** on (see [Printers](#6-printers)).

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
codes. The diagnostics also include the end of the error log (connection errors, prints not deducted, crashes), again
without serial numbers, addresses or print names. The log itself is `fehlerprotokoll.log` in the data folder.

---

© 2026 N. Hass. FilMaNH is an independent project and not affiliated with any printer manufacturer.
