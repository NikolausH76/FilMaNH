# FilMaNH Station – Handbuch

*Deutsch · [English](../handbook/station.md) · [Handbuch für den Rechner](README.md)*

Die FilMaNH Station ist ein Touch-Display mit Waage und Etikettendrucker neben den Druckern. Sie arbeitet allein oder
zusammen mit FilMaNH am Rechner und kann in beiden Fällen dasselbe. Image, Gehäuse und Teileliste:
[FilMaNH-Station](https://github.com/NikolausH76/FilMaNH-Station).

1. [Betriebsarten](#1-betriebsarten)
2. [Start](#2-start)
3. [Wiegen und Spulen](#3-wiegen-und-spulen)
4. [Drucker](#4-drucker)
5. [Verlauf, Modelle und Auswertung](#5-verlauf-modelle-und-auswertung)
6. [Projekte und Verkauf](#6-projekte-und-verkauf)
7. [Einstellungen](#7-einstellungen)
8. [USB-Stick](#8-usb-stick)
9. [Nur am Rechner](#9-nur-am-rechner)

---

## 1. Betriebsarten

Gewählt wird oben in den **Einstellungen**:

- **Allein:** Die Station verbindet sich selbst mit den Druckern, erfasst die Drucke und führt den Bestand. Ein Rechner
  ist nicht nötig. Handys koppeln sich mit der Station.
- **Mit Rechner:** FilMaNH am Rechner ist das Hauptgerät, die Station zeigt und bearbeitet dessen Bestand. Am Rechner
  unter Einstellungen › Station **Station erlauben** einschalten, an der Station den Rechner wählen und den Code
  bestätigen.

Läuft die Station allein, kann FilMaNH am Rechner sie trotzdem anzeigen: Dann ist die Station das Hauptgerät (siehe
[Einstellungen › Station](README.md#14-einstellungen) im Handbuch für den Rechner).

## 2. Start

Die Kacheln führen zu **Wiegen**, **Neue Spule**, **Etikett**, **Spulen**, **Drucker**, **Verlauf**, **Projekte** und
– wenn Rechnungen eingerichtet sind – **Verkauf**. Oben stehen die Verbindung und, wenn angeschlossen, Waage und
Etikettendrucker; rechts geht es zu den Einstellungen. **… zu erledigen** sammelt, was ansteht: nicht gebuchte Drucke,
Spulen ohne Preis, Abweichungen im AMS, fällige Wartung und Filament, das getrocknet werden sollte.

Die Uhr steht oben rechts auf jeder Seite. Nach drei Minuten ohne Berührung erscheint die Ruhe-Anzeige: laufende
Drucke groß, sonst Uhr und Wetter (Ort unter **Töne und Darstellung**). Dahinter zeigt sie das Wetter als bewegtes
Bild – Sonne, Wolken, Nebel, Regen, Schnee, Gewitter – über einer Landschaft, die sich mit den Jahreszeiten ändert;
vor Weihnachten wird sie jeden Tag festlicher, an Silvester und Neujahr gibt es Feuerwerk. Ohne laufenden Druck wird
sie nach einer Stunde dunkel (**Bildschirm aus** unter **Töne und Darstellung**); Antippen weckt die Station.

## 3. Wiegen und Spulen

- **Wiegen:** Spule auflegen, mit dem Scanner oder per **Spule wählen** bestimmen, **Übernehmen**. Die Station rechnet
  mit dem Leergewicht der Spule; fehlt es, steht das dort.
- **Neue Spule:** aus dem Katalog, per Strichcode (EAN) oder mit einem Shop-Link (Scanner oder Handy).
- **Etikett:** druckt das Etikett einer Spule – auf einem Brother QL direkt oder auf dem Drucker, der unter
  **Etikettendrucker** gewählt ist.
- **Spulen:** Bestand mit Suche, Filtern nach Zustand, Material, Hersteller und Lagerort, Archiv. Eine Spule zeigt
  Fotos und Buchungen; bearbeiten, als getrocknet markieren, archivieren und löschen geht dort.

## 4. Drucker

Links steht der gewählte Drucker groß: Bild, laufender Druck mit Fortschritt und Restzeit, Spulen im AMS. Rechts
stehen alle Drucker, druckende zuerst; Antippen wählt einen anderen. **Details** führt zu AMS-Slots mit Spulen,
Innenlicht, Speicher des Druckers, Wartung und Einstellungen des Druckers. **Live-Bild** zeigt die Kamera, mit
derselben Auswahl am Rand. **Alle Drucker anzeigen** zeigt alle Live-Bilder auf einmal. **Druckdatei prüfen** sagt vor
dem Druck, ob die Spulen reichen und was er kostet – mit Dateien aus Bambu Studio am Rechner oder vom USB-Stick.

Der Verbrauch eines Drucks wird von selbst gebucht. Nur wenn keine Spule in Frage kommt, steht er unter **Offen** im
Verlauf und wartet auf die Wahl der Spule.

## 5. Verlauf, Modelle und Auswertung

- **Verlauf:** **Offen** zeigt, was noch nicht gebucht ist; **Alle** mit Suche, Filter (Zeitraum, Drucker, Ergebnis,
  Material), brutto/netto und CSV auf den USB-Stick.
- **Modelle:** Drucke je Modell mit Kosten, Material und Erfolgsquote; umbenennen und zusammenführen.
- **Auswertung:** Kennzahlen, Kosten je Monat (Monat antippen: je Tag), wofür das Geld geht, Modelle, Farben, wann
  gedruckt wird, Abbruchgründe, Feuchte, Schätzung und Wirklichkeit, Lager – je Drucker filterbar.

## 6. Projekte und Verkauf

- **Projekte:** Kosten je Projekt aus Drucken und Zukaufteilen; anlegen, Arbeitszeit, Stückzahl und Aufschlag
  eintragen, abschließen.
- **Verkauf:** **Rechnungen** mit Offen, Überfällig und Eingegangen, **Zahlung eintragen**, als PDF auf den USB-Stick;
  **Angebote**, **Kunden** und **Umsatz** wie am Rechner.

## 7. Einstellungen

- **Kosten** und **Erfassung** gelten am Hauptgerät.
- **Druckdateien vom Rechner** (allein): FilMaNH am Rechner bringt der Station die Druckdateien aus Bambu Studio.
- **Sicherungen** (SD-Karte und USB-Stick), **Export und Import**, **Spoolman**, **Handys und Rechner**.
- **Töne und Darstellung:** Töne bei „fertig“ und „Fehler“ an oder aus, Lautstärke, eigene Töne vom USB-Stick; hell
  oder dunkel; **Wetter** (Ort für die Ruhe-Anzeige, Daten von Open-Meteo.com) und **Animation** passend zum Wetter;
  **Bildschirm aus** nach 15 Minuten bis 2 Stunden oder **Nie**.
- **Etikettendrucker:** Brother QL über USB oder ein anderer Drucker (etwa Dymo LabelWriter, Zebra, ein Drucker im
  Netz) mit Etikettenrolle oder A4-/US-Letter-Bogen wie am Rechner; bei Bögen **Beginnen bei Etikett**.
- **Katalog** der Filamente aktualisieren, **Drucker** hinzufügen und einstellen.
- Unten: WLAN, Land und Zeitzone, Bild drehen, Version und Updates, **Neu starten** und **Ausschalten**.

## 8. USB-Stick

Was die Station auf einen Stick schreibt, landet im Ordner `FilMaNH-Station`: Sicherungen, Export (JSON), Verlauf
(CSV), Belege (PDF). Lesen kann sie Druckdateien zum Prüfen, JSON-Exporte zum Einlesen (nur allein) und eigene Töne.

## 9. Nur am Rechner

Angebote und Rechnungen schreiben, Mahnen, Stornieren, Kunden anlegen und bearbeiten, Firma und Briefbogen, DATEV,
Quelldateien an Modelle hängen und in Bambu Studio öffnen. Die Station zeigt die Knöpfe dafür und sagt beim Antippen,
wo es geht: am gekoppelten Rechner oder – ohne Rechner – mit einem QR-Code zum kostenlosen FilMaNH für Mac und
Windows.
