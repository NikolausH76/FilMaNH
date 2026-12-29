# FilMaNH Station – Handbuch

*Deutsch · [English](../handbook/station.md) · [Handbuch für den Rechner](README.md)*

Die FilMaNH Station steht neben deinen Druckern: ein Touch-Display, auf Wunsch mit Waage, Etikettendrucker und
NFC-Leser. Sie arbeitet allein oder zusammen mit FilMaNH am Rechner. Image, Gehäuse und Teileliste findest du unter
[FilMaNH-Station](https://github.com/NikolausH76/FilMaNH-Station/blob/main/README.de.md).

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

Bei der Einrichtung entscheidest du, wer den Bestand führt:

- **Diese Station:** Sie verbindet sich selbst mit den Druckern und bucht jeden Druck. Einen Rechner brauchst du nicht,
  und er darf aus sein.
- **Rechner:** FilMaNH am Rechner führt den Bestand, die Station zeigt und bearbeitet ihn. Schalte dafür am Rechner
  unter Einstellungen › Station **Station erlauben** ein, wähl an der Station den Rechner und bestätige den Code.

Umstellen kannst du das später in den **Einstellungen** unter **Rechner und Handys** › **Hauptgerät**. Führt die
Station, kannst du FilMaNH am Rechner trotzdem benutzen wie gewohnt, siehe [Station als
Hauptgerät](README.md#station-als-hauptgerät).

### Ohne Display

Die Station läuft auch ohne Bildschirm. Sie führt dann den Bestand, und du bedienst sie mit FilMaNH am Rechner (ab
Version 2.1.5).

1. Schreib das Image auf die SD-Karte, steck Netzwerkkabel und Strom an und warte ein paar Minuten.
2. Klick in FilMaNH unter Einstellungen › Station auf **Station suchen**. Sie heißt dort **neu, ohne Display**. Taucht
   sie nicht auf, trag ihre **IP-Adresse** aus dem Router ein.
3. Klick auf **Einrichten**, dann auf **Übertragen**.
4. Möchtest du WLAN, wähl es dort mit **WLAN wählen …** und zieh danach das Kabel ab.

Eine neue Station nimmt nur den ersten Rechner an, richte sie also gleich nach dem Anschließen ein.

**Rechner verloren?** Leg auf der SD-Karte im Laufwerk `bootfs` eine leere Datei `filmanh-neu-koppeln` an und starte die
Station. Sie nimmt dann einmal einen neuen Rechner an. Ihre Daten bleiben.

Waage, Etikettendrucker und NFC-Leser an der Station brauchen ein Display. Schließt du später eins an, startet die
Oberfläche von selbst.

## 2. Start

Von hier geht es überall hin: **Drucker**, **Druckplan**, **Spulen**, **Wiegen**, **Neue Spule**, **Etikett**,
**Verlauf**, **Modelle**, **Projekte**, **Auswertung**, **Verkauf** und **Hilfe**. **Verkauf** erscheint, sobald er am
Rechner eingerichtet ist.

**… zu erledigen** sammelt, was auf dich wartet: Drucke ohne Spule, Abweichungen im AMS, fällige Wartung oder
Filament, das getrocknet werden sollte.

Oben siehst du Waage und Etikettendrucker, wenn sie angeschlossen sind. Der Punkt zeigt den gekoppelten Rechner: grün
verbunden, rot nicht. Ganz rechts liegt der Aus-Knopf. **Schalt die Station immer erst dort aus**, bevor du den Stecker
ziehst.

**Startseite anpassen:** Halt eine Kachel gedrückt. Dann kannst du Kacheln verschieben, mit dem Minus ausblenden und
unten wieder dazuholen. Statt des Schriftzugs kann dein eigenes Logo oben stehen, siehe
[Einstellungen](#7-einstellungen).

**Ruhe-Anzeige:** Nach drei Minuten ohne Berührung zeigt die Station Uhr, Wetter und laufende Drucke. Das Modell
wächst dabei mit dem Druck. Die Landschaft dahinter folgt dem echten Wetter, der Tageszeit und den Jahreszeiten.
Abends geht im Haus das Licht an, um 23:30 Uhr geht es aus. An Festtagen passiert draußen etwas, passend zu deinem
Land: Feuerwerk an Silvester, der Hase zu Ostern, Kürbisse an Halloween und einiges mehr. Unter dem Datum siehst du,
wie viele Meter Filament dir noch bis zum Headquarter 49504 fehlen. Alles, was du je gedruckt hast, zählt mit. An
vielen Tagen steht dort im Wechsel, was gerade irgendwo auf der Welt gefeiert wird. Unten rechts stehen Auslastung und
Temperatur des Raspberry Pi und der freie Platz auf Karte und USB-Speicher.

Druckt nichts, geht der Bildschirm nach einer Stunde aus. Antippen weckt ihn. Mitgeschrieben wird die ganze Zeit.

## 3. Wiegen und Spulen

- **Wiegen:** Spule auflegen, scannen oder mit **Spule wählen** aussuchen, **Übernehmen**. Das Leergewicht zieht die
  Station selbst ab. Ohne Waage tippst du auf das Gewicht und gibst es ein.
- **Neue Spule:** Aus dem Katalog, per Strichcode oder Shop-Link. Bei **Angebrochen** kommt das Gewicht von der Waage
  oder aus deiner Eingabe. Fehlt die Farbe im Katalog, tipp auf **Andere Farbe**.
- **Etikett:** Druckt das Etikett einer Spule, mit **Rest** auch, was gerade noch drauf ist.
- **Spulen:** Dein ganzer Bestand mit Suche und Filtern. In einer Spule kannst du sie bearbeiten, als getrocknet
  markieren, archivieren oder löschen. Mit **Auswählen** änderst du mehrere auf einmal: Lagerort, Etiketten, getrocknet,
  Archiv, Händler und Preis.

### NFC-Leser

Mit einem NFC-Leser erkennt die Station eine Spule, sobald du sie davorhältst. Du brauchst das Modul PN532 (V3) und vier
Kabel:

1. Am Modul Schalter 1 auf ON und Schalter 2 auf OFF stellen (I²C).
2. Die Station ausschalten und vom Strom trennen.
3. Die Kabel an die Stiftleiste des Raspberry Pi stecken:

   | PN532 | Raspberry Pi |
   |---|---|
   | VCC | Pin 1 (3,3 V, nicht 5 V) |
   | SDA | Pin 3 |
   | SCL | Pin 5 |
   | GND | Pin 9 |

4. Einschalten und in den **Einstellungen** unter **System** den **NFC-Leser** auf **An** stellen. Darunter steht dann
   **verbunden**.

Das Raspberry Pi Touch Display 2 passt daneben: Sein Stromkabel kommt auf die äußere Reihe, Rot auf Pin 2, Schwarz auf
Pin 6. Steht irgendwann **NFC-Leser hängt** da, schalte die Station aus und trenne sie kurz vom Strom. Hilft das nicht,
prüf die Kabel.

**So benutzt du ihn:**

- **Lesen:** Aufkleber davorhalten, die Spule öffnet sich. Beim Wiegen und beim Etikett wird sie gleich ausgewählt.
- **Beschreiben:** In der Spule auf **NFC** tippen und den Aufkleber davorhalten, bis **Aufkleber beschrieben**
  erscheint. Er muss ein NTAG215 oder größer sein. Danach kannst du einen zweiten für die andere Seite beschreiben.
  **Anlegen und NFC** macht beides in einem Zug.
- **Unbekannter Aufkleber:** Tipp unter **Welche Spule ist das?** auf die richtige Spule.
- **Original-Spulen von Bambu Lab und Snapmaker** haben schon einen Chip. Tipp auf **Neue Spule** und **NFC** und
  halte sie davor, erst die eine, dann die andere Seite. Hersteller, Material, Farbe und Füllmenge kommen vom Chip.
- **Aufkleber lösen:** In der Spule auf den Stift, dann zweimal auf die Kennung des Aufklebers tippen.

Bambu-Spulen erkennt auch ein Snapmaker U1 mit Extended Firmware: Kennt die Station beide Seiten, landen sie von
selbst im richtigen Kopf. Das AMS von Bambu Lab erkennt dagegen nur eigene Chips, keine Aufkleber.

Prusament und andere Spulen mit OpenPrintTag haben eine andere Art Chip, die dieses Modul nicht lesen kann. Nimm dafür
dein Handy.

Führt der Rechner den Bestand, braucht er für NFC FilMaNH ab 2.1.1.

## 4. Drucker

Der gewählte Drucker steht groß links, mit laufendem Druck, Restzeit und den Spulen im AMS. Rechts wechselst du zu den
anderen. **Alle Drucker anzeigen** zeigt alle Live-Bilder nebeneinander, auch die deiner eigenen Kameras.

- **Live-Bild:** Was die Kamera sieht. Bei manchen Marken schaltet die Station sie dafür ein und danach wieder aus.
- **Temperatur:** Beim laufenden Druck stehen Düse, Bett und Kammer. Antippen zeigt die Kurven.
- **Gut geworden?** fragt die Station nach einem fertigen Druck. **Ausschuss** zählt ihn als Fehldruck, ohne Antwort
  gilt er als gut.
- **Details:** Slots, Innenlicht, Speicher, Wartung und die Einstellungen des Druckers.
- **Nicht verbunden?** Unter **Details** steht, woran es liegt und was hilft. Einen neuen Zugangscode gibst du gleich
  dort ein.
- **Druckdatei prüfen:** Reicht das Filament, und was kostet der Druck? Die Datei kommt vom Rechner oder vom USB-Stick.

**Mit den Fingern:** Zwei Finger vergrößern jede Seite, auch das Live-Bild, ein Finger verschiebt sie dann. Zweimal
tippen holt heran und wieder zurück. In der 3D-Ansicht dreht ein Finger das Modell, zwei zoomen und verschieben.

Der Verbrauch wird nach jedem Druck von selbst gebucht. Findet die Station keine passende Spule, wartet der Druck im
Verlauf unter **Offen** auf dich.

Welche Drucker gehen und was du an ihnen einstellst, steht im Handbuch für den Rechner unter
[Snapmaker U1](README.md#snapmaker-u1) und [Weitere Drucker](README.md#weitere-drucker-experimentell).

### Druckplan

**Druckplan** zeigt je Drucker, was als Nächstes dran ist und ob das Filament schon eingelegt ist. **Alle** zeigt den
ganzen Plan.

**Druck einplanen** beginnt mit der Druckdatei, danach wählst du **Anzahl**, **Fertig bis** und **Auftrag**.
**Vormerken** legt einen Druck erst einmal nur mit Namen ab. Tipp auf einen Druck, um ihn auf einen anderen Drucker zu
legen, abzuhaken oder zu ändern. Wie FilMaNH verteilt, steht unter [Druckplan](README.md#8-druckplan).

## 5. Verlauf, Modelle und Auswertung

- **Verlauf:** **Offen** zeigt, was noch nicht gebucht ist, **Alle** den Rest mit Suche und Filtern. **CSV** landet
  auf dem USB-Stick.
- **Modelle:** Dein [Modellkatalog](README.md#11-modelle) mit Druckzeit, Gewicht und Kosten. Du kannst Modelle merken
  und mit **Einplanen** in den Druckplan setzen. Hat ein Modell Fehler, steht es dabei, z.B. **3 Löcher**. Hinzufügen,
  ordnen und reparieren geht am Rechner.
- **Auswertung:** Kosten je Monat, wofür das Geld geht, Farben, Fehldrucke und mehr. Tipp auf einen Monat, um ihn Tag
  für Tag zu sehen.

## 6. Projekte und Verkauf

**Projekte** kannst du hier anlegen, mit Arbeitszeit, Stückzahl und Aufschlag versehen und abschließen.

**Verkauf** zeigt, was gerade läuft:

- **Aufträge** nach Liefertermin, mit Fertigung, Lieferstand und dem, was auf Lager liegt
- **Rechnungen** mit offenen und überfälligen Beträgen. **Zahlung eintragen** geht hier, das PDF kommt auf den
  USB-Stick.
- **Angebote**, **Kunden** mit ihren **Wiedervorlagen** und **Umsatz**
- **Artikel** mit Bestand und Lagerplatz

Steht im Auftrag **Nacharbeit**, öffnet **Abhaken** die Schritte in groß: **Alle** hakt das Ganze ab, **+** und **−**
zählen Stück für Stück. Welche Schritte es gibt, legst du am Rechner fest.

### Artikel

Tipp auf Verkauf › **Artikel** oder scann das Etikett am Regal. Mit **Einlagern** und **Entnehmen** änderst du den
Bestand, mit **Zählen** setzt du ihn auf die gezählte Menge. **Rückgängig** im **Verlauf** nimmt eine Buchung zurück.
**Lagerplatz** und **Mindestbestand** änderst du mit einem Tipp darauf, **Etikett** druckt eins.

Wird es knapp, steht der Artikel unter **Nachdrucken**. **Einplanen** legt den Druck in den Druckplan. Neue Artikel
legst du am Rechner an, dort verknüpfst du sie auch mit ihrer Druckdatei, siehe [Bestand und
Lagerplatz](README.md#bestand-und-lagerplatz).

## 7. Einstellungen

Links stehen die Bereiche, rechts stellst du ein:

- **Drucker:** hinzufügen und einstellen, dazu eigene Netzwerkkameras.
- **Mitteilungen:** Je Anlass, ob Rechner und Handy sich melden, und **Auch bei geschlossener Handy-App** über ntfy.
  Mehr dazu unter [Mitteilungen](README.md#mitteilungen).
- **Anzeige und Wetter:** Startseite, eigenes Logo, hell oder dunkel, **Farben** bunt oder neutral, **Rollenart**
  original oder durchsichtig, Helligkeit (Touch Display 2) und **Bild um 180° drehen**. Für die Ruhe-Anzeige: dein Ort
  fürs Wetter (Daten von Open-Meteo.com), die Animation und wann der **Bildschirm aus** geht, auf Wunsch **Auch beim
  Drucken**.
- **Töne:** für „fertig“ und „Fehler“, auch eigene vom USB-Stick.
- **Kosten** und **Erfassung:** gelten am Hauptgerät. Unter **Erfassung** stehen auch **Ruhezeit** und **Zeit zum
  Wechseln** für den Druckplan.
- **Etikettendrucker:** ein Brother QL über USB oder ein anderer, etwa Dymo LabelWriter, Zebra oder ein Drucker im
  Netzwerk. Bei Bögen legst du mit **Beginnen bei Etikett** fest, wo es losgeht.
- **Rechner und Handys:** **Hauptgerät**, gekoppelte Geräte und **Handy koppeln**. Unter **Druckdateien vom Rechner**
  koppelst du einen Rechner, der der Station die Dateien aus Bambu Studio und OrcaSlicer schickt. Ist FilMaNH dort schon
  mit ihr verbunden, macht es das von selbst.
- **Daten:** **Sicherungen**, **Export und Import**, **Spoolman** und der Filament-**Katalog**.
- **System:** WLAN, Land und Zeit, Sprache, **NFC-Leser**, Updates, **Neu starten** und **Ausschalten**.

Das eigene Logo (PNG, JPG, WebP oder SVG) kommt **Vom USB-Stick** oder aus FilMaNH am Rechner unter Einstellungen ›
Station. Vom Rechner geht das nur, wenn die Station das Hauptgerät ist.

## 8. USB-Stick

Alles, was die Station auf einen Stick schreibt, landet im Ordner `FilMaNH-Station`: Sicherungen, Export, Spulen und
Verlauf (CSV), Belege (PDF) und die Diagnose für eine Fehlermeldung.

Lesen kann sie vom Stick Druckdateien zum Prüfen, Spulenlisten (CSV), eigene Töne, dein Logo und, als Hauptgerät, einen
Export. Eine Spulenliste übernimmst du unter Einstellungen › Daten › **Export und Import**, mit Vorschau und Zuordnung
der Spalten wie in FilMaNH am Rechner.

## 9. Nur am Rechner

Einiges braucht Tastatur und Platz und geht deshalb nur mit FilMaNH am Rechner:

- Angebote und Rechnungen schreiben, mahnen, stornieren
- Kunden, Artikel und Aufträge anlegen und bearbeiten
- Ausgaben, Serienrechnungen, Steuer, Archiv und DATEV
- Firma und Briefbogen einrichten
- Modelle hinzufügen, reparieren und im Slicer öffnen

Tippst du an der Station auf so einen Knopf, sagt sie dir, wo es weitergeht. Hast du noch kein FilMaNH am Rechner,
zeigt sie einen QR-Code zum kostenlosen Download für Mac und Windows.
