# FilMaNH für Android – Handbuch

*Deutsch · [English](../handbook/android.md) · [Handbuch für den Rechner](README.md)*

Die Android-App arbeitet mit FilMaNH auf deinem Rechner zusammen: Spulen scannen, in Slots legen, wiegen,
fotografieren und bearbeiten, Drucke ansehen und buchen. Die Daten bleiben auf dem Rechner. Das Handy verbindet sich nur im Heimnetz mit ihm,
verschlüsselt.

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

- Android 9 oder neuer.
- Auf dem Handy **[FilMaNH-Android.apk](https://github.com/NikolausH76/FilMaNH/releases/latest/download/FilMaNH-Android.apk)** laden – oder den QR-Code auf der
  [Startseite](../README.md#download) mit dem Handy scannen.
- Die Datei öffnen. Beim ersten Mal fragt Android, ob der Browser bzw. die Dateien-App Apps installieren darf:
  erlauben, dann **Installieren**.
- Updates: die neue APK genauso installieren. Kopplung und Einstellungen bleiben erhalten. Die App zeigt unter der
  Kopfzeile **Neue App-Version … – zum Herunterladen tippen**, sobald FilMaNH am Rechner zu einer neueren App gehört
  (auch in den Einstellungen: **App-Version … herunterladen**). Antippen lädt die APK im Browser. Die App selbst geht
  dafür nicht ins Internet – sie erfährt es vom Rechner.

Voraussetzungen am Rechner: FilMaNH läuft (das Fenster darf geschlossen sein). Handy und Rechner sind im selben
WLAN.

## 2. Koppeln

<img src="bilder/android-start.png" width="240" alt="Start">

1. Am Rechner in FilMaNH: **Einstellungen › Handy › QR-Code zeigen**.
2. Auf dem Handy **Mit Rechner koppeln** antippen, den Code scannen und **Koppeln** bestätigen. Beim ersten Mal fragt
   Android nach der Kamera: erlauben.

Ist die Station das Hauptgerät, steht der QR-Code dort: **Einstellungen › Rechner und Handys › Handy koppeln**.

Den Code kann auch die Kamera-App des Handys lesen; der Link öffnet FilMaNH direkt zum Bestätigen.

**Beispieldaten ansehen** zeigt die App ohne Rechner mit erfundenen Spulen; Änderungen werden nicht gespeichert.

## 3. Drucker

<p>
  <img src="bilder/android-drucker.png" width="240" alt="Drucker">
  <img src="bilder/android-slot.png" width="240" alt="Slot">
  <img src="bilder/android-live.png" width="240" alt="Live-Bild">
</p>

Alle Drucker mit Bild, Verbindung und laufendem Druck mit Schicht und Restzeit. Darunter jedes AMS als Bild: jede
Spule in ihrer Farbe im Fenster, der geladene Slot markiert, ein Slot mit Filament, aber ohne zugeordnete Spule
gestrichelt; unter jedem Fenster die Nummer der Spule bzw. das gemeldete Material. Dazu Feuchte und Temperatur (beim
Trocknen die Restzeit), dann die externe Spule (bei zwei Düsen wie an H2D und H2C mit links/rechts).
Beim Snapmaker U1 stehen statt eines AMS die vier **Köpfe** als Kacheln **T1** bis **T4**, jeder mit seiner Spule.
Hat ein Drucker verschieden große Düsen, steht die Größe am Platz, z.B. „7 · ⌀ 0,6“.

Ist der Drucker verbunden, öffnet die Kamera auf seiner Karte das **Live-Bild**; die Glühbirne schaltet das
Innenlicht, auch im Live-Bild. Sind Drucke nicht gebucht, steht oben **1 Druck nicht gebucht** bzw. **… Drucke nicht
gebucht** – ein Tipp öffnet den [Verlauf](#4-verlauf).

Ein Slot öffnet **Welche Spule steckt in diesem Slot?** mit der zugeordneten Spule; **Slot ist leer** nimmt sie
heraus. Unter **Spule einlegen** stehen passende Spulen oben (gleiches Material wie im Slot gemeldet, dann noch
nirgends eingelegte), mit Suche – oder **Etikett scannen** und die Spule über ihren QR-Code wählen (auch eine EAN,
wenn sie zu genau einer Spule gehört).

Passt ein Slot nicht zur Meldung des Druckers, steht ein Hinweis auf der Karte des Druckers, solange er verbunden ist
– wie am Rechner (siehe [Abgleich mit dem Drucker](README.md#abgleich-mit-dem-drucker)): Er fragt **Welche Spule
steckt drin?** und zeigt, was FilMaNH zugeordnet hat und was der Drucker meldet. Die Knöpfe sind die Antworten: **#…
steckt drin**, **Andere Spule …**, **Spule wählen …**, **Ja, herausgenommen** oder **Steckt noch drin**.

### Druckplan

<p>
  <img src="bilder/android-druckplan.png" width="240" alt="Druckplan">
  <img src="bilder/android-druckplan-druck.png" width="240" alt="Geplanter Druck">
</p>

**Druckplan** auf der Seite der Drucker zeigt je Drucker, was als Nächstes dran ist, wann es fertig wäre und ob das
Filament eingelegt ist. Unter jedem Drucker steht der nächste Druck auch direkt auf seiner Karte, und die Mitteilung
am Druckende nennt ihn.

Ein Druck lässt sich mit **Drucken auf** auf einen anderen passenden Drucker legen, mit **Als gedruckt abhaken**
erledigen oder entfernen. **Bearbeiten** ändert **Anzahl**, **Fertig bis** und **Darf über Nacht laufen** und zeigt
gleich, wann der Druck dann dran wäre. **+** merkt einen Druck nur mit Namen vor. Druckdateien fügst du am Rechner
oder an der Station hinzu (siehe [Druckplan](README.md#8-druckplan)).

### Modelle

<p>
  <img src="bilder/android-modelle.png" width="240" alt="Modelle">
  <img src="bilder/android-modell.png" width="240" alt="Modell">
</p>

**Modelle** auf der Seite der Drucker zeigt den Katalog vom Rechner. Tippe auf ein Modell, um Druckzeit, Gewicht,
Kosten und Dateien zu sehen. **Favorit** und **Will ich drucken** merken es, **Einplanen** setzt eine geslicte Datei
in den Druckplan; bei mehreren Dateien oder Platten wählst du, welche. Hinzufügen und Ordnen geht am Rechner (siehe
[Modelle](README.md#11-modelle)).

## 4. Verlauf

<p>
  <img src="bilder/android-verlauf.png" width="240" alt="Verlauf">
  <img src="bilder/android-druck.png" width="240" alt="Druck">
</p>

Alle Drucke, neueste zuerst, mit Vorschaubild, Drucker, Start, Dauer, Verbrauch und Kosten. **Nicht gebucht** zeigt
nur die, deren Verbrauch noch nicht von den Spulen abgezogen ist; die Zahl steht auch am Tab.

Ein Druck zeigt Bild, Drucker, Start, Dauer, **Zustand**, **Verbrauch**, Kosten, Notiz und die **Filamente** mit ihrer
Spule. Ist er nicht gebucht, steht bei jedem Filament ohne bekannte Spule **Spule wählen** – vorbelegt nur mit der
Spule, die beim Druck festgehalten wurde oder schon zum Druckende im Slot steckte. Dann **Buchen**. Ist der Ausgang
unklar oder fehlt die Druckdatei, geht das nur am Rechner bzw. an der Station.

**Foto aufnehmen** oder **Foto auswählen** legt ein Foto zum Druck ab; antippen zeigt es groß, dort **Foto löschen**.

### Projekte

<p>
  <img src="bilder/android-projekte.png" width="240" alt="Projekte">
  <img src="bilder/android-projekt.png" width="240" alt="Projekt">
</p>

**Projekte** oben im Verlauf zeigt deine Projekte wie am Rechner (siehe [Projekte](README.md#10-projekte)), mit Kunde,
Zahl der Drucke, Gramm und Kosten. **+** legt eins an.

Ein Projekt zeigt Kunde und Notiz, seine Drucke und Zukaufteile, die **Gesamtkosten**, den **Verkaufspreis** mit
Rechenweg und die Fotos.

- **Drucke hinzufügen:** die Drucke antippen, dann oben **Hinzufügen**. Das × nimmt einen Druck wieder heraus.
- **Zukaufteil hinzufügen:** Name, Menge, Stückpreis und **Mit Aufschlag**. Ein Tipp auf ein Teil öffnet es zum
  Ändern; dort nimmst du auch Fotos dazu auf.
- **Bearbeiten:** Name, Kunde und Notiz, für den Verkaufspreis **Arbeitszeit**, **Stück** und **Aufschlag**. Bleibt
  der Aufschlag leer, gilt die Vorgabe aus den Einstellungen am Rechner bzw. an der Station; dort steht auch der
  Stundensatz.
- **Mehr** (…): **Abschließen** bzw. **Wieder öffnen** und **Projekt löschen** – die Drucke bleiben.

Gehört ein Druck zu einem Projekt, steht es auch beim Druck; ein Tipp darauf öffnet es.

## 5. Spulen

<p>
  <img src="bilder/android-spulen.png" width="240" alt="Spulen">
  <img src="bilder/android-spule.png" width="240" alt="Spule">
  <img src="bilder/android-spule-aktionen.png" width="240" alt="Spule: Aktionen">
</p>

Suche nach Nummer, Hersteller, Farbe, Material und Bezeichnung; Filter **Im Bestand**, **Fast leer**, **Ohne
Etikett** und **Archiv**; unter **Ohne Etikett** druckt **Etiketten drucken (…)** alle auf einmal. Das Symbol rechts neben **Spulen** sortiert nach Nummer, Rest oder Hersteller.

Eine Spule zeigt Rest, Füllung, leere Spule, Ort, wann sie zuletzt gewogen und getrocknet wurde, Preis, Händler,
Kaufdatum, Öffnungsdatum, Charge und Notiz, dazu den **Verlauf** aller Buchungen. Die Sterne bewerten das Filament;
derselbe Stern noch einmal löscht die Bewertung. Darunter:

- **In Slot legen** – Drucker und Slot wählen.
- **Wiegen** – siehe unten.
- **Foto aufnehmen** – das Foto gilt für alle Spulen dieses Filaments; **Foto entfernen** nimmt es wieder weg.
- **Heute getrocknet** – setzt die Feuchte-Zeit zurück.
- **Weitere Spule wie diese** – neue Spule desselben Filaments.
- **Etikett drucken** – auf dem Etikettendrucker am Rechner bzw. an der Station (Brother QL per USB).
- **EAN scannen** – Strichcode der Spule merken; eine EAN antippen entfernt sie.
- **Archivieren** – Spule ablegen; eine archivierte holt **Zurückholen** zurück.
- **Löschen …** – versehentlich angelegte Spule entfernen; geht nur ohne gebuchte Drucke.

### Wiegen

<img src="bilder/android-wiegen.png" width="240" alt="Wiegen">

Spule samt Rolle wiegen und das Gewicht eintippen. FilMaNH zieht das Leergewicht ab und zeigt den Rest gleich an.
Ohne Leergewicht geht das nicht – dann unter **Bearbeiten** bei **Leere Spule** eintragen.

### Bearbeiten

<img src="bilder/android-bearbeiten.png" width="240" alt="Bearbeiten">

**Bearbeiten** oben rechts. Hersteller, Bezeichnung, Material, Farbname und Farbe gelten für das Filament, also für
alle Spulen dieser Sorte. Die Farbe kommt aus der Farbbibliothek (Standard, Matt, Seide, Galaxy, Transparent,
Mehrfarbig) oder als Farbwert (#RRGGBB) eingetippt; **+** fügt Farben für Verlaufs- und mehrfarbiges Filament hinzu.
Dazu Nummer, Rest, leere Spule, Lagerort, Mindestbestand, Preis (brutto oder netto), MwSt., Händler, Kaufdatum, **Geöffnet
am**, Charge und Notiz. Ändert sich der Preis einer Spule, mit der schon gedruckt wurde, rechnet **Kosten bisheriger
Drucke mit dem neuen Preis rechnen** auch diese neu.

### Einkauf

<img src="bilder/android-einkauf.png" width="240" alt="Einkauf">

Der Einkaufswagen über der Liste zeigt, wie viel nachzukaufen ist. **Nachkaufen**: Filamente unter ihrem
Mindestbestand (wie viele fehlen, Reichweite beim bisherigen Verbrauch, zuletzt gekauft bei); **Bald leer**: reicht
beim bisherigen Verbrauch keine vier Wochen mehr; **Fast leer**: Spulen unter der Schwelle ohne Mindestbestand.
**Teilen** gibt die Liste als Text weiter. Ohne Verbindung zeigt sie den letzten Stand.

### NFC-Aufkleber

<img src="bilder/android-aufkleber.png" width="240" alt="Aufkleber beschreiben">

Mit einem NFC-Aufkleber auf der Spule genügt es, das Handy dranzuhalten. Die Antenne sitzt meist mitten auf der
Rückseite. Ist NFC am Handy aus, bietet der Dialog **Einschalten** an.

- **Beschreiben:** In der Spule unter **NFC-Aufkleber** auf **Aufkleber beschreiben** tippen und den Aufkleber ans
  Handy halten, bis **Aufkleber beschrieben** erscheint. FilMaNH schreibt die Spule im Format OpenSpool darauf, das
  auch andere Programme lesen. Nötig ist ein NTAG215 oder größer. Eine Spule kann mehrere Aufkleber haben.
- **Lesen:** Im Bereich **Scannen** den Aufkleber ans Handy halten – die Spule öffnet sich. Ein beschriebener
  Aufkleber öffnet die App auch, wenn sie geschlossen ist; das Handy muss dafür entsperrt sein.
- **Unbekannter Aufkleber:** Die App zeigt, was darauf steht, und unter **Welche Spule ist das?** die passenden
  Spulen im Bestand; eine antippen ordnet den Aufkleber zu. Sonst **Einer Spule zuordnen** bzw. **Andere Spule
  wählen**.
- **Entfernen:** In der Spule die Kennung des Aufklebers antippen, dann **Entfernen**.

Die Zuordnung liegt am Rechner bzw. an der Station und gilt für alle gekoppelten Handys.

## 6. Neue Spule

<p>
  <img src="bilder/android-neue-spule.png" width="240" alt="Neue Spule">
  <img src="bilder/android-farbe.png" width="240" alt="Farbe">
</p>

**+** unten rechts in der Spulenliste. Die Suche geht über deine vorhandenen Filamente und den Katalog des Rechners
(Hersteller, Bezeichnung, Farbe). **Eigenes Filament** zum selbst Eintragen (Farbe wie beim Bearbeiten), darunter
**Vorhandene Filamente** und **Katalog**. Danach Füllung, Rest jetzt, leere Spule, Preis, Kauf, Lagerort, EAN, Nummer und Anzahl,
dann **Anlegen**.

**Nummer:** Leer bleibt sie automatisch, die Spule bekommt die nächste nie benutzte Nummer. Für ein eigenes
Lagersystem trägst du sie selbst ein – auch die Nummer einer leeren (archivierten) Spule, deren altes Etikett mit ihr
weggeht. Die Nummer einer Spule im Bestand ist vergeben. Bei mehreren Spulen bekommt die erste die eingetragene
Nummer, die weiteren die nächsten freien.

Nach **Anlegen** bietet die App **Etikett drucken** an. Sonst stehen neue Spulen hier unter **Ohne Etikett** und am
Rechner unter **Fehlende Etiketten**.

## 7. Scannen

Der Bereich **Scannen** erkennt:

- **FilMaNH-Etikett** (QR-Code) – öffnet die Spule.
- **EAN** (Strichcode auf Spule oder Karton) – zeigt die Spulen mit dieser EAN. Dazu **Weitere Spule anlegen** und
  **Einer anderen Spule zuordnen**, bei einer neuen EAN **Neue Spule anlegen** und **Vorhandener Spule zuordnen** –
  oder **Am Rechner weitermachen**: Dort öffnet sich **Neue Spule** mit der EAN.
- **Etikett eines Artikels** (QR-Code oder seine EAN) – öffnet den [Artikel](#artikel) mit Bestand und Lagerplatz.
- **Link** (z.B. Produktseite) – **An den Rechner schicken** öffnet dort **Neue Spule**, und FilMaNH liest Name,
  Preis und Shop von der Seite.
- **NFC-Aufkleber** – ans Handy halten öffnet die Spule, siehe [NFC-Aufkleber](#nfc-aufkleber).
- **Kopplungs-Code** – koppelt mit dem Rechner.

## 8. Verkauf

<p>
  <img src="bilder/android-verkauf.png" width="240" alt="Verkauf">
  <img src="bilder/android-rechnung.png" width="240" alt="Rechnung">
</p>

Der Bereich **Verkauf** erscheint, sobald am Rechner der Verkauf eingerichtet ist (**Einstellungen › Firma**) oder es
Artikel mit Bestand gibt. Oben steht der offene Betrag, darunter, was überfällig und zu mahnen ist. **Aufträge**,
**Kunden** und **Wiedervorlagen** führen weiter (mit FilMaNH ab 2.0.0 auf dem Hauptgerät). **Offen**, **Zu mahnen** und
**Alle** filtern die ausgestellten Rechnungen.

Eine Rechnung zeigt das PDF – wischen blättert, zwei Finger zoomen –, dazu Betrag, Zahlungen und was noch offen ist.
**Teilen …** gibt das PDF weiter, etwa per Mail; Rechnungen enthalten darin die E-Rechnung. **Zahlung eintragen**
schlägt den offenen Betrag vor, in der Skontofrist auch den Betrag mit Skonto; Datum (bis heute) und Notiz lassen sich
ändern. Ausstellen, Mahnen und Stornieren gehen nur am Rechner.

### Aufträge

<p>
  <img src="bilder/android-auftraege.png" width="240" alt="Aufträge">
  <img src="bilder/android-auftrag.png" width="240" alt="Auftrag">
</p>

Oben stehen die offenen, die überfälligen und die in den nächsten 7 Tagen fälligen Aufträge, darunter der
Auftragsbestand und der Wert offener Angebote. **Offen** zeigt die laufenden Aufträge nach Liefertermin, **Alle** auch
bezahlte, stornierte und verlorene. Ein überschrittener Liefertermin steht rot, ein Ausrufezeichen markiert hohe
(orange) oder dringende (rot) Priorität; der Balken zeigt, wie viel geliefert ist, das Druckersymbol laufende Drucke.

Ein Auftrag zeigt Kunde, Status und Priorität, **Liefertermin**, **Eingegangen**, **Bestellnummer** und wie viel
**Geliefert** ist, dazu **Auftragswert**, **Noch zu berechnen**, **Berechnet** und **Offen**. Darunter der
**Ansprechpartner** zum Anrufen oder Schreiben, die **Fertigung** je Projekt mit fertigen und laufenden Drucken, die
**Positionen** mit gelieferter und bestellter Menge – bei Artikeln mit Bestand auch, was auf Lager liegt und was fehlt
–, die **Belege** – eine Rechnung öffnet sich mit Tippen –, **Lieferanschrift** und **Notiz**. Die Fahne oben setzt den
**Status** von Hand; **Status aus den Belegen** lässt ihn wieder den Belegen und Drucken folgen. Aufträge anlegen und
Belege schreiben geht am Rechner.

### Artikel

<p>
  <img src="bilder/android-artikel-liste.png" width="240" alt="Artikel">
  <img src="bilder/android-artikel.png" width="240" alt="Ein Artikel mit Bestand">
</p>

**Artikel** zeigt, wie viele von einem Artikel auf Lager liegen und wo. **Nachdrucken** filtert alles unter dem
Mindestbestand, die Suche findet Name, Nummer, Kategorie, EAN und Lagerplatz. Schneller geht es mit dem Etikett: im
Bereich **Scannen** den QR-Code oder die EAN scannen.

Im Artikel die Menge mit **−** und **+** wählen oder antippen und eingeben, dann **Einlagern** oder **Entnehmen**.
**Rückgängig** nimmt eine Buchung zurück. **Zählen** setzt den Bestand auf die gezählte Menge, ein Tipp auf den
Lagerplatz ändert ihn. Unter **Nachdrucken** steht, ob das Filament reicht; **Einplanen** legt den Druck in den
[Druckplan](#druckplan). Der **Verlauf** zeigt die letzten Bewegungen. Neue Artikel legst du am Rechner an.

### Kunden und Wiedervorlagen

<p>
  <img src="bilder/android-kunde.png" width="240" alt="Kunde">
  <img src="bilder/android-wiedervorlagen.png" width="240" alt="Wiedervorlagen">
</p>

**Kunden** listet die Kunden mit Nummer, Ort, offenem Betrag und fälligen Wiedervorlagen; die Suche findet Name,
Nummer und Ort, das Archiv-Symbol oben zeigt die archivierten. In der Akte öffnen **Anrufen**, **E-Mail**, **Karte**
und **Webseite** Telefon, Mailprogramm, Karten und Browser. Darunter stehen **Umsatz**, **Offen**, **Guthaben**,
**USt-IdNr.** und eine **Mahnsperre**, dann **Wiedervorlagen**, **Aktivitäten**, **Ansprechpartner**,
**Lieferanschriften**, **Aufträge**, **Belege** und **Notiz**. Ein gesperrter Kunde ist nur lesbar.

Das Notiz-Symbol oben rechts in der Akte oder **Aktivität festhalten** unter den Aktivitäten hält eine **Notiz**, einen **Anruf**, eine **E-Mail**, ein **Treffen** oder eine **Wiedervorlage** fest: Datum
(bis heute) bzw. **Fällig am** und Text. Wer aus der Akte angerufen hat, bekommt das beim Zurückkehren gleich als
**Anruf** angeboten.

**Wiedervorlagen** sammelt die offenen Wiedervorlagen aller Kunden, **Fällig** (bis heute) und **Später**. Der Kreis
hakt eine ab, Tippen öffnet den Kunden. Erledigte stehen in der Akte unter den Aktivitäten; das Häkchen daneben holt eine zurück (**Wieder offen**).

## 9. Einstellungen

<img src="bilder/android-einstellungen.png" width="240" alt="Einstellungen">

Zahnrad oben rechts. Oben steht die Version der App.

- **Darstellung:** System, Hell oder Dunkel. **Hintergrundbild** ein oder aus (bis du es hier änderst, wie am
  Rechner).
- **Sprache:** Deutsch, English, Español, Français, Italiano, Nederlands, Polski – wie das Handy, sonst Englisch; ein Tipp öffnet die Spracheinstellung von Android
  für FilMaNH.
- **Rechner:** Name, Status, Version von FilMaNH und Adresse. **Neu koppeln** ersetzt die Kopplung, **Trennen** hebt
  sie auf. Am Rechner unter **Einstellungen › Handy** lässt sich das Handy ebenfalls **Entfernen**.
- **Mitteilungen:** Während ein Druck läuft, zeigt Android eine Mitteilung mit Fortschritt und erwartetem Ende;
  endet er, kommt **Druck fertig** bzw. **Druck abgebrochen**. Beim ersten Einschalten fragt Android nach der Erlaubnis.
- Mit Beispieldaten: **Beispieldaten beenden**.
- **Handbuch**, **Fehler melden** und **FilMaNH unterstützen** (Ko-fi-Seite).

## 10. Widget

Das Widget **Drucke** zeigt auf dem Startbildschirm bis zu drei laufende Drucke: Name,
Drucker, Fortschritt, das voraussichtliche Ende („fertig um 17:54“) und einen Punkt in der Farbe der Spule, aus der
gerade gedruckt wird. Hinzufügen: lange auf eine freie Stelle des Startbildschirms tippen › **Widgets** › **FilMaNH**
› **Drucke**. Ein Tipp aufs Widget öffnet die App.

Das Widget holt den Stand selbst vom Rechner, nur im Heimnetz. Android aktualisiert es etwa alle 30 Minuten, die App
sofort, wenn sie neue Daten hat. Ohne Verbindung steht der letzte Stand mit Uhrzeit da, höchstens 12 Stunden lang.

## 11. Häufige Fragen

**„Rechner nicht erreichbar“?** FilMaNH muss am Rechner laufen, und das Handy muss im selben WLAN sein. Bis dahin
zeigt die App den letzten Stand mit Uhrzeit; Änderungen klappen erst wieder, wenn der Rechner erreichbar ist.

**„App und FilMaNH auf dem Rechner passen nicht zusammen“?** Die App und FilMaNH am Rechner auf die neueste Version
bringen.

Läuft FilMaNH auf einem **Windows-PC**, blockiert oft die Windows-Firewall: am Rechner unter **Einstellungen › Handy**
bei **Windows-Firewall** auf **Freigeben** klicken und die Rückfrage von Windows bestätigen.

**Geht das auch unterwegs?** Nein. Die App spricht nur im Heimnetz mit dem Rechner; ins Internet geht dabei nichts.

**Warum nicht aus Google Play?** Die App kommt zuerst als Datei zum Installieren. Google Play ist geplant.

**Keine Mitteilung „Druck fertig“?** Android beendet die Anzeige während des Drucks nach höchstens sechs Stunden am
Tag, ebenso wenn es die App schließt. Dann kommt die Meldung erst wieder, wenn die App offen ist.

**Mehrere Handys?** Ja, jedes wird einzeln gekoppelt.
