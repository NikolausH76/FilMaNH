# FilMaNH für Android – Handbuch

*Deutsch · [English](../handbook/android.md) · [Handbuch für den Rechner](README.md)*

Mit der App hast du FilMaNH am Regal und am Drucker dabei: Spulen scannen, wiegen und einlegen, dem Druck zusehen,
Drucke buchen. Das Handy arbeitet mit FilMaNH auf deinem Rechner oder deiner Station zusammen, verschlüsselt und nur
im Heimnetz. Dort bleiben auch deine Daten.

1. [Installieren](#1-installieren)
2. [Koppeln](#2-koppeln)
3. [Drucker](#3-drucker)
4. [Verlauf](#4-verlauf)
5. [Spulen](#5-spulen)
6. [Neue Spule](#6-neue-spule)
7. [Scannen](#7-scannen)
8. [Verkauf](#8-verkauf)
9. [Einstellungen](#9-einstellungen)
10. [Widget](#10-widget)
11. [Häufige Fragen](#11-häufige-fragen)

---

## 1. Installieren

Du brauchst Android 9 oder neuer.

1. Lad auf dem Handy die
   **[FilMaNH-Android.apk](https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Android.apk)**, oder
   scann den QR-Code auf der [Startseite](../README.de.md#download).
2. Öffne die Datei. Beim ersten Mal fragt Android, ob der Browser Apps installieren darf. Erlaub es.
3. Tipp auf **Installieren**.

Updates: die neue APK genauso installieren. Kopplung und Einstellungen bleiben. Gibt es eine neue Version, steht oben in
der App **Neue App-Version … – zum Herunterladen tippen**.

## 2. Koppeln

<img src="bilder/android-start.png" width="240" alt="Start">

FilMaNH muss auf dem Rechner oder der Station laufen, und das Handy muss im selben WLAN sein.

1. Am Rechner: **Einstellungen › Handy › QR-Code zeigen**. Führt die Station den Bestand, dann dort: **Einstellungen ›
   Rechner und Handys › Handy koppeln**.
2. Auf dem Handy **Mit Rechner koppeln** antippen, den Code scannen und **Koppeln** bestätigen. Nach der Kamera fragt
   Android beim ersten Mal, erlaub sie. Die Kamera-App geht auch.

Erst einmal schauen? **Beispieldaten ansehen** zeigt die App mit erfundenen Spulen, ganz ohne Rechner. Was du dort
änderst, wird nicht gespeichert.

## 3. Drucker

<p>
  <img src="bilder/android-drucker.png" width="240" alt="Drucker">
  <img src="bilder/android-slot.png" width="240" alt="Slot">
  <img src="bilder/android-live.png" width="240" alt="Live-Bild">
  <img src="bilder/android-temperatur.png" width="240" alt="Temperatur">
  <img src="bilder/android-kameras.png" width="240" alt="Kameras">
</p>

Hier siehst du alle Drucker, was sie drucken und wie lange es noch dauert. Darunter liegen die Spulen im AMS, jede in
ihrer Farbe. Der geladene Slot ist markiert. Gestrichelt heißt: Da steckt Filament, aber FilMaNH weiß nicht, welche
Spule. Beim Snapmaker U1 stehen dort die vier Köpfe **T1** bis **T4**.

- **Kamera:** öffnet das **Live-Bild**.
- **Kameras:** zeigt alle Bilder zugleich, sobald es zwei Kameras gibt.
- **Temperaturen:** stehen unter dem laufenden Druck. Antippen zeigt die Kurven.
- **Glühbirne:** schaltet das Innenlicht.
- **Slot antippen:** Spule einlegen oder mit **Slot ist leer** herausnehmen. Passende Spulen stehen oben. Mit **Etikett
  scannen** geht es noch schneller.
- **Gut geworden?** erscheint nach einem fertigen Druck. **Ausschuss** zählt ihn als Fehldruck, ohne Antwort gilt er als
  gut.

Meldet der Drucker etwas anderes, als eingetragen ist, fragt die App **Welche Spule steckt drin?** Tipp einfach auf die
richtige Antwort, z.B. **#… steckt drin** oder **Ja, herausgenommen**. Mehr dazu unter
[Abgleich mit dem Drucker](README.md#abgleich-mit-dem-drucker).

**Nicht verbunden?** Tipp auf **Verbindung prüfen**. Die App sagt dir, woran es liegt und was hilft.

Ist ein Druck nicht gebucht, steht das ganz oben. Ein Tipp führt in den [Verlauf](#4-verlauf).

### Druckplan

<p>
  <img src="bilder/android-druckplan.png" width="240" alt="Druckplan">
  <img src="bilder/android-druckplan-druck.png" width="240" alt="Geplanter Druck">
</p>

**Druckplan** auf der Seite der Drucker zeigt, was als Nächstes dran ist, wann es fertig wäre und ob das Filament
eingelegt ist. Den nächsten Druck nennt dir auch die Mitteilung am Ende eines Drucks.

In einem Druck kannst du:

- ihn mit **Drucken auf** auf einen anderen Drucker legen
- **Anzahl**, **Fertig bis** und **Darf über Nacht laufen** ändern
- ihn **Als gedruckt abhaken** oder entfernen

**+** merkt einen Druck mit Namen vor. Druckdateien fügst du am Rechner oder an der Station hinzu.

### Modelle

<p>
  <img src="bilder/android-modelle.png" width="240" alt="Modelle">
  <img src="bilder/android-modell.png" width="240" alt="Modell">
</p>

**Modelle** auf der Seite der Drucker ist dein Katalog vom Rechner, mit Druckzeit, Gewicht und Kosten. **Favorit** und
**Will ich drucken** merken ein Modell, **Einplanen** setzt es in den Druckplan. Hinzufügen und ordnen geht am
[Rechner](README.md#11-modelle).

## 4. Verlauf

<p>
  <img src="bilder/android-verlauf.png" width="240" alt="Verlauf">
  <img src="bilder/android-druck.png" width="240" alt="Druck">
</p>

Alle deine Drucke, der neueste oben. **Nicht gebucht** zeigt die, deren Verbrauch noch nicht von den Spulen abgezogen
ist.

**Buchen:** Öffne den Druck, tipp bei jedem Filament auf **Spule wählen** und dann auf **Buchen**. Fehlt die
Druckdatei, trägst du mit **Verbrauch eintragen …** Spule und Gramm selbst ein. Ist unklar, wie der Druck ausging,
wählst du **Fertig gedruckt** oder **Abgebrochen …** mit der Schicht.

**Foto aufnehmen** und **Foto auswählen** legen ein Bild zum Druck. Tipp es an, um es groß zu sehen oder zu löschen.

### Projekte

<p>
  <img src="bilder/android-projekte.png" width="240" alt="Projekte">
  <img src="bilder/android-projekt.png" width="240" alt="Projekt">
</p>

**Projekte** oben im Verlauf fasst zusammengehörige Drucke zusammen, mit Kosten, Verkaufspreis und Fotos. **+** legt
eins an.

- **Drucke hinzufügen:** Drucke antippen, dann oben **Hinzufügen**. Das × nimmt einen wieder heraus.
- **Zukaufteil hinzufügen:** Schrauben, LEDs und was sonst noch hineingehört, mit Menge, Preis und Foto.
- **Bearbeiten:** Name, Kunde und Notiz, dazu **Arbeitszeit**, **Stück** und **Aufschlag** für den Verkaufspreis.
- **Abschließen** und **Projekt löschen** stehen unter **Mehr** (…). Die Drucke bleiben dabei erhalten.

Wie der Preis entsteht, steht unter [Projekte](README.md#10-projekte) im Handbuch für den Rechner.

## 5. Spulen

<p>
  <img src="bilder/android-spulen.png" width="240" alt="Spulen">
  <img src="bilder/android-spule.png" width="240" alt="Spule">
  <img src="bilder/android-spule-aktionen.png" width="240" alt="Spule: Aktionen">
</p>

Dein ganzer Bestand. Oben suchst du nach Nummer, Hersteller, Farbe oder Material, darunter filterst du, z.B. **Fast
leer** oder **Ohne Etikett**. Das Symbol neben **Spulen** sortiert nach Nummer, Rest oder Hersteller.

**Mehrere auf einmal:** Drück lange auf eine Spule und tipp dann die anderen an. Unter **Ändern** stehen Lagerort,
Etiketten, getrocknet, Kaufangaben und Archivieren.

Eine Spule zeigt Rest, Ort, Preis und jede Buchung. Das kannst du dort tun:

- **In Slot legen:** Drucker und Slot wählen.
- **Foto aufnehmen:** Gilt für alle Spulen dieses Filaments.
- **Heute getrocknet:** Setzt die Erinnerung ans Trocknen zurück.
- **Weitere Spule wie diese:** Für die nächste Rolle derselben Sorte.
- **Etikett drucken:** Auf dem Drucker, der am Rechner oder an der Station eingerichtet ist. Unter **Ohne Etikett**
  druckst du alle fehlenden auf einmal.
- **EAN scannen:** Merkt sich den Strichcode, damit die App die nächste Rolle erkennt.
- **Archivieren:** Für leere Spulen. **Zurückholen** macht es rückgängig.
- **Löschen …:** Für versehentlich angelegte Spulen, solange kein Druck auf sie gebucht ist.

Mit den Sternen bewertest du das Filament. Derselbe Stern noch einmal löscht die Bewertung.

### Wiegen

<img src="bilder/android-wiegen.png" width="240" alt="Wiegen">

Spule samt Rolle auf die Waage, Gewicht eintippen, fertig. Das Leergewicht zieht FilMaNH ab. Kennt es keins, trag es
zuerst unter **Bearbeiten** bei **Leere Spule** ein.

### Bearbeiten

<img src="bilder/android-bearbeiten.png" width="240" alt="Bearbeiten">

**Bearbeiten** oben rechts öffnet alle Angaben. Hersteller, Bezeichnung, Material, Farbe und Mindestbestand gelten für
alle Spulen dieser Sorte, der Rest nur für diese eine. Die Farbe wählst du aus der Farbbibliothek oder tippst sie als
Farbwert (#RRGGBB) ein, **+** fügt weitere für Verlaufsfilament hinzu.

Änderst du den Preis einer Spule, mit der du schon gedruckt hast, rechnet **Kosten bisheriger Drucke mit dem neuen Preis
rechnen** die alten Drucke neu.

### Einkauf

<img src="bilder/android-einkauf.png" width="240" alt="Einkauf">

Der Einkaufswagen über der Liste zeigt, was du nachkaufen solltest: was unter dem Mindestbestand liegt, was in den
nächsten vier Wochen ausgeht und was fast leer ist. **Teilen** gibt die Liste weiter. Sie geht auch ohne Verbindung,
praktisch im Laden.

### NFC-Aufkleber

<img src="bilder/android-aufkleber.png" width="240" alt="Aufkleber beschreiben">

Mit einem NFC-Aufkleber auf der Spule genügt es, das Handy dranzuhalten. Die Antenne sitzt meist mitten auf der
Rückseite. Ist NFC aus, bietet die App **Einschalten** an.

- **Beschreiben:** Tipp in der Spule auf **Aufkleber beschreiben** und halt den Aufkleber ans Handy, bis **Aufkleber
  beschrieben** erscheint.
- **Lesen:** Halt das Handy unter **Scannen** an den Aufkleber. Das klappt auch, wenn die App zu ist, nur entsperrt
  muss das Handy sein.
- **Unbekannter Aufkleber:** Die App zeigt, was darauf steht, und fragt **Welche Spule ist das?** Ein Tipp ordnet ihn
  zu.
- **Spulen mit Chip ab Werk:** Manche Hersteller, z.B. Prusament, bringen einen Chip im offenen Format OpenPrintTag
  an. Ist die Spule noch nicht im Bestand, legt **Neue Spule anlegen** sie an, mit Farbe, Füllmenge, Leergewicht und
  EAN vom Chip.
- **Entfernen:** In der Spule die Kennung des Aufklebers antippen, dann **Entfernen**.

Du brauchst Aufkleber vom Typ NTAG215 oder größer. FilMaNH schreibt im offenen Format OpenSpool, das auch andere
Programme lesen. Eine Spule kann mehrere Aufkleber haben, z.B. einen auf jeder Seite.

## 6. Neue Spule

<p>
  <img src="bilder/android-neue-spule.png" width="240" alt="Neue Spule">
  <img src="bilder/android-farbe.png" width="240" alt="Farbe">
</p>

Tipp unten rechts in der Spulenliste auf **+** und such dein Filament. Oben stehen die, die du schon hattest, darunter
der Katalog. Steht es nirgends, nimm **Eigenes Filament**. Preis, Lagerort und alles andere ist freiwillig. Dann
**Anlegen**.

**Nummer:** Leer gelassen nimmt FilMaNH die nächste. Für ein eigenes System trägst du sie selbst ein, auch die einer
leeren, archivierten Spule. Bei mehreren Spulen gilt sie für die erste.

Gleich danach kannst du **Aufkleber beschreiben** oder ein **Etikett drucken**, bei mehreren Spulen einen Aufkleber
nach dem anderen.

## 7. Scannen

Kamera drauf, den Rest macht die App. **Scannen** erkennt:

- **Etikett einer Spule:** öffnet sie.
- **Strichcode (EAN)** auf Rolle oder Karton: zeigt deine Spulen davon oder legt eine neue an. Tippst du lieber am
  großen Bildschirm, nimm **Am Rechner weitermachen**.
- **Etikett eines Artikels:** öffnet den [Artikel](#artikel) mit Bestand und Lagerplatz.
- **Link zu einem Shop:** **An den Rechner schicken** öffnet dort **Neue Spule**, und FilMaNH liest Name und Preis von
  der Seite.
- **NFC-Aufkleber:** siehe [NFC-Aufkleber](#nfc-aufkleber).
- **Kopplungs-Code:** koppelt mit dem Rechner.

## 8. Verkauf

<p>
  <img src="bilder/android-verkauf.png" width="240" alt="Verkauf">
  <img src="bilder/android-rechnung.png" width="240" alt="Rechnung">
</p>

**Verkauf** erscheint, sobald er am Rechner eingerichtet ist oder du Artikel mit Bestand hast. Oben steht, was offen,
überfällig und zu mahnen ist.

Eine Rechnung zeigt ihr PDF und was noch fehlt. **Teilen …** schickt sie weiter, die E-Rechnung steckt schon drin.
**Zahlung eintragen** schlägt den offenen Betrag vor, in der Skontofrist auch den mit Abzug. Ausstellen, mahnen und
stornieren geht nur am Rechner.

### Aufträge

<p>
  <img src="bilder/android-auftraege.png" width="240" alt="Aufträge">
  <img src="bilder/android-auftrag.png" width="240" alt="Auftrag">
</p>

Laufende Aufträge nach Liefertermin, überschrittene in Rot. Der Balken zeigt, wie viel geliefert ist, das Druckersymbol,
dass gerade gedruckt wird.

Im Auftrag siehst du Fertigung, Positionen, Lagerbestand und Belege und rufst den **Ansprechpartner** direkt an. Die
Fahne oben setzt den **Status** von Hand. **Status aus den Belegen** lässt ihn wieder mitlaufen. Anlegen und Belege
schreiben geht am Rechner.

Unter **Nacharbeit** hakst du die Schritte ab: Der Kreis gilt für alle Stück, ein Tipp auf die Zahl trägt nur einen
Teil ein. Welche Schritte es gibt, legst du am Rechner fest.

### Artikel

<p>
  <img src="bilder/android-artikel-liste.png" width="240" alt="Artikel">
  <img src="bilder/android-artikel.png" width="240" alt="Ein Artikel mit Bestand">
</p>

Wie viele liegen noch im Regal? Scann das Etikett oder such den Artikel in der Liste.

- **Einlagern** und **Entnehmen:** Menge mit **−** und **+** wählen, dann antippen. **Rückgängig** nimmt es zurück.
- **Zählen:** setzt den Bestand auf die gezählte Menge.
- **Lagerplatz:** antippen und ändern.
- **Nachdrucken:** zeigt, ob das Filament reicht. **Einplanen** legt den Druck in den [Druckplan](#druckplan).

Neue Artikel legst du am Rechner an.

### Kunden und Wiedervorlagen

<p>
  <img src="bilder/android-kunde.png" width="240" alt="Kunde">
  <img src="bilder/android-wiedervorlagen.png" width="240" alt="Wiedervorlagen">
</p>

**Kunden** hat Anschrift, Ansprechpartner, Umsatz und offene Beträge dabei. **Anrufen**, **E-Mail** und **Karte** führen
direkt hin. Nach einem Anruf aus der Akte bietet dir die App an, ihn festzuhalten.

**Aktivität festhalten** notiert einen Anruf, eine Mail, ein Treffen oder eine **Wiedervorlage**, die dich an einem
bestimmten Tag erinnert.

**Wiedervorlagen** sammelt sie von allen Kunden, **Fällig** und **Später**. Der Kreis hakt eine ab. Versehentlich? In
der Akte holst du sie mit dem Häkchen daneben (**Wieder offen**) zurück.

**In den Kalender** trägt Wiedervorlagen, Liefertermine und fällige Rechnungen in den Kalender deines Handys ein. Du
bestätigst den Eintrag dort, FilMaNH liest deinen Kalender nicht. Verschiebt sich ein Termin, tipp noch einmal darauf
und lösch den alten Eintrag.

## 9. Einstellungen

<img src="bilder/android-einstellungen.png" width="240" alt="Einstellungen">

Das Zahnrad oben rechts.

- **Darstellung:** System, Hell oder Dunkel, **Hintergrundbild** ein oder aus.
- **Sprache:** Sieben zur Wahl. Ein Tipp öffnet die Einstellungen von Android.
- **Rechner:** Verbindung und Version. **Neu koppeln** wechselt den Rechner, **Trennen** hebt die Kopplung auf.
- **Mitteilungen:** Während eines Drucks siehst du Fortschritt und Ende. Ist er fertig, antwortest du gleich in der
  Mitteilung mit **Gut** oder **Ausschuss**. Dazu kommen Störungen mit dem Grund, **Gleich Pause** und was du am Rechner
  unter Einstellungen › **Mitteilungen** sonst noch fürs Handy einschaltest.
- **Mitteilungen auch bei geschlossener App:** Ab Werk aus. Eingeschaltet kommen sie sofort an, über die freie App
  ntfy: laden, Thema kopieren, in ntfy auf **+** tippen und einsetzen. Verschickt werden nur Druckername und Anlass,
  bei Spulen auch Nummer und Filament, nie der Name des Drucks, über ntfy.sh. **Gut** und **Ausschuss** gibt es dort
  nicht. Der Schalter gilt für alle Handys an diesem Rechner.
- **Handbuch**, **Fehler melden** und **FilMaNH unterstützen** (Ko-fi).

## 10. Widget

Das Widget **Drucke** zeigt bis zu drei laufende Drucke mit Fortschritt und Ende auf dem Startbildschirm. Halt eine
freie Stelle gedrückt, dann **Widgets** › **FilMaNH** › **Drucke**.

Android frischt es etwa alle 30 Minuten auf. Öffnest du die App, ist es sofort aktuell. Ohne Verbindung steht der letzte
Stand mit Uhrzeit da.

## 11. Häufige Fragen

**„Rechner nicht erreichbar“?** Läuft FilMaNH, und ist das Handy im selben WLAN? Bis die Verbindung steht, zeigt die
App den letzten Stand.

**Windows-PC?** Oft blockiert die Firewall. Klick am Rechner unter **Einstellungen › Handy** bei **Windows-Firewall**
auf **Freigeben**.

**„App und FilMaNH auf dem Rechner passen nicht zusammen“?** Bring beide auf die neueste Version.

**Geht das auch unterwegs?** Nein. Die App spricht nur in deinem Heimnetz mit dem Rechner, ins Internet geht nichts. Nur
Mitteilungen über ntfy erreichen dich auch draußen, wenn du das einschaltest.

**Warum nicht aus Google Play?** Die App kommt zuerst als Datei zum Installieren. Google Play ist geplant.

**Keine Mitteilung „Druck fertig“?** Android beendet die Anzeige nach höchstens sechs Stunden am Tag und wenn es die App
schließt. Öffne sie, dann geht es weiter.

**Mehrere Handys?** Ja, jedes wird einzeln gekoppelt.
