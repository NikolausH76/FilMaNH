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

Gewählt wird bei der Einrichtung oben, später in den **Einstellungen** unter **Rechner und Handys** › **Hauptgerät**:

- **Diese Station:** Die Station verbindet sich selbst mit den Druckern, erfasst die Drucke und führt den Bestand. Ein
  Rechner ist nicht nötig. Handys koppeln sich mit der Station.
- **Rechner:** FilMaNH am Rechner ist das Hauptgerät, die Station zeigt und bearbeitet dessen Bestand. Am Rechner
  unter Einstellungen › Station **Station erlauben** einschalten, an der Station den Rechner wählen und den Code
  bestätigen.

Ist die Station das Hauptgerät, kann FilMaNH am Rechner sie trotzdem anzeigen (siehe
[Einstellungen › Station](README.md#15-einstellungen) im Handbuch für den Rechner).

### Ohne Display

Ist kein Bildschirm angeschlossen, läuft die Station ohne Oberfläche und ist selbst das Hauptgerät. Bedient wird sie mit
FilMaNH am Rechner (Mac oder Windows, ab Version 2.1.5).

1. Das Image auf die SD-Karte schreiben, Netzwerkkabel und Strom anschließen und ein paar Minuten warten.
2. In FilMaNH unter Einstellungen › Station auf **Station suchen** klicken. Sie steht dort als **neu, ohne Display**.
   Wird sie nicht gefunden, ihre **IP-Adresse** aus dem Router eintragen.
3. Auf **Einrichten** klicken, dann auf **Übertragen**. Ein Code ist nicht nötig, Sprache und Zeitzone kommen vom
   Rechner.
4. Für WLAN dort **WLAN wählen …** anklicken, danach das Kabel abziehen.

- Eine neue Station nimmt nur den ersten Rechner an, deshalb gleich nach dem Anschließen einrichten.
- **Rechner verloren:** Auf der SD-Karte im Laufwerk `bootfs` eine leere Datei `filmanh-neu-koppeln` anlegen und die
  Station starten. Sie nimmt dann einmal wieder einen Rechner an, ihre Daten bleiben.
- Holt sich die Station ihre Daten von einem Rechner als Hauptgerät, braucht sie ein Display.
- Wird ein Bildschirm angeschlossen, startet die Oberfläche von selbst.
- Waage, Etikettendrucker und NFC-Leser an der Station brauchen ein Display. Ohne geht das am Rechner oder Handy.

## 2. Start

Die Kacheln führen zu **Wiegen**, **Neue Spule**, **Etikett**, **Spulen**, **Drucker**, **Verlauf**, **Modelle**, **Projekte** und
– wenn Rechnungen eingerichtet sind – **Verkauf**. Oben stehen, wenn angeschlossen, Waage und Etikettendrucker; ein
Punkt zeigt, ob der gekoppelte Rechner verbunden ist (grün) oder nicht (rot). Rechts geht es zu den Einstellungen.
Das Symbol ganz rechts öffnet **Ausschalten** und **Neu starten**; erst ausschalten, dann den Stecker ziehen.
**… zu erledigen** sammelt, was ansteht: nicht gebuchte Drucke, Spulen ohne Preis, Abweichungen im AMS, fällige
Wartung und Filament, das getrocknet werden sollte.

**Startseite anpassen:** eine Kachel lange drücken, dann verschieben oder mit dem Minus ausblenden. Ausgeblendete
liegen unten und kommen mit einem Tipp zurück. **Zurücksetzen** stellt die gewohnte Anordnung wieder her, **Fertig**
beendet das Anpassen. Ebenso unter **Einstellungen › Anzeige und Wetter › Startseite**.

Die Uhr steht oben rechts auf jeder Seite. Nach drei Minuten ohne Berührung erscheint die Ruhe-Anzeige: laufende
Drucke groß, sonst Uhr und Wetter (Ort unter **Anzeige und Wetter**). Dahinter zeigt sie das Wetter als bewegtes Bild
– Sonne, Wolken, Nebel, Regen, Schnee, Gewitter – über einer Landschaft, die sich mit den Jahreszeiten ändert; vor
Weihnachten wird sie jeden Tag festlicher, an Silvester und Neujahr gibt es Feuerwerk. Mit gewähltem Ort steht unter
dem Datum, wie viele Meter Filament noch zu drucken sind bis zum Headquarter 49504; es zählt alles, was je gedruckt
wurde, danach geht es zurück nach Hause. Ohne laufenden Druck wird sie nach einer Stunde dunkel (**Bildschirm aus**
unter **Anzeige und Wetter**) und spart Strom, beim Touch Display 2 geht auch die Beleuchtung aus. Drucke schreibt die
Station weiter mit; Antippen weckt sie.

## 3. Wiegen und Spulen

- **Wiegen:** Spule auflegen, mit dem Scanner oder per **Spule wählen** bestimmen, **Übernehmen**. Die Station rechnet
  mit dem Leergewicht der Spule; fehlt es, steht das dort. Ohne Waage an der Station auf das Gewicht tippen und
  **Gewicht mit Spule** eintippen.
- **Neue Spule:** aus dem Katalog, per Strichcode (EAN) oder mit einem Shop-Link (Scanner oder Handy). Bei
  **Angebrochen** kommt das Gewicht von der Waage oder wird eingetippt, als **Gewicht mit Spule** oder **Rest jetzt**.
  Ein korrigiertes **Leergewicht** gilt auch für weitere Spulen dieses Filaments. Fehlt die Farbe im Katalog, auf
  **Andere Farbe** tippen. Später lässt sich die Farbe in der Spule mit dem Stift unter **Farbe** ändern.
- **Etikett:** druckt das Etikett einer Spule – auf einem Brother QL direkt oder auf dem Drucker, der unter
  **Etikettendrucker** gewählt ist. **Rest** druckt mit auf, wie viel gerade noch auf der Spule ist.
- **Spulen:** Bestand mit Suche, Filtern nach Zustand, Material, Hersteller und Lagerort, Archiv. Eine Spule zeigt
  Fotos und Buchungen; bearbeiten, als getrocknet markieren, archivieren und löschen geht dort. **Durchsichtig** unter
  **Filter** zeigt alle Spulen auf einer klaren Rolle, dann ist auch bei Papprollen zu sehen, wie viel noch drauf ist.

### NFC-Leser

Mit einem NFC-Leser erkennt die Station eine Spule an ihrem Aufkleber. Geeignet ist das Modul PN532 (V3) an der
Stiftleiste des Raspberry Pi. Am Modul Schalter 1 auf ON und Schalter 2 auf OFF stellen (I²C), die Station ausschalten
und vom Strom trennen, dann verbinden:

| PN532 | Raspberry Pi |
|---|---|
| VCC | Pin 1 (3,3 V, nicht 5 V) |
| SDA | Pin 3 |
| SCL | Pin 5 |
| GND | Pin 9 |

Das Raspberry Pi Touch Display 2 passt daneben: Sein Stromkabel kommt auf die äußere Reihe, Rot auf Pin 2 und Schwarz
auf Pin 6.

Danach in den **Einstellungen** unter **System** den **NFC-Leser** auf **An** stellen; darunter steht **verbunden**.
Steht dort **NFC-Leser hängt**, die Station ausschalten und kurz vom Strom trennen. Bleibt es dabei, die Kabel prüfen.

- **Lesen:** Aufkleber vor den Leser halten – die Spule öffnet sich. Beim Wiegen und beim Etikett wählt er die Spule.
- **Beschreiben:** In der Spule auf **NFC** tippen und den Aufkleber vor den Leser halten, bis **Aufkleber
  beschrieben** erscheint. Nötig ist ein NTAG215 oder größer. Der Inhalt ist derselbe wie mit den Handy-Apps
  (OpenSpool). Danach fragt die Station nach dem zweiten Aufkleber für die andere Seite; mit **Nur einer** bleibt es
  bei einem. Wie viele eine Spule hat, steht neben ihrem Gewicht. Antippen zeigt sie und löst sie wieder. Bei **Neue
  Spule** legt **Anlegen und NFC** die Spule an und beschreibt gleich den Aufkleber.
- **Unbekannter Aufkleber:** Unter **Welche Spule ist das?** eine Spule antippen, das ordnet ihn zu. Ein leerer
  Aufkleber wird gleich beschrieben.
- **Neue Original-Spule** (Bambu Lab, Snapmaker): **Neue Spule** und **NFC** antippen, dann die Spule vor den Leser
  halten. Hersteller, Material, Farbe und Füllmenge kommen vom eingebauten Chip. Danach fragt die Station nach der
  anderen Seite, denn jede Seite hat einen eigenen Chip. Eine unbekannte Spule einfach davorhalten geht auch: dann
  **Neue Spule anlegen** antippen.
- **Eingebaute Chips** lassen sich auch einer vorhandenen Spule zuordnen, aber nicht beschreiben. Das AMS von Bambu
  Lab erkennt nur die eigenen.
- **Bambu-Spulen am Snapmaker U1** mit Extended Firmware kommen von selbst in den richtigen Kopf, wenn die Station
  beide Seiten kennt.
- **Lösen:** In der Spule auf den Stift tippen, dann zweimal auf die Kennung des Aufklebers.

Ist der Rechner das Hauptgerät, braucht er zum Zuordnen und Beschreiben FilMaNH ab 2.1.1.

## 4. Drucker

Links steht der gewählte Drucker groß: Bild, laufender Druck mit Fortschritt und Restzeit, Spulen im AMS. Rechts
stehen alle Drucker, druckende zuerst; Antippen wählt einen anderen. **Details** führt zu AMS-Slots mit Spulen,
Innenlicht, Speicher des Druckers, Wartung und Einstellungen des Druckers. **Live-Bild** zeigt die Kamera, mit
derselben Auswahl am Rand. **Alle Drucker anzeigen** zeigt alle Live-Bilder auf einmal. **Druckdatei prüfen** sagt vor
dem Druck, ob die Spulen reichen und was er kostet – mit Dateien aus Bambu Studio oder OrcaSlicer am Rechner oder vom
USB-Stick.
Hat ein Drucker verschieden große Düsen, steht die Größe am Platz, z.B. „7 · ⌀ 0,6“.

**Vergrößern:** Mit zwei Fingern wird das Live-Bild größer, ein Finger verschiebt dann den Ausschnitt. Zweimal tippen holt
heran und wieder zurück. Genauso lässt sich jede andere Seite vergrößern. In der 3D-Ansicht dreht ein Finger das Modell,
zwei Finger zoomen und verschieben es.

Welche Drucker gehen und was am Drucker einzustellen ist, steht im Handbuch für den Rechner unter
[Snapmaker U1](README.md#snapmaker-u1) und [Weitere Drucker](README.md#weitere-drucker-experimentell). Bei manchen Marken
schaltet die Station für das Live-Bild die Kamera ein und danach wieder aus.

Der Verbrauch eines Drucks wird von selbst gebucht. Nur wenn keine Spule in Frage kommt, steht er unter **Offen** im
Verlauf und wartet auf die Wahl der Spule.

### Druckplan

**Druckplan** auf der Startseite zeigt je Drucker, was als Nächstes dran ist und ob das Filament eingelegt ist;
**Alle** zeigt den ganzen Plan. **Druck einplanen** führt zu **Druckdatei prüfen**: Datei wählen, dann **Einplanen**
mit **Anzahl**, **Fertig bis** und **Auftrag**. **Vormerken** legt einen Druck nur mit Namen ab. Ein Tipp auf einen
Druck legt ihn auf einen anderen passenden Drucker, hakt ihn ab, ändert oder entfernt ihn. Wie verteilt wird, steht
unter [Druckplan](README.md#8-druckplan) im Handbuch für den Rechner.

## 5. Verlauf, Modelle und Auswertung

- **Verlauf:** **Offen** zeigt, was noch nicht gebucht ist; **Alle** mit Suche, Filter (Zeitraum, Drucker, Ergebnis,
  Material), brutto/netto und CSV auf den USB-Stick.
- **Modelle:** der Katalog mit deinen Druckmodellen und ihren Vorschaubildern. Suchen oder nach **Favoriten**, **Will ich
  drucken**, **Filament reicht** und Sammlung filtern; ein Modell zeigt Dateien, Drucke, Kosten und Erfolgsquote,
  **Einplanen** legt es in den Druckplan. Hat eine 3D-Datei Fehler, steht das dabei, z.B. „3 Löcher“; repariert wird sie
  am Rechner. Umbenennen und zusammenführen geht hier, Modelle hinzufügen und ordnen am
  Rechner ([Modelle](README.md#11-modelle) im Handbuch für den Rechner).
- **Auswertung:** Kennzahlen, Kosten je Monat (Monat antippen: je Tag), wofür das Geld geht, Modelle, Farben, wann
  gedruckt wird, Abbruchgründe, Feuchte, Schätzung und Wirklichkeit, Lager – je Drucker filterbar.

## 6. Projekte und Verkauf

- **Projekte:** Kosten je Projekt aus Drucken und Zukaufteilen; anlegen, Arbeitszeit, Stückzahl und Aufschlag
  eintragen, abschließen.
- **Verkauf:** **Aufträge** nach Liefertermin mit Kennzahlen, Fertigung je Projekt, Lieferstand und Belegen; den
  **Status** von Hand setzen oder den Belegen folgen lassen. **Rechnungen** mit Offen, Überfällig und Eingegangen,
  **Zahlung eintragen**, als PDF auf den USB-Stick; **Angebote**, **Kunden** mit Aktivitäten, Ansprechpartnern und
  **Wiedervorlagen** zum Abhaken und **Umsatz** wie am Rechner. Ist die Station das Hauptgerät, legt sie fällige
  Serienrechnungen selbst an.
- **Artikel** (unter **Verkauf**): Bestand, Lagerplatz und Mindestbestand. **Bestand führen** schaltet das je Artikel ein,
  dann **Einlagern**, **Entnehmen** oder **Zählen**; der **Verlauf** hat **Rückgängig**. **Etikett** druckt das Schild fürs
  Fach, **Nachdrucken** plant den Druck ein. Das Etikett scannen öffnet den Artikel. Aufträge zeigen je Position, wie viel
  auf Lager liegt, wo, und was noch fehlt. Angelegt werden Artikel am Rechner.

## 7. Einstellungen

Links stehen die Bereiche mit ihrem aktuellen Stand, rechts wird gleich bedient:

- **Drucker** hinzufügen und einstellen.
- **Anzeige und Wetter:** hell oder dunkel, **Farben** (**Bunt** oder **Neutral** mit Symbolen und Karten ohne eigene
  Farbe), **Rollenart** (**Original** oder **Durchsichtig**), **Helligkeit** (Touch Display 2), **Bild um 180° drehen**; für die
  Ruhe-Anzeige **Wetter** (Ort, Daten von Open-Meteo.com), **Animation** passend zum Wetter und **Bildschirm aus** nach
  15 Minuten bis 2 Stunden oder **Nie**; mit **Auch beim Drucken** geht er auch während eines Drucks aus. **Startseite**
  › **Anpassen** und **Eigenes Logo** (vom USB-Stick oder in FilMaNH am Rechner unter **Einstellungen › Station**): Es
  steht in der Kopfzeile und in der Ruhe-Anzeige.
- **Töne** bei „fertig“ und „Fehler“ an oder aus, Lautstärke, Ausgabe, eigene Töne vom USB-Stick.
- **Kosten** und **Erfassung** gelten am Hauptgerät.
- **Etikettendrucker:** Brother QL über USB oder ein anderer Drucker (etwa Dymo LabelWriter, Zebra, ein Drucker im
  Netz) mit Etikettenrolle oder A4-/US-Letter-Bogen wie am Rechner; bei Bögen **Beginnen bei Etikett**.
- **Rechner und Handys:** **Hauptgerät** umstellen, gekoppelte Geräte, **Handy koppeln**. Nutzt FilMaNH am Rechner die
  Station als Hauptgerät, bringt es ihr die Druckdateien aus Bambu Studio und OrcaSlicer von selbst; sonst lässt sich
  dafür unter **Druckdateien vom Rechner** ein Rechner koppeln.
- **Daten:** **Sicherungen** (SD-Karte und USB-Stick, wenn die Station das Hauptgerät ist), **Export und Import**,
  **Spoolman**, **Katalog** der Filamente aktualisieren. Als Hauptgerät holt die Station den neuen Katalog einmal in der
  Woche selbst.
- **System:** WLAN, Land und Zeit, Sprache, **NFC-Leser**, Updates, **Neu starten** und **Ausschalten**.

## 8. USB-Stick

Was die Station auf einen Stick schreibt, landet im Ordner `FilMaNH-Station`: Sicherungen, Export (JSON), Verlauf
(CSV), Belege (PDF) und die Diagnose für eine Fehlermeldung (TXT, unter **Daten** › **Export und Import**). Lesen kann
sie Druckdateien zum Prüfen, JSON-Exporte zum Einlesen (wenn die Station das Hauptgerät ist), eigene Töne und
dein Logo.

## 9. Nur am Rechner

Angebote und Rechnungen schreiben, Mahnen, Stornieren, Kunden, Artikel und Aufträge anlegen und bearbeiten,
Lieferschein und Rechnung aus dem Auftrag, Ausgaben, Serienrechnungen, Steuer und Archiv, Firma und Briefbogen, DATEV,
Quelldateien an Modelle hängen und im Slicer öffnen, kaputte 3D-Modelle reparieren. Die Station zeigt die Knöpfe dafür und sagt beim Antippen, wo es
geht: am gekoppelten Rechner oder – ohne Rechner – mit einem QR-Code zum kostenlosen FilMaNH für Mac und Windows.
