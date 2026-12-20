<p align="center">
  <img src="handbuch/bilder/logo.png" width="104" alt="FilMaNH-Logo">
</p>

<h1 align="center">FilMaNH</h1>

<p align="center">
  <b>Filament- und Spulenverwaltung für Bambu-Lab-Drucker und den Snapmaker U1 – experimentell auch Klipper, Creality, Prusa, Anycubic, Elegoo und Flashforge</b><br>
  Was steckt im AMS, wie viel ist noch auf der Spule, was hat der Druck gekostet?<br>
  Lokal auf deinem Rechner, ohne Cloud.<br>
  Dazu die <a href="https://github.com/NikolausH76/FilMaNH-Station"><b>FilMaNH Station</b></a>: Raspberry Pi mit Touch-Display, Waage und Etikettendrucker direkt am Drucker.
</p>

<p align="center">
  🌐 <b>Deutsch · English · Español · Français · Italiano · Nederlands · Polski</b><br>
  <sub>Programm, Handy-Apps und eingebaute Hilfe in 7 Sprachen</sub>
</p>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest"><img src="https://img.shields.io/github/v/release/NikolausH76/FilMaNH?label=Version&color=2A59D6" alt="Neueste Version"></a>
</p>

<p align="center"><b>Deutsch</b> · <a href="README.en.md">English</a></p>

<p align="center">
  <img src="handbuch/bilder/05-spulen.png" width="900" alt="FilMaNH: alle Spulen mit Restmenge">
</p>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest"><img src="https://img.shields.io/badge/macOS-Download-2A59D6?style=for-the-badge" alt="Download für macOS"></a>
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest"><img src="https://img.shields.io/badge/Windows-Download-2A59D6?style=for-the-badge" alt="Download für Windows"></a>
  <a href="https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Android.apk"><img src="https://img.shields.io/badge/Android-Download-2A59D6?style=for-the-badge" alt="Download für Android"></a>
  <a href="https://github.com/NikolausH76/FilMaNH-Station"><img src="https://img.shields.io/badge/Raspberry_Pi-FilMaNH_Station-2A59D6?style=for-the-badge" alt="FilMaNH Station für den Raspberry Pi"></a>
  <img src="https://img.shields.io/badge/iPhone-bald_im_App_Store-555?style=for-the-badge" alt="iPhone: bald im App Store">
</p>

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH/raw/main/handbuch/FilMaNH-Handbuch.pdf"><img src="https://img.shields.io/badge/Handbuch-als_PDF-C84A00?style=for-the-badge" alt="Handbuch als PDF"></a>
  <a href="https://ko-fi.com/filmanh"><img src="https://img.shields.io/badge/FilMaNH_unterstützen-Ko--fi-FF5E5B?style=for-the-badge" alt="FilMaNH auf Ko-fi unterstützen"></a>
</p>

## Worum es geht

Mit mehreren Spulen und einem AMS verliert man schnell den Überblick: Was steckt wo? Wie viel ist noch drauf? Reicht
das für den nächsten Druck? FilMaNH liest deine Drucker im Heimnetz mit und bucht nach jedem Druck den Verbrauch von
der richtigen Spule ab – aus der Druckdatei, mit dem Spülen beim Farbwechsel. So stimmt der Bestand, ohne dass du nach
jedem Druck etwas eintragen musst.

## So funktioniert's

1. **Spulen anlegen** – aus dem Katalog mit über 7.000 Filamenten, per EAN-Scan oder mit dem Link zur Produktseite.
   Bambu-Spulen mit RFID und Snapmaker-Spulen mit Chip erkennt FilMaNH beim Einlegen von selbst.
2. **Etikett drucken und einlegen** – jede Spule bekommt eine Nummer und ein Etikett mit QR-Code. Steckt sie im AMS,
   fragt FilMaNH einmal, welche Spule das ist.
3. **Drucken** – am Ende jedes Drucks bucht FilMaNH den Verbrauch je Spule ab. War der Rechner aus, holt es das beim
   nächsten Start nach.
4. **Überblick behalten** – Drucker und AMS wie in echt mit Live-Bild, Restmengen, Kosten je Druck, Hinweise bei
   falschem Material oder zu lange offenem Filament, Auswertung und eine Einkaufsliste.

> [!NOTE]
> FilMaNH liest die Drucker aus. Bei Bambu Lab und am Snapmaker U1 braucht es weder LAN-Modus noch Entwicklermodus;
> Anycubic, der Elegoo Centauri Carbon 2 und meist auch Flashforge gehen nur im LAN-Modus. Am Drucker schaltet es nur
> das Innenlicht, auf Klick oder nach deiner Einstellung, und bei manchen Druckern die Kamera für das Live-Bild. Dateien
> auf dem Druckerspeicher löscht es nur, wenn du es bestätigst.

## Funktionen

<table>
<tr>
<td width="50%" valign="top">

<img src="handbuch/bilder/01-uebersicht.png" alt="Übersicht">

### Übersicht und Hinweise

- Alle Drucker mit laufendem Druck, Restzeit und Druckstunden – mit ihren AMS als Bild, die Spulen in ihrer Farbe
- **Live-Bild** der Druckerkamera auf Klick
- Hinweise mit passender Aktion: falsches Material oder andere Farbe im Slot (direkt zuordnen oder neue Spule
  anlegen), Spule ohne Zuordnung, Filament zu lange offen, fast leere Spulen, fällige Wartung
- Zuletzt gedruckt, mit Kosten

</td>
<td width="50%" valign="top">

<img src="handbuch/bilder/11-drucker-ams.png" alt="Drucker mit AMS">

### Drucker und AMS

- Drucker im Netz finden, Zugangscode aus Bambu Studio oder OrcaSlicer übernehmen
- **Snapmaker U1:** die vier Köpfe mit ihren Spulen, ohne Zugangscode; wechselt der U1 bei leerer Spule von
  selbst auf einen anderen Kopf, wird der Verbrauch auf beide Spulen gebucht
- AMS, AMS 2 Pro und AMS HT als Bild: Spulen in echter Farbe, Material, Feuchte, Temperatur, Trocknung mit Restzeit
- **Snapmaker U1 mit Extended Firmware (paxx12):** flüssiges Live-Bild, Spoolman-Spule je Kopf, Spulen per
  NFC-Aufkleber den Köpfen zuordnen
- **Experimentell:** Klipper-Drucker über Moonraker (z.B. Qidi, Sovol, Voron – auch mit Happy Hare, AFC oder QIDI
  Box), Creality (K1, K2 mit CFS, Hi, Ender-3 V3, K3), Prusa über PrusaLink (MK4/MK4S, MK3.5/3.9, MINI, XL, CORE
  One), Anycubic (Kobra 3, 4, S1 und X mit ACE), Elegoo (Centauri Carbon und Centauri Carbon 2 mit Canvas) und
  Flashforge (Adventurer 5M, AD5X, Creator 5, Guider 4)
- Live-Bild: Video bei H2, X1 und P2S, laufende Einzelbilder bei P1 und A1; beim Snapmaker U1 flüssig mit Extended
  Firmware, sonst Einzelbilder
- Live-Bild auskoppeln: eigenes Fenster ohne Titelleiste, frei in der Größe, auf Wunsch immer im Vordergrund
- Feuchteverlauf der letzten 7 Tage, Druckstunden gesamt je Drucker
- H2C und H2D mit zwei Düsen: AMS und externe Spulen je Düse
- Beim Druckstart: falsches Material, andere Farbe, Spule reicht nicht, abrasives Filament auf weicher Düse
- Wartungsplan je Drucker nach Druckstunden oder Zeit
- Innenlicht schalten, auf Wunsch automatisch aus nach dem Druck
- Speicher des Druckers: Kameraaufzeichnungen, Zeitraffer und Druckdateien anzeigen und aufräumen

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="handbuch/bilder/06-spule.png" alt="Spule">

### Spulen

- Rest, Preis, Händler, Lagerort, Bewertung und Verlauf je Spule
- Wiegen macht den Bestand genau – FilMaNH lernt daraus die Abweichung je Filament
- **USB-Waage** am Rechner (z. B. Dymo M5): Das Gewicht steht beim Wiegen und bei neuen Spulen gleich drin
- Hinweis, wenn Filament zu lange offen liegt (PETG nach 30 Tagen, TPU nach 14, PA und PC nach 7)
- Filter nach Zustand, Material, Hersteller und Lagerort; sortieren nach Füllstand, Name, Hersteller und mehr
- Katalog mit den neuesten Bambu-Studio-Profilen und deinen eigenen Filamentprofilen aus Bambu Studio und OrcaSlicer
- Über 80 Filamentfarben zur Wahl, auch mehrfarbig und mit Verlauf

</td>
<td width="50%" valign="top">

<img src="handbuch/bilder/15-druck.png" alt="Druck mit Kosten">

### Drucke und Kosten

- Verbrauch je Slot aus der Druckdatei, mit Spülabfall (auch im Spülturm), bei einem Abbruch nur bis zur erreichten
  Schicht
- Kosten je Druck, netto und brutto: Material, Strom und Maschinenzeit (aus Kaufpreis und Nutzungsdauer);
  12 Währungen, Mehrwertsteuer je Land vorbelegt
- Projekte: Drucke je Auftrag bündeln, mit Verkaufspreis aus Kosten, Arbeitszeit und Aufschlag
- Verlauf mit Bild, 3D-Ansicht, Zeitraffer und eigenen Fotos – auch je Projekt
- Druckdatei aufbewahren und im Slicer öffnen; Modelle mit allen Drucken, Kosten und Erfolgsquote

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="handbuch/bilder/09-etiketten.png" alt="Etiketten">

### Etiketten

- Nummer, Farbe, Hersteller, Öffnungsdatum und QR-Code; auf Wunsch Drucktemperatur, Lagerort, Kaufdatum, Preis
- Brother QL per USB direkt, ohne Treiber (Mac); jeder Drucker des Systems für Rollen und A4-/Letter-Bögen
- **Fehlende Etiketten** druckt genau die neuen Spulen
- **NFC-Aufkleber** im OpenSpool-Format: Die Android-App beschreibt und liest sie, FilMaNH zeigt den Inhalt auch als
  QR-Code für andere NFC-Apps

</td>
<td width="50%" valign="top">

<img src="handbuch/bilder/19-auswertung.png" alt="Auswertung">

### Auswertung und Einkauf

- Kosten je Monat (ein Klick zeigt die Tage), wofür das Geld geht, Vergleich zum Vorzeitraum
- Spülabfall, Farben, wann gedruckt wird, Auslastung je Drucker, Ausschuss und Abbruchgründe
- Feuchte und Fehldrucke, Schätzung des Slicers gegen Wirklichkeit, Lagerwert und Ladenhüter
- **Druckdatei prüfen:** Reicht das Filament, was kostet der Druck?
- Mindestbestand je Filament: Einkaufsliste mit Händler und letztem Preis
- Reichweite nach dem Verbrauch: was in den nächsten Wochen leer wird

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="handbuch/bilder/43-auftraege.png" alt="Aufträge">

### Aufträge und Rechnungen

- Für alle, die ihre Drucke verkaufen, mit Firma in Deutschland oder Österreich; erscheint erst, wenn eine Firma
  eingetragen ist
- Aufträge mit Liefertermin, Fertigung je Projekt und Lieferstand; Kunden mit Akte und Wiedervorlagen
- Angebote, Auftragsbestätigungen, Lieferscheine und Rechnungen auf eigenem Briefbogen, dazu Serienrechnungen
- Jede Rechnung ist zugleich eine **E-Rechnung** (ZUGFeRD)

</td>
<td width="50%" valign="top">

<img src="handbuch/bilder/54-steuer.png" alt="Steuer">

### Zahlungen, Ausgaben und Steuer

- Kontoauszug einlesen (CAMT, MT940, CSV) und den Rechnungen zuordnen; offene Posten, Skonto, Mahnungen mit
  Verzugszinsen
- Eingangsrechnungen mit Fristen, Umsatz und Deckungsbeitrag
- Werte für Voranmeldung, Zusammenfassende Meldung und OSS; übermittelt wird nichts, das machst du in ELSTER bzw.
  FinanzOnline
- Export für das Steuerbüro (auch DATEV) und Archiv für die Betriebsprüfung

</td>
</tr>
</table>

## Am Handy

<p align="center">
  <img src="handbuch/bilder/android-drucker.png" width="220" alt="Handy: Drucker mit AMS">
  <img src="handbuch/bilder/android-spule.png" width="220" alt="Handy: Spule">
  <img src="handbuch/bilder/android-bearbeiten.png" width="220" alt="Handy: Spule bearbeiten">
</p>

Spulen scannen, in Slots legen, wiegen, fotografieren und bearbeiten, Drucker und AMS als Bild, Live-Bild und Licht,
Verlauf mit Buchen, Projekte, Etiketten und Einkaufsliste, dazu Rechnungen, Aufträge und Kunden ansehen und Zahlungen
eintragen – zusammen mit FilMaNH auf deinem Rechner oder der Station, im Heimnetz und verschlüsselt,
dazu ein Widget mit den laufenden Drucken und eine Mitteilung, wenn ein Druck fertig ist. Die App für **Android** gibt es unten zum Download, die für das **iPhone** erscheint
demnächst im App Store. Anleitungen: [Android](handbuch/android.md) · [iPhone](handbuch/iphone.md)

## Neben dem Drucker: FilMaNH Station

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH-Station"><img src="https://raw.githubusercontent.com/NikolausH76/FilMaNH-Station/main/fotos/station-start.jpg" width="480" alt="FilMaNH Station im gedruckten Gehäuse"></a>
</p>

Ein Raspberry Pi mit 7-Zoll-Touch-Display, Waage und Etikettendrucker direkt neben den Druckern: Spule auflegen,
antippen, der Rest stimmt wieder. Neue Spulen anlegen, Etiketten drucken, Drucker und Kameras im Blick. Die Station
arbeitet mit FilMaNH auf dem Rechner zusammen oder allein und kann auch das Hauptgerät sein. Fertiges Image und
Gehäuse zum Drucken: [FilMaNH Station](https://github.com/NikolausH76/FilMaNH-Station)

## Download

| System | Download |
|---|---|
| **macOS** · Apple Silicon und Intel, von Apple geprüft | [Releases](https://github.com/NikolausH76/FilMaNH/releases/latest) → `FilMaNH_…_universal.dmg` |
| **Windows** · 10 und 11, 64 Bit | [Releases](https://github.com/NikolausH76/FilMaNH/releases/latest) → `FilMaNH_…_x64-setup.exe` |
| **Android** · ab Android 9 | **[FilMaNH-Android.apk](https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Android.apk)** · [Installieren](handbuch/android.md#1-installieren) |
| **iPhone** | demnächst im App Store |
| **Raspberry Pi** · FilMaNH Station | [Image, Gehäuse und Anleitung](https://github.com/NikolausH76/FilMaNH-Station) |

<img src="handbuch/bilder/android-download.png" width="140" alt="QR-Code: Android-App laden"><br>
<sub>Android-App: mit dem Handy scannen</sub>

Neue Versionen meldet das Programm auf dem Rechner selbst und installiert sie auf Klick.

**Sprachen:** Deutsch, English, Español, Français, Italiano, Nederlands, Polski – am Rechner und am Handy.

**Voraussetzungen:** Bambu-Lab-Drucker oder Snapmaker U1 im selben Netzwerk wie der Rechner (geprüft mit A1 mini, P2S,
H2C und Snapmaker U1). Den Zugangscode übernimmt FilMaNH aus Bambu Studio oder OrcaSlicer, sonst steht er am Drucker
unter **Einstellungen › WLAN**; der Snapmaker U1 braucht keinen. Experimentell auch Drucker mit Klipper und von
Creality, Prusa, Anycubic, Elegoo und Flashforge. Was dort einzustellen ist, zum Beispiel der LAN-Modus, steht im Handbuch
unter [Weitere Drucker](handbuch/README.md#weitere-drucker-experimentell).

## Handbuch

<p align="center">
  <a href="https://github.com/NikolausH76/FilMaNH/raw/main/handbuch/FilMaNH-Handbuch.pdf"><img src="handbuch/bilder/handbuch-pdf.png" width="900" alt="Handbuch als PDF: Titel, Inhalt, Spulen und iPhone-App"></a>
</p>

**[Handbuch als PDF](https://github.com/NikolausH76/FilMaNH/raw/main/handbuch/FilMaNH-Handbuch.pdf)** – ausführlich auf 166 Seiten: alle Funktionen am Rechner, die iPhone-App, die Android-App und
die Station, mit Inhalts- und Schlagwortverzeichnis (25 MB).

**[Handbuch online](handbuch/README.md)** – dasselbe zum Lesen im Browser, dazu eigene Seiten für
[Android](handbuch/android.md), [iPhone](handbuch/iphone.md) und die [Station](handbuch/station.md).

**Im Programm** unter **Einstellungen › Hilfe** (F1), in allen 7 Sprachen.

## Datenschutz

Alle Daten bleiben auf deinem Rechner – kein Konto, keine Werbung, keine Analyse. Ins Internet geht FilMaNH nur für
Updates und den Filament-Katalog (beides auf GitHub), für einen eingefügten oder mit dem Handy gescannten Shop-Link und,
auf Klick, für die Prüfung einer USt-IdNr. bei der EU. Mit Spoolman verbindet es sich nur, wenn du das einrichtest. Mehr
dazu: [Datenschutzerklärung](DATENSCHUTZ.md)

## Eingebaut, aber noch nicht getestet

Diese Funktionen sind schon im Programm, konnten aber noch nicht auf echter Hardware ausprobiert werden – es fehlt
das passende Gerät oder die Situation kam noch nicht vor. Wer sie nutzt: Eine kurze
[Rückmeldung](https://github.com/NikolausH76/FilMaNH/issues) hilft.

- **AMS HT** als eigene Einheit
- **Bambu H3C und P3C** mit AMS 3H und AMS 3P (gebaut nach Mitschnitten von H3C-Nutzern)
- **Live-Bild bei X1, P1 und P2S** (geprüft mit H2C, A1 mini und Snapmaker U1)
- **Etiketten unter Windows** direkt auf einen Drucker des Systems
- **USB-Waage unter Windows** (am Mac geprüft)
- **NFC-Aufkleber mit der iPhone-App** (mit der Android-App an einem echten Aufkleber geprüft, ebenso das Zuordnen am
  Snapmaker U1)
- **Trocknen im AMS 2 Pro und AMS HT:** Die eingelegten Spulen gelten danach als getrocknet – nicht, wenn die
  Trocknung vor der Hälfte der Zeit abgebrochen wurde
- **Spulenwechsel im Druck:** Ersatzspule im AMS oder von Hand getauscht – der Verbrauch wird an dieser Schicht auf
  beide Spulen aufgeteilt
- **Druck ohne Druckdatei** (z.B. H2 ohne USB-Stick): Verbrauch je Spule eintragen, mit Vorschlag aus der RFID-Anzeige
- **Snapmaker U1:** Wechsel auf einen anderen Kopf bei leerer Spule (Auto-Refill), Nachholen aus dem Druckverlauf
  und die Extended Firmware mit Anmeldung – im Simulator geprüft. Drucke erfassen und buchen läuft am Gerät, mit
  Original- und Extended Firmware.
- **Klipper, Creality, Prusa, Anycubic, Elegoo und Flashforge:** nach den Quellen offener Projekte gebaut und im
  Simulator geprüft, noch an keinem echten Gerät
- **OrcaSlicer:** Zugangscodes, Druckdateien, Filamentprofile und zuletzt geöffnete Projekte übernehmen
- **Projekte in den Handy-Apps:** im Simulator und Emulator geprüft, noch auf keinem echten Handy

## Unterstützen

FilMaNH ist kostenlos und bleibt es. Das erste Ziel ist erreicht: Das Apple-Entwicklerkonto für Mac und iPhone ist bezahlt.
Danke an alle! Als Nächstes kommt ein Drucker zum Testen, damit weitere Marken zuverlässig laufen. Wer mag, hilft auf
[Ko-fi](https://ko-fi.com/filmanh) mit einem Kaffee.

## Fragen und Fehler

Bitte als [Issue](https://github.com/NikolausH76/FilMaNH/issues) melden.

---

© 2026 N. Hass. Kostenlos nutzbar, alle Rechte vorbehalten; der Quellcode ist nicht öffentlich.
*Free to use, all rights reserved; the source code is not public.* ([Lizenz / License](LICENSE.txt))

FilMaNH ist ein unabhängiges Projekt und mit keinem Druckerhersteller verbunden. Es nutzt die lokalen Schnittstellen
der Drucker, bei Bambu Lab das inoffizielle lokale Protokoll. *FilMaNH is an independent project and not affiliated
with any printer manufacturer. It uses the printers’ local interfaces, for Bambu Lab the unofficial local protocol.*
