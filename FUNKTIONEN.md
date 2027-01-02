# Alle Funktionen

[← Zurück zur Startseite](README.de.md) · [English](FEATURES.md)

## Übersicht und Hinweise

<img src="handbuch/bilder/01-uebersicht.png" alt="Übersicht">

- Alle Drucker mit laufendem Druck, Restzeit und Druckstunden – mit ihren AMS als Bild, die Spulen in ihrer Farbe
- **Live-Bild** der Druckerkamera auf Klick
- Hinweise mit passender Aktion: falsches Material oder andere Farbe im Slot (direkt zuordnen oder neue Spule
  anlegen), Spule ohne Zuordnung, Filament zu lange offen, fast leere Spulen, fällige Wartung
- **Mitteilungen, wie du sie willst:** Störung mit Grund, fertig, gleich Pause, erste Schicht fertig, Halbzeit, Bett abgekühlt,
  Spule reicht nicht oder fast leer, AMS zu feucht, Trocknung fertig, Wartung fällig – je Anlass am Rechner, am Handy oder gar
  nicht; auf Wunsch auch, wenn die Handy-App zu ist (über die freie App ntfy)
- **Gut geworden?** Nach jedem Druck mit einem Klick als Ausschuss zählen, ohne Antwort gilt er als gut
- Zuletzt gedruckt, mit Kosten
- **Übersicht anpassen:** Karten verschieben, ausblenden und dazuholen, nicht benötigte Seiten aus der Seitenleiste nehmen
- Hell und dunkel, Farben **Bunt** oder **Neutral**, 7 Sprachen, geführte Tour mit Stimme beim ersten Start (Deutsch und
  Englisch)

## Drucker und AMS

<img src="handbuch/bilder/11-drucker-ams.png" alt="Drucker mit AMS">

- Drucker im Netz finden, Zugangscode aus Bambu Studio oder OrcaSlicer übernehmen
- **Drucker nicht verbunden?** FilMaNH prüft, woran es liegt, und sagt, was hilft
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
- **Kameras:** alle Drucker auf einer Seite, auch im Vollbild, dazu eigene Netzwerkkameras (RTSP, MJPEG oder JPEG)
- Live-Bild auskoppeln: eigenes Fenster ohne Titelleiste, frei in der Größe, auf Wunsch immer im Vordergrund
- **Temperaturen:** Düse, Bett und Kammer mit Verlauf seit Druckbeginn, bei H2D und H2C beide Düsen
- Feuchteverlauf der letzten 7 Tage, Druckstunden gesamt je Drucker
- H2C und H2D mit zwei Düsen: AMS und externe Spulen je Düse
- Beim Druckstart: falsches Material, andere Farbe, Spule reicht nicht, abrasives Filament auf weicher Düse
- Wartungsplan je Drucker nach Druckstunden oder Zeit
- Innenlicht schalten, auf Wunsch automatisch aus nach dem Druck
- Speicher des Druckers: Kameraaufzeichnungen, Zeitraffer und Druckdateien anzeigen und aufräumen

## Spulen

<img src="handbuch/bilder/06-spule.png" alt="Spule">

- Neue Spulen aus einem Katalog mit über 7.000 Filamenten, per EAN-Scan oder mit dem Link zum Shop
- In 3D auf der Rolle des Herstellers, auf Wunsch alle auf einer durchsichtigen
- Rest, Preis, Händler, Lagerort, Bewertung und Verlauf je Spule
- Wiegen macht den Bestand genau – FilMaNH lernt daraus die Abweichung je Filament
- **Mehrere Spulen auf einmal ändern:** Lagerort, Etiketten, getrocknet, archivieren, Händler und Preis
- **USB-Waage** am Rechner (z. B. Dymo M5): Das Gewicht steht beim Wiegen und bei neuen Spulen gleich drin
- Hinweis, wenn Filament zu lange offen liegt (PETG nach 30 Tagen, TPU nach 14, PA und PC nach 7)
- Filter nach Zustand, Material, Hersteller und Lagerort; sortieren nach Füllstand, Name, Hersteller und mehr
- Der Katalog kennt auch die neuesten Bambu-Studio-Profile und deine eigenen Filamentprofile aus Bambu Studio und OrcaSlicer
- Über 80 Filamentfarben zur Wahl, auch mehrfarbig und mit Verlauf
- **Aus einer Liste:** Spulen aus Excel, Numbers, Spoolman oder Bambuddy als CSV einlesen, mit Vorschau; auch als CSV sichern
- **Spoolman:** Spulen und Verbrauch laufend in beide Richtungen abgleichen oder einmal übernehmen

## Drucke und Kosten

<img src="handbuch/bilder/15-druck.png" alt="Druck mit Kosten">

- Verbrauch je Slot aus der Druckdatei, mit Spülabfall (auch im Spülturm), bei einem Abbruch nur bis zur erreichten
  Schicht
- Gibt der Drucker die Druckdatei nicht heraus, gelten die Angaben vom gleichen Druck davor (Bambu Lab). Sonst trägst
  du den Verbrauch selbst ein, am Rechner, an der Station oder mit dem Handy
- Kosten je Druck, netto und brutto: Material, Strom und Maschinenzeit (aus Kaufpreis und Nutzungsdauer);
  12 Währungen, Mehrwertsteuer je Land vorbelegt
- **Genauere Druckzeiten:** FilMaNH lernt aus deinen Drucken, wie lange sie wirklich dauern
- Der laufende Druck in 3D: Die Schicht, die gerade entsteht, glüht. Wird er fertig, während du zusiehst, baut er
  sich noch einmal im Zeitraffer auf
- Projekte: Drucke bündeln, mit Zukaufteilen, Fotos und Verkaufspreis aus Kosten, Arbeitszeit und Aufschlag
- Verlauf mit Bild, 3D-Ansicht, Zeitraffer und eigenen Fotos – auch je Projekt
- Druckdatei aufbewahren und im Slicer öffnen

## Druckplan

<img src="handbuch/bilder/57-druckplan.png" alt="Druckplan">

- Druckdateien aus Bambu Studio oder OrcaSlicer einplanen, mit Anzahl, Termin und Auftrag, oder nur vormerken
- Verteilt die Drucke auf die passenden Drucker, nimmt Rücksicht auf Ruhezeit, Liefertermin und eingelegtes Filament
- Zeitstrahl für alle Drucker: Drucke mit der Maus verschieben, auch auf einen anderen passenden Drucker
- Zeigt, ob das Filament für alle geplanten Drucke reicht
- Gestartete Drucke werden erkannt und abgehakt; nach jedem Druck nennt die Mitteilung den nächsten
- FilMaNH plant nur, gestartet wird im Slicer oder am Drucker

## Modelle

<img src="handbuch/bilder/17-modelle.png" alt="Modellkatalog">

- Alle eigenen Druckmodelle an einem Ort: Ordner hineinziehen, FilMaNH liest 3MF, STL, STEP und OBJ und nimmt neue Dateien
  von selbst auf. Die Dateien bleiben, wo sie sind
- Druckzeit, Gewicht und Kosten bei geslicten Dateien, und ob das Filament reicht; einplanen mit einem Klick
- Sammlungen, Schlagworte, Favoriten, **Will ich drucken**, Notizen und der Link zur Herkunft
- Zu jedem Modell alle Drucke mit Kosten und Erfolgsquote
- **Doppelte Modelle finden:** gleiche Dateien und gleiche Formen; Überzähliges kommt auf Klick in den Papierkorb oder wird
  zusammengelegt
- **Kaputte Modelle reparieren:** FilMaNH findet Löcher und andere Fehler in STL und 3MF, zeigt vorher und nachher und
  speichert eine heile Kopie. Alles auf deinem Rechner, hochgeladen wird nichts

<img src="handbuch/bilder/18b-reparieren.png" alt="Modell reparieren, vorher und nachher">

## Etiketten

<img src="handbuch/bilder/09-etiketten.png" alt="Etiketten">

- Nummer, Farbe, Hersteller, Öffnungsdatum und QR-Code; auf Wunsch Rest, Drucktemperatur, Lagerort, Kaufdatum, Preis
- Brother QL per USB direkt, ohne Treiber (Mac); jeder Drucker des Systems für Rollen und A4-/Letter-Bögen
- **Fehlende Etiketten** druckt genau die neuen Spulen
- **Vom Handy drucken:** auf jedem Drucker, der am Rechner eingerichtet ist
- **NFC-Aufkleber** im OpenSpool-Format: Die Handy-Apps beschreiben und lesen sie, auch gleich nach dem Anlegen einer Spule.
  FilMaNH zeigt den Inhalt auch als QR-Code für andere NFC-Apps
- **OpenPrintTag:** Spulen mit diesem Chip, z.B. von Prusament, legt FilMaNH an, wenn du das Handy daran hältst

## Auswertung und Einkauf

<img src="handbuch/bilder/19-auswertung.png" alt="Auswertung">

- Kosten je Monat (ein Klick zeigt die Tage), wofür das Geld geht, Vergleich zum Vorzeitraum
- Spülabfall, Farben, wann gedruckt wird, Auslastung je Drucker, Ausschuss und Abbruchgründe
- Feuchte und Fehldrucke, Schätzung des Slicers gegen Wirklichkeit, Lagerwert und Ladenhüter
- **Druckdatei prüfen:** Reicht das Filament, was kostet der Druck?
- Mindestbestand je Filament: Einkaufsliste mit Händler und letztem Preis
- Reichweite nach dem Verbrauch: was in den nächsten Wochen leer wird

## Aufträge und Rechnungen

<img src="handbuch/bilder/43-auftraege.png" alt="Aufträge">

- Für alle, die ihre Drucke verkaufen, mit Firma in Deutschland oder Österreich; erscheint erst, wenn eine Firma
  eingetragen ist
- Aufträge mit Liefertermin, Fertigung je Projekt und Lieferstand; Kunden mit Akte und Wiedervorlagen
- **Nacharbeit:** Stützen ab, schleifen, prüfen, verpacken – je Position abhaken, am Rechner, an der Station und mit dem Handy
- **Termine in den Kalender:** Liefertermin, Wiedervorlage und Rechnung mit einem Klick, am Rechner und mit dem Handy
- Zeiterfassung mit Stoppuhr und **Nachkalkulation:** Hat sich der Auftrag gelohnt?
- Angebote, Auftragsbestätigungen, Lieferscheine und Rechnungen auf eigenem Briefbogen, dazu Anzahlungs-, Teil-, Schluss-,
  Sammel- und Serienrechnungen
- Jede Rechnung ist zugleich eine **E-Rechnung** (ZUGFeRD)
- E-Mails direkt aus FilMaNH über dein eigenes Postfach, mit Textvorlagen

## Artikel und Lager

<img src="handbuch/bilder/63-artikel-bestand.png" alt="Artikel mit Bestand">

- Artikel mit Preis, Staffelpreisen, Kosten und Marge, auf Wunsch gleich aus einem Projekt
- **Bestand und Lagerplatz:** Fertige Drucke kommen von selbst ins Lager, Lieferscheine und Rechnungen buchen sie aus
- Wird es knapp, schlägt FilMaNH das Nachdrucken vor und plant es ein
- Aufträge zeigen, was auf Lager liegt, wo, und was noch fehlt
- Etiketten mit Preis, Lagerplatz, QR-Code und Strichcode; ein Scan öffnet den Artikel

## Zahlungen, Ausgaben und Steuer

<img src="handbuch/bilder/54-steuer.png" alt="Steuer">

- Kontoauszug einlesen (CAMT, MT940, CSV) und den Rechnungen zuordnen; offene Posten, Skonto, Mahnungen mit
  Verzugszinsen
- SEPA-Lastschriften und Überweisungen als Datei fürs Onlinebanking
- Eingangsrechnungen mit Fristen, E-Rechnungen werden eingelesen; Umsatz und Deckungsbeitrag
- Werte für Voranmeldung, Zusammenfassende Meldung und OSS; übermittelt wird nichts, das machst du in ELSTER bzw.
  FinanzOnline
- Export für das Steuerbüro (auch DATEV) und Archiv für die Betriebsprüfung

## Handy, Station und mehr

- **Apps für Android und iPhone** (iPhone als Beta): Spulen scannen, zuordnen, wiegen und anlegen, Drucker mit Live-Bild,
  Mitteilungen und Widget, Verlauf, Druckplan, Projekte, Modelle, Artikel, Aufträge und Rechnungen. Alles im Handbuch:
  [Android](handbuch/android.md) · [iPhone](handbuch/iphone.md)
- **[FilMaNH Station](https://github.com/NikolausH76/FilMaNH-Station/blob/main/README.de.md):** Raspberry Pi mit oder ohne Display neben dem Drucker,
  arbeitet mit dem Rechner zusammen oder ganz allein
- Sicherungen von selbst, Updates im Hintergrund, alles ohne Cloud und ohne Konto
- **Spiel (Alpha)** für lange Drucke, am Mac und unter Windows

## Eingebaut, aber noch nicht getestet

Diese Funktionen sind schon im Programm, konnten aber noch nicht auf echter Hardware ausprobiert werden – es fehlt
das passende Gerät oder die Situation kam noch nicht vor. Wer sie nutzt: Eine kurze
[Rückmeldung](https://github.com/NikolausH76/FilMaNH/issues) hilft.

- **AMS HT** als eigene Einheit
- **Bambu H3C und P3C** mit AMS 3H und AMS 3P (gebaut nach Mitschnitten von H3C-Nutzern)
- **Live-Bild bei X1, P1 und P2S** (geprüft mit H2C, A1 mini und Snapmaker U1)
- **Etiketten unter Windows** direkt auf einen Drucker des Systems
- **USB-Waage unter Windows** (am Mac geprüft)
- **3D-Modelle reparieren unter Windows** (am Mac geprüft)
- **Doppelte Modelle in den Papierkorb unter Windows** (am Mac geprüft)
- **Termine in den Kalender:** mit der Kalender-App am Mac, Outlook und Google Kalender
- **Trocknen im AMS 2 Pro und AMS HT:** Die eingelegten Spulen gelten danach als getrocknet – nicht, wenn die
  Trocknung vor der Hälfte der Zeit abgebrochen wurde
- **Spulenwechsel im Druck:** Ersatzspule im AMS oder von Hand getauscht – der Verbrauch wird an dieser Schicht auf
  beide Spulen aufgeteilt
- **Druck ohne Druckdatei** (z.B. H2 ohne USB-Stick): Verbrauch je Spule eintragen, mit Vorschlag aus der RFID-Anzeige,
  oder die Angaben vom gleichen Druck davor – im Simulator geprüft
- **Schalter „Gesendete Dateien auf externem Speicher speichern“ erkennen** (X1, P2S, H2-Reihe): noch an keinem echten Drucker
- **Snapmaker U1:** Wechsel auf einen anderen Kopf bei leerer Spule (Auto-Refill), Nachholen aus dem Druckverlauf
  und die Extended Firmware mit Anmeldung – im Simulator geprüft. Drucke erfassen und buchen läuft am Gerät, mit
  Original- und Extended Firmware.
- **Klipper, Creality, Prusa, Anycubic, Elegoo und Flashforge:** nach den Quellen offener Projekte gebaut und im
  Simulator geprüft, noch an keinem echten Gerät
- **Mitteilungen, Temperaturverlauf und Verbindungsprüfung:** im Simulator geprüft, noch an keinem echten Drucker; ntfy noch mit
  keinem echten Handy
- **Eigene Netzwerkkameras:** noch mit keiner echten Kamera
- **Spulen aus einer Liste:** noch mit keinem echten Export aus Spoolman oder Bambuddy
- **OpenPrintTag:** noch mit keiner echten Spule
- **OrcaSlicer:** Zugangscodes, Druckdateien, Filamentprofile und zuletzt geöffnete Projekte übernehmen
- **Projekte in den Handy-Apps:** im Simulator und Emulator geprüft, noch auf keinem echten Handy
