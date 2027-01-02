# FilMaNH – Handbuch

*Deutsch · [English](../handbook/README.md) · [iPhone-App](iphone.md) · [Android-App](android.md) · [Station](station.md) · [als PDF](https://github.com/NikolausH76/FilMaNH/raw/main/handbuch/FilMaNH-Handbuch.pdf)*

FilMaNH weiß, wie viel Filament auf deinen Spulen ist. Nach jedem Druck zieht es den Verbrauch von selbst ab. Das
Programm läuft auf deinem Rechner, ohne Konto und ohne Cloud.

Neu hier? Der [Schnellstart](#schnellstart) reicht für den Anfang. Alles andere schlägst du nach, wenn du es brauchst.

- [Schnellstart](#schnellstart)

1. [Installation](#1-installation)
2. [Ersteinrichtung](#2-ersteinrichtung)
3. [So arbeitet FilMaNH](#3-so-arbeitet-filmanh)
4. [Übersicht](#4-übersicht)
5. [Spulen](#5-spulen)
6. [Drucker](#6-drucker)
7. [Druckdatei prüfen](#7-druckdatei-prüfen)
8. [Druckplan](#8-druckplan)
9. [Verlauf](#9-verlauf)
10. [Projekte](#10-projekte)
11. [Modelle](#11-modelle)
12. [Auswertung](#12-auswertung)
13. [Einkauf](#13-einkauf)
14. [Verkauf](#14-verkauf)
15. [Einstellungen](#15-einstellungen)
16. [Im Hintergrund](#16-im-hintergrund)
17. [Tastatur und Scanner](#17-tastatur-und-scanner)
18. [Daten und Datenschutz](#18-daten-und-datenschutz)
19. [Häufige Fragen](#19-häufige-fragen)

---

## Schnellstart

In fünf Schritten zum ersten Druck, der sich selbst abrechnet:

1. **Installieren und starten.** Drucker und Rechner müssen im selben Netzwerk sein. Mehr dazu unter
   [Installation](#1-installation).
2. **Drucker hinzufügen.** FilMaNH sucht sie beim ersten Start selbst. Du bestätigst jeden einzeln.
3. **Spulen eintragen.** Bambu-Spulen mit RFID erkennt FilMaNH beim Einlegen. Für alle anderen klickst du auf **Neue
   Spule** und tippst zum Beispiel „sunlu petg weiß“. Den Rest füllt der Katalog aus.
4. **Spule zuordnen.** Klick beim Drucker auf den Slot und wähle, welche Spule darin steckt.
5. **Drucken wie immer.** Ist der Druck fertig, ist der Verbrauch abgebucht.

Mehr musst du nicht einstellen. Lass FilMaNH am besten im Hintergrund laufen, dann bekommt es jeden Druck mit. Wer
sich lieber alles zeigen lässt, startet die **Tour**: beim ersten Start oder später unter Einstellungen › **Hilfe**.

**Und danach?**

| Ich will … | Hier steht es |
|---|---|
| wissen, ob das Filament für einen Druck reicht | [Druckdatei prüfen](#7-druckdatei-prüfen) |
| sehen, was ein Druck gekostet hat | [Verlauf](#9-verlauf) und [Kosten](#kosten) |
| mehrere Drucke einplanen | [Druckplan](#8-druckplan) |
| den Bestand genau bekommen | [Wiegen](#wiegen) |
| Etiketten oder NFC-Aufkleber auf die Spulen kleben | [Etiketten](#etiketten) |
| meine 3D-Modelle ordnen | [Modelle](#11-modelle) |
| das Handy benutzen | [iPhone](iphone.md) und [Android](android.md) |
| Rechnungen schreiben | [Verkauf](#14-verkauf) |
| wissen, was schiefläuft | [Häufige Fragen](#19-häufige-fragen) |

## 1. Installation

Die aktuelle Version liegt auf GitHub unter [Releases](https://github.com/NikolausH76/FilMaNH/releases/latest).

**Mac** (Apple Silicon und Intel): Öffne `FilMaNH….dmg` und zieh FilMaNH in den Ordner „Programme“. Beim
ersten Start fragt macOS, ob du die App aus dem Internet öffnen willst. Apple hat sie geprüft, du kannst zustimmen.

Starte FilMaNH nicht direkt aus dem DMG, dort klappen keine Updates. Ist es doch passiert, hilft in der Übersicht der
Knopf **In Programme verschieben**.

**Windows 10 und 11** (64 Bit): Starte `FilMaNH….exe`. Meldet sich Windows mit „Der Computer wurde durch
Windows geschützt“, klick auf **Weitere Informationen** und dann auf **Trotzdem ausführen**. Administratorrechte
brauchst du nicht.

**Am Drucker** ist bei Bambu Lab und am Snapmaker U1 nichts umzustellen. Anycubic, der Elegoo Centauri Carbon 2 und
meist auch Flashforge brauchen den LAN-Modus, siehe [Weitere Drucker](#weitere-drucker-experimentell).

**Firewall:** Liegt eine zwischen Rechner und Bambu-Drucker, müssen diese Ports offen sein: 8883 (Zustand), 990
(Druckdateien) und für die Kamera 322 (Video) oder 6000 (Einzelbilder).

## 2. Ersteinrichtung

Beim ersten Start bietet dir FilMaNH eine **Tour** an. Sie richtet alles mit dir zusammen ein und zeigt danach jeden
Bereich. Die gezeigte Stelle bekommt einen Rahmen, eine Stimme erklärt sie auf Deutsch oder Englisch. Der Lautsprecher
schaltet sie stumm, die Pfeiltasten blättern, Esc beendet die Tour.

Dann sucht FilMaNH die Drucker im Netzwerk und fragt bei jedem, ob er dazugehört.

![Drucker gefunden](bilder/02-setup-suche.png)

- **Zugangscode:** Den holt sich FilMaNH aus Bambu Studio oder OrcaSlicer, wenn einer davon auf dem Rechner
  eingerichtet ist. Sonst steht er am Drucker unter **Einstellungen › WLAN**.
- **Passwort** (nur Prusa): Es steht am Drucker unter **Einstellungen › Netzwerk › PrusaLink**.
- **Kaufpreis:** Freiwillig. Damit rechnet FilMaNH die Abnutzung des Druckers in die Kosten ein.
- **Kein Drucker gefunden?** Vielleicht steckt er in einem anderen Netz, etwa dem für Smart-Home-Geräte. Gib dann das
  Netz ein, z.B. `192.168.2`, oder gleich die IP-Adresse des Druckers.

Liegen schon Drucke auf der Speicherkarte, entscheidest du, was mit ihnen passiert:

![Drucke auf der Speicherkarte](bilder/03-setup-karte.png)

- **Ab jetzt beginnen:** Die alten Drucke bleiben außen vor.
- **Frühere Drucke in den Verlauf übernehmen:** Du siehst sie im Verlauf und unter Modelle. Von den Spulen wird nichts
  abgebucht, und in der Auswertung zählen sie nicht.

Zum Schluss fragt FilMaNH nach dem **Strompreis** und ob es **mit dem Rechner starten** soll. Sag am besten Ja, dann
entgeht ihm kein Druck.

Keine Zeit? **Später einrichten** überspringt alles. Nachholen kannst du es unter Einstellungen › Drucker.

## 3. So arbeitet FilMaNH

**Jede Spule hat eine Nummer**, #001, #002 und so weiter, und einen Restbestand. Steckt sie im AMS oder am externen
Halter, ist sie diesem Slot zugeordnet. Bambu-Spulen mit RFID ordnet FilMaNH selbst zu. Bei allen anderen fragt es
einmal, welche Spule das ist.

**Nach jedem Druck wird gebucht.** FilMaNH liest aus der Druckdatei, wie viel aus welchem Slot verbraucht wurde, und
zieht es von der Spule ab. Das Spülen beim Farbwechsel ist dabei. Brichst du einen Druck ab, zählt nur, was bis zu
dieser Schicht verbraucht war. Meldet der Drucker keine Schicht, schätzt FilMaNH nach der Druckzeit.

**War der Rechner aus**, holt FilMaNH die Drucke beim nächsten Start nach, auch nach dem Ruhezustand. Was sich nicht
sicher klären lässt, fragt es dich mit einem Klick.

**Nicht gebucht?** Fehlte einem Druck die Spule oder ist unklar, wie er ausging, steht oben auf jeder Seite ein rotes
Banner **Nicht gebucht**, bis du es geklärt hast. Du bekommst auch eine Mitteilung.

**Wiegen macht es genau.** Aus deinen Wiegungen lernt FilMaNH, wie weit der echte Verbrauch von der Berechnung abweicht.
Ab der zweiten Wiegung rechnet es das je Filament mit ein. Steht **ca.** vor einem Gewicht, ist es geschätzt.

Zwei Sonderfälle zum Nachlesen:

- **Drucker nach dem Neustart nicht erreichbar:** Dann rechnet FilMaNH mit Beginn und geplanter Dauer. Ist das Ende
  deutlich vorbei, bucht es den Druck. Meldet der Drucker später etwas anderes, korrigiert es die Buchung.
- **Zwei Filamente der Datei im selben Slot:** Der Drucker lässt den Wechsel samt Spülen aus, also bucht FilMaNH ihn
  auch nicht. Ein Spülturm wird trotzdem gedruckt und zählt mit.

## 4. Übersicht

![Übersicht](bilder/01-uebersicht.png)

Hier siehst du auf einen Blick, was gerade läuft und was auf dich wartet.

**Drucker:** Was druckt, steht groß oben, mit Fortschritt, Restzeit, Ende und geschätzten Kosten. Stimmt etwas nicht,
steht es direkt darunter: falsches Material, andere Farbe oder eine Spule, die nicht reicht. Die Ringe sind deine
Spulen im AMS, jede in ihrer Farbe. Ein gestrichelter Ring heißt: Da steckt Filament, aber FilMaNH weiß nicht,
welche Spule. Klick auf den Drucker, um ihn zu öffnen. Die Lampe schaltet das Licht, die Kamera zeigt das
[Live-Bild](#live-bild).

**Gut geworden?** fragt FilMaNH nach jedem fertigen Druck. Mehr dazu unter [Druck im Detail](#druck-im-detail).

**Zahlen im Überblick** und **Zuletzt gedruckt** führen mit einem Klick zu Spulen, Auswertung und Verlauf.

**Zu erledigen** sammelt alles, was dich braucht, das Dringendste zuerst. Jeder Eintrag hat seinen Knopf dabei:

- Drucke, die nicht gebucht sind oder deren [Ende offen](#ende-offen) ist
- Slots, in denen etwas anderes steckt als eingetragen ([Abgleich](#abgleich-mit-dem-drucker))
- Spulen, die getrocknet werden sollten, fast leer sind oder keinen Preis haben
- Bambu-Spulen, deren RFID-Anzeige um 15 Prozentpunkte oder mehr vom berechneten Rest abweicht
- fällige [Wartung](#wartung)
- im Verkauf: Steuermeldungen, Eingangsrechnungen zum Bezahlen, Mahnungen, Liefertermine der nächsten 7 Tage,
  Serienrechnungen und Wiedervorlagen

### Übersicht anpassen

![Übersicht anpassen](bilder/01b-anpassen.png)

Die Übersicht gehört dir. Klick mit rechts auf die Seite und wähle **Übersicht anpassen**, oder nimm den Knopf ganz
unten.

- **Verschieben:** Zieh eine Karte an ihren neuen Platz, auch in die andere Spalte. Mit der Tastatur: Karte auswählen,
  dann Pfeiltasten.
- **Ausblenden:** Klick auf das Minus oder zieh die Karte nach unten in die Leiste.
- **Dazuholen:** Klick sie in der Leiste an. Dort warten auch **Druckplan**, **Will ich drucken**, **Fast leer**,
  **Kosten je Monat** und **Offene Rechnungen**. Karten, die gerade nichts zu zeigen haben, erscheinen erst, wenn es
  etwas gibt.
- **Seitenleiste aufräumen:** Das Minus neben einer Seite blendet sie aus. Ihre Daten bleiben. **Übersicht** und
  **Einstellungen** sind immer da.

**Fertig** beendet das Anpassen, **Zurücksetzen** stellt die ursprüngliche Anordnung wieder her. Sie gilt nur für
diesen Rechner.

### Spiel

![Spiel](bilder/90-spiel.png)

Der Druck dauert noch vier Stunden? In der Seitenleiste unter **Zeitvertreib** wartet ein Spiel: Lola, Mandy und Rico
bringen Filament zum Drucker und halten Staubmäuse, Motten und Spaghetti vom Druck fern. Es hat 18 Level in drei
Werkstätten und ist noch eine Alpha-Version.

| Taste | Was passiert |
|---|---|
| **Pfeiltasten** oder **WASD** | laufen, Rollen schieben |
| **Leertaste** | springen, in der Luft noch einmal für einen Salto |
| **X** | greifen, basteln, schießen |
| **1**, **2**, **3** | Figur wechseln |
| **Esc**, **M** | Pause, Ton aus |

Ein Spielecontroller geht auch. Je Level gibt es drei Sterne: für das Ziel, für vier von fünf Filamentresten und für
das Geschenk. An der **Werkbank** im Auswahlraum tauschst du Filamentreste gegen Verbesserungen.

In den Bilderrahmen hängen deine letzten Drucke. An Spulen, Verlauf und Druckern ändert das Spiel nichts. Wer es nicht
braucht, blendet es unter [Übersicht anpassen](#übersicht-anpassen) aus.

## 5. Spulen

![Spulen](bilder/05-spulen.png)

Dein Filamentregal auf dem Bildschirm. Die Spulen sehen aus wie die Rollen ihrer Hersteller, und die Wicklung zeigt, wie
viel noch drauf ist. Klick eine an, dann steht rechts alles über sie.

Oben suchst und filterst du. **Voll** heißt dabei: Von der Spule wurde noch nie gedruckt. Rechts daneben wechselst du
zwischen **Raster** und **Liste** und zwischen zwei Arten von Rollen: **Original** zeigt sie wie beim Hersteller,
**Durchsichtig** macht alle klar. So siehst du auch bei Papprollen, was noch drauf ist.

Das Druckersymbol oben druckt Etiketten für alle Spulen, die du gerade siehst. Haben neue Spulen noch keins, erscheint
**Fehlende Etiketten** und druckt genau diese.

**Mehrere auf einmal ändern:** Klick oben auf den Haken und dann auf die Spulen, mit der Umschalttaste auch ganze
Reihen. In der Leiste unten änderst du den Lagerort, druckst Etiketten, merkst sie als getrocknet oder archivierst sie.
Händler, Kaufdatum und Preis stehen unter **Mehr …**.

**Aus einer Liste:** **Importieren …** im Menü **…** oben liest eine CSV-Datei: deine eigene Liste aus Excel oder
Numbers (dort als CSV sichern) oder den Export aus Spoolman oder Bambuddy. Die Spalten erkennt FilMaNH an ihrer
Überschrift, unter **Spalten** ordnest du sie selbst zu. Nötig ist nur das Filament oder das Material. Kennt der Katalog
es, ergänzt er Farbwert, Dichte und Leergewicht. Die Vorschau zeigt, was herauskommt. Was du schon hast, bleibt weg,
außer du hakst es an. An vorhandenen Spulen ändert sich nichts. **Als CSV exportieren …** sichert die Spulen, die du
gerade siehst.

### Neue Spule

![Neue Spule](bilder/04-neue-spule.png)

Tipp ins Suchfeld, was auf der Rolle steht, z.B. „sunlu petg weiß“. Oben erscheinen Filamente, die du schon hattest,
darunter der **Katalog** mit über 7.000 Sorten. Mit der Auswahl sind Farbe, Füllmenge und Leergewicht eingetragen. Auch
deine eigenen Filamentprofile aus Bambu Studio und OrcaSlicer sind dabei. Steht deins nirgends, nimm **Ohne Katalog**
und trag es selbst ein.

Alles Weitere ist freiwillig:

- **Preis:** Damit kennt FilMaNH die Kosten deiner Drucke.
- **Anzahl:** Bei 3 entstehen drei Spulen, jede mit eigener Nummer.
- **Rest jetzt:** Für angebrochene Spulen. Leer gelassen heißt voll.
- **Leere Spule:** Das Leergewicht aus dem Katalog. Stimmt es nicht, trag das richtige ein. FilMaNH merkt es sich für
  jede neue Spule dieses Filaments, auch in anderen Farben. Vorhandene Spulen bleiben, wie sie sind.
- **Nummer:** Ohne Eintrag bekommt die Spule die nächste, die es noch nie gab. Für ein eigenes System trägst du sie
  selbst ein. Nummern leerer, archivierter Spulen darfst du wieder vergeben. Bei mehreren Spulen gilt der Eintrag für
  die erste, die anderen nehmen die nächsten freien.

Hängt eine Waage am Rechner, übernimmt der Knopf neben dem Feld ihr Gewicht. Bei **Rest jetzt** zieht FilMaNH das
Leergewicht gleich ab.

![Farbe wählen](bilder/04c-farbe.png)

Ohne Katalog wählst du die **Farbe** aus über 80 Filamentfarben, von **Matt** über **Seide** bis **Galaxy**, oder du
mischst sie selbst. **+** fügt bis zu acht Farben für Verlaufsfilament hinzu.

**Noch schneller: Strichcode oder Shop-Link.** Beides kommt ins Suchfeld.

- **EAN:** Scann oder tipp den Strichcode auf der Rolle oder dem Karton. Beim ersten Mal wählst du das Filament dazu
  aus. Danach kennt FilMaNH es und trägt auch Preis und Händler vom letzten Mal ein.
- **Shop-Link:** FilMaNH liest Name, Preis und Shop von der Produktseite und schlägt passende Filamente vor. Das klappt
  nicht bei jedem Shop, manche geben diese Daten nicht heraus.

![Shop-Link](bilder/04b-shop-link.png)

Ist die Spule angelegt, kannst du gleich ihr Etikett drucken. Bambu-Spulen mit RFID musst du gar nicht anlegen,
einlegen genügt.

### Spule im Detail

![Spule](bilder/06-spule.png)

Rechts stehen Rest, Ort, Preis und der Verlauf mit jeder Buchung. Ein Klick auf den Ort ändert ihn, **Mehr** zeigt den
Rest der Angaben.

**Falsch gebucht?** Klick im Verlauf auf den Eintrag. Wiegungen und Korrekturen nimmst du dort mit **Rückgängig**
zurück, Drucke im Druck selbst mit **Buchung zurücknehmen**.

**Reste aufbrauchen** erscheint, wenn die Spule fast leer ist oder unter 30 % fällt. Es zeigt einfarbige Modelle im
selben Material, die du schon gedruckt hast und für die der Rest noch reicht.

![Menü einer Spule](bilder/07-spule-mehr.png)

Im Menü **…** stehen die übrigen Aktionen. Ein paar davon wirken weiter, als man denkt:

- **Bearbeiten:** Hersteller, Bezeichnung, Material und Farbe gelten für alle Spulen dieses Filaments, ebenso die
  **Bewertung** mit Sternen. Preis, Lagerort und Nummer gelten nur für diese eine. Änderst du die Nummer, braucht die
  Spule ein neues Etikett und steht wieder unter **Fehlende Etiketten**.
- **Foto hinzufügen:** Zeigt die echte Farbe, ebenfalls bei allen Spulen dieses Filaments.
- **Archivieren:** Für leere Spulen. Verlauf und Kosten bleiben erhalten. **Zurückholen** bringt sie wieder. Trägt
  inzwischen eine andere Spule ihre Nummer, bekommt sie eine neue.
- **Löschen** entfernt eine Spule endgültig, zum Beispiel eine versehentlich angelegte. Das geht nur, solange kein Druck
  im Verlauf auf sie gebucht ist.

**Preis erst später eingetragen?** Dann rechnet FilMaNH die Kosten der schon gebuchten Drucke nach. Änderst du einen
vorhandenen Preis, bleiben sie, außer du setzt das Häkchen bei **Kosten bisheriger Drucke mit dem neuen Preis
rechnen**.

### Wiegen

![Wiegen](bilder/08-wiegen.png)

Spule samt Rolle wiegen und das Gewicht eintragen. FilMaNH zieht das Leergewicht ab und übernimmt den Rest. Weicht er
deutlich von der Rechnung ab, sagt es dir Bescheid. Dann fehlt vielleicht ein Druck, oder das Leergewicht stimmt nicht.

Ist kein Leergewicht bekannt, trag es vorher unter **Bearbeiten** bei **Leere Spule** ein. Korrigierst du es später,
rechnet FilMaNH ab der letzten Wiegung neu.

**Mit USB-Waage** (z.B. Dymo M5) steht das Gewicht von selbst im Feld. **Übernehmen** geht, sobald die Waage zur Ruhe
gekommen ist. Eintippen kannst du trotzdem. Einzurichten ist nichts, und ob die Waage Gramm oder Unzen zeigt, ist egal.
Dymo-Waagen schalten sich nach 3 Minuten ab, dann hilft ein Druck auf ihre Taste. Unter Windows ist das noch nicht mit
einer echten Waage geprüft.

**Ohne Waage** setzt **Rest korrigieren** im Menü **…** den Rest direkt.

### Etiketten

![Etiketten](bilder/09-etiketten.png)

Auf dem Etikett stehen Nummer, Farbe, Hersteller und Bezeichnung, dazu ein QR-Code. Scannst du ihn, öffnet sich die
Spule. **Geöffnet** bleibt bei neuen Spulen leer, zum Eintragen von Hand. Unter **Auf dem Etikett** nimmst du mehr dazu,
etwa Drucktemperatur, Lagerort oder den aktuellen **Rest**.

Unter **Drucken über** wählst du den Drucker:

- **Brother QL per USB** (am Mac, z.B. QL-570): FilMaNH druckt ohne Treiber und erkennt die eingelegte Rolle. Passt das
  Format nicht dazu, sagt es das, statt falsch zu drucken.
- **Jeder andere Drucker**, den dein Rechner kennt: Etikettendrucker von Brother, Dymo, Niimbot, Phomemo, Zebra oder
  Rollo ebenso wie der Bürodrucker mit Etikettenbögen.
- **Druckdialog des Systems …** brauchst du zum Beispiel, um ein PDF zu sichern. Lass die Skalierung dort auf 100 %.

![Etikettenbögen](bilder/09b-etiketten-bogen.png)

Unter **Vorlage** findest du Etikettenrollen und Bögen von Avery Zweckform, Herma und Avery (US-Letter) mit ihren
Bestellnummern. Passt keine, legst du mit **Eigene Größe …** deine eigene an. Ist ein Bogen schon angefangen, nutzt
**Beginnen bei Etikett** ihn weiter. Vor dem ersten Bogen lohnt eine Probe auf Normalpapier mit **Rahmen mitdrucken**.
Die Vorschau zeigt genau, was aus dem Drucker kommt.

**NFC-Aufkleber:** Damit genügt es, das Handy an die Spule zu halten. Beschreiben kannst du sie mit den Handy-Apps und
der Station mit NFC-Leser. Für andere NFC-Apps zeigt **NFC-Aufkleber** im Menü **…** den Inhalt als QR-Code, im offenen
Format OpenSpool. **Nach dem Anlegen gleich zeigen** öffnet das Fenster nach jeder neuen Spule.

Spulen mit Chip ab Werk im offenen Format OpenPrintTag, z.B. Prusament, legst du mit dem Handy an: Halt es an den Chip
und tipp auf **Neue Spule anlegen**.

### Feuchte

Offenes Filament zieht Feuchte. FilMaNH erinnert dich ans Trocknen:

| Material | Hinweis nach |
|---|---|
| PETG, PCTG, PET | 30 Tagen |
| TPU, TPE | 14 Tagen |
| PA, PPA, PC, PVA, BVOH | 7 Tagen |

Gezählt wird ab dem Öffnen oder der letzten Trocknung. Steckt die Spule in einem AMS mit weniger als 20 % Feuchte,
bleibt der Hinweis weg. **Getrocknet** setzt die Zeit zurück.

## 6. Drucker

![Drucker](bilder/10-drucker.png)

Jeder Drucker hat seine eigene Seite, du öffnest sie in der Seitenleiste. Druckt er gerade, siehst du das Teil in 3D
wachsen, in den Farben deiner Spulen. Die Schicht, die gerade entsteht, glüht. Der Rest steht als blaues Hologramm
darüber. Ist der Druck fertig, während du zusiehst, baut er sich noch einmal im Zeitraffer auf.

Die Kamera kreist von selbst und fliegt ab und zu an die Düse. Ziehen dreht das Modell, das Mausrad zoomt, ein
Doppelklick setzt die Ansicht zurück. Ist dein Rechner dafür zu langsam, zeigt FilMaNH eine einfachere Ansicht.

Darunter stehen die Filamente des Drucks mit ihren Spulen. Steckt eine andere drin, klick darauf und wähle die richtige.

![Temperatur](bilder/10e-temperatur.png)

**Temperatur** zeigt Düse, Bett und Kammer seit Druckbeginn, beim H2D und H2C beide Düsen. Fahr mit der Maus über eine
Kurve, und du siehst Wert und Uhrzeit. Was der Drucker nicht meldet, fehlt. Nach dem Druck bleibt die Anzeige, bis alles
abgekühlt ist.

**Die Restzeit stimmt meist besser als am Drucker.** FilMaNH lernt aus deinen Drucken, wie lange das Vorbereiten dauert,
und merkt ab 10 %, ob es schneller oder langsamer vorangeht als vorhergesagt. Dann steht **angepasst** dabei. Halt die
Maus darauf, und du siehst die Angabe des Druckers. Das beginnt je Drucker nach drei Drucken und nur, wenn es dort
nachweislich genauer ist.

**Beim Start prüft FilMaNH den Druck** und warnt dich vor:

- **Falschem Material oder anderer Farbe** als in der Druckdatei. **Spule zuordnen** korrigiert den Slot,
  **Ignorieren** blendet den Hinweis für diesen Druck aus.
- **Einer Spule, die nicht reicht.** Du erfährst, um wie viel Uhr sie leer ist und ob eine Ersatzspule im AMS steckt.
- **Abrasivem Filament auf einer weichen Düse.** Kohlefaser, Glasfaser und Glow schleifen Edelstahl und Messing ab,
  besser ist eine gehärtete Düse.

![AMS](bilder/11-drucker-ams.png)

Weiter unten siehst du Drucker und AMS mit deinen Spulen darin, dazu Feuchte, Temperatur und eine laufende Trocknung.
Klick auf einen Slot, um eine [Spule zuzuordnen](#spule-zuordnen), oder zieh sie aus **Spulen im Regal** hinein. Es
folgen der Feuchteverlauf der letzten 7 Tage, die externe Spule, die [Wartung](#wartung) und die letzten Drucke.

**Nicht verbunden?** FilMaNH sieht selbst nach, woran es liegt, und sagt dir oben auf der Seite, was hilft: Drucker aus,
falsches Netz, falscher Zugangscode oder gesperrte Druckdateien. Einen neuen Code gibst du gleich dort ein.

Einige Drucker haben Besonderheiten:

- **H2D und H2C** haben zwei externe Halter, links und rechts. Ein leerer wird nicht gezeigt.
- **H3C:** Das AMS 3H zeigt neun Slots, die externen Eingänge heißen **extern 1** bis **extern 9**.
- **P3C** mit AMS 3P (sieben Slots) ist eingebaut, aber noch nicht an einem echten Gerät geprüft.
- **Verschieden große Düsen:** Die Größe steht am Platz, z.B. „7 · ⌀ 0,6“. Am H3C ist das noch nicht mit gemischten
  Düsen geprüft.

### Live-Bild

![Live](bilder/10c-live.png)

**Live** oben rechts zeigt, was die Kamera sieht. X1, H2D, H2S, H2C und P2S liefern Video, A1, A1 mini, P1P und P1S
einzelne Bilder. Für Video muss am Drucker **LAN Mode Liveview** an sein. Ab Werk ist es oft aus, FilMaNH sagt dir dann
Bescheid.

Ein Klick ins Bild löst es heraus: Es läuft dann in einem eigenen kleinen Fenster weiter, während du etwas anderes
machst. Zieh es, wohin du willst. Ein Klick hinein öffnet sein Menü mit **Immer im Vordergrund** und **Schließen**.
Unten im Fenster stehen Restzeit, Schicht und die Zeit bis zum nächsten Farbwechsel, alles einzeln abschaltbar.
**Zurück ins Programm** holt das Bild wieder herein.

### Kameras

![Kameras](bilder/10f-kameras.png)

**Kameras** in der Seitenleiste zeigt alle Drucker zugleich. Ein Klick auf ein Bild öffnet den Drucker, **Vollbild**
füllt den ganzen Bildschirm. Den Eintrag gibt es ab zwei Kameras, vorher öffnest du die Seite unter Einstellungen ›
**Drucker**. Die Kameras laufen nur, solange du sie ansiehst.

Mit **+** nimmst du eine eigene Netzwerkkamera dazu. Ihre Adresse steht in der Anleitung oder App der Kamera: `rtsp://`
für Video (H.264), `http://` für Bilder (MJPEG oder JPEG). Mit einer echten Kamera ist das noch nicht geprüft.

### Licht und Speicher

**Licht** schaltet das Innenlicht, sofern der Drucker eins hat.

**Speicher** zeigt, was auf der Speicherkarte oder im Drucker liegt: Kameraaufzeichnungen, Zeitraffer und
Druckdateien. Mit **Löschen …** schaffst du Platz, für einen ganzen Bereich oder einzelne Dateien. FilMaNH fragt
vorher nach und löscht nur, wenn der Drucker verbunden ist und nicht druckt. System- und Protokolldateien rührt es nie
an. Zeitraffer deiner Drucke sichert es vorher auf den Rechner, Druckdateien auch, wenn **Druckdateien aufbewahren**
an ist. Ist die Speichergrenze erreicht, löscht es ohne Sicherung. **in FilMaNH gesichert** heißt: Die Datei liegt
schon bei dir.

Sonst steuert FilMaNH am Drucker nichts, nur bei manchen Marken schaltet es für das Live-Bild die Kamera ein. Es
startet keine Drucke und ändert keine Temperaturen.

### Snapmaker U1

![Snapmaker U1](bilder/10d-u1.png)

Der U1 läuft mit der Original-Firmware und mit der Extended Firmware. FilMaNH findet ihn im Netzwerk, sonst hilft
seine IP-Adresse. Einen Zugangscode braucht er nicht. Nur wenn in der Extended Firmware „Require Login“ an ist, fragt
FilMaNH nach dem **API-Schlüssel**. Verbunden wird über Port 80 oder 7125.

- **Köpfe:** Die vier Köpfe heißen **T1** bis **T4**, jeder mit seiner Spule. Snapmaker-Spulen mit Chip legt FilMaNH
  beim Einlegen selbst an.
- **Buchen:** Jedes Filament wird von der Spule in dem Kopf abgezogen, der es gedruckt hat. Macht der U1 mit einem
  anderen Kopf weiter, weil eine Spule leer ist (Auto-Refill), teilt FilMaNH den Verbrauch auf beide auf.
- **Drucke, während FilMaNH aus war,** holt es aus dem Druckverlauf des U1. Fertige werden gebucht, abgebrochene stehen
  unter [Ende offen](#ende-offen).
- **Live:** Mit der Extended Firmware flüssig mit 25 Bildern pro Sekunde, mit der Original-Firmware etwa ein Bild pro
  Sekunde.
- **Zeitraffer** holt FilMaNH vom U1 nicht.

**Mit Spoolman:** Meldet dein U1 seine Spulen an Spoolman (Extended Firmware), übernimmt FilMaNH sie je Kopf. Spulen,
die es noch nicht kennt, legt es an. Ist FilMaNH selbst mit demselben Spoolman verbunden, zählt der Verbrauch trotzdem
nur einmal. NFC-Aufkleber, die du in FilMaNH zuordnest, stehen dann auch in Spoolman, wo die Extended Firmware sie
sucht. Wie du die Verbindung einrichtest, steht unter [Spoolman](#spoolman).

### Weitere Drucker (experimentell)

FilMaNH liest auch Klipper-Drucker, Creality, Prusa, Anycubic, Elegoo und Flashforge. Diese Anbindungen sind nach den
Quellen offener Projekte gebaut und im Simulator geprüft, aber noch an keinem echten Gerät erprobt. Hast du so einen
Drucker? Dann hilft uns eine kurze [Rückmeldung](https://github.com/NikolausH76/FilMaNH/issues).

**Das brauchst du:**

| Marke | Modelle | Am Drucker einschalten | FilMaNH fragt nach |
|---|---|---|---|
| Klipper | alle mit Moonraker, z.B. Qidi, Sovol, Voron, Elegoo Neptune 4 | nichts | API-Schlüssel, falls eine Anmeldung nötig ist |
| Creality | K1- und K2-Familie, Hi, Ender-3 V3, K3 | nichts | nichts |
| Prusa | MK3.5, MK3.9, MK4/MK4S, MINI, XL, CORE One | nichts | Passwort unter **Einstellungen › Netzwerk › PrusaLink** |
| Anycubic | Kobra 3, Kobra 4, Kobra S1, Kobra X | **LAN-Modus** | nichts |
| Elegoo | Centauri Carbon | nichts | nichts |
| Elegoo | Centauri Carbon 2 | **LAN-Modus** | Zugangscode, falls vergeben |
| Flashforge | Adventurer 5M und 5M Pro, AD5X, Creator 5 und 5 Pro, Guider 4 | meist **LAN-Modus** | Zugangscode („Check Code“, 8 Zeichen) |

**Vorsicht beim LAN-Modus:** Solange er an ist, gehen die App des Herstellers und das Drucken über seine Cloud nicht.
Mit neuerer Firmware nimmt Anycubic den Drucker dabei auch aus deinem Konto, und dort bleibt er entfernt, wenn du den
Modus wieder ausschaltest. Du findest ihn am Drucker unter **Einstellungen › Netzwerk › LAN-Modus**, bei Flashforge in
den Netzwerk-Einstellungen. Dort steht auch der Check Code.

**Das bekommst du** (ohne Wechselsystem heißt der Platz **extern**):

| Marke | Plätze | Verbrauch | Licht | Live |
|---|---|---|---|---|
| Klipper | **Köpfe**, **MMU** (Happy Hare), **AFC**, **QIDI Box** | aus der Druckdatei | wenn ein Ausgang als Licht benannt ist, z.B. `caselight` | erste Kamera in Moonraker |
| Creality | CFS mit **A** bis **D** | aus der Dateiliste des Druckers | wenn der Drucker eins meldet | nur ältere Firmware, Standbilder |
| Prusa | **MMU**, beim XL **Köpfe** | aus der Druckdatei | nein | nein |
| Anycubic | **ACE** mit **Slot 1** bis **4** | vom Drucker, oft erst nach dem Ende | nur Kobra S1 | ja, nach einigen Sekunden |
| Elegoo | **Canvas** mit **Slot 1** bis **4** | kurz nach dem Ende | ja | ja |
| Flashforge | AD5X: **IFS** mit **Slot 1** bis **4**, Creator 5: **Köpfe** | vom Drucker | 5M Pro und Creator 5 | wenn eine Kamera da ist |

Gut zu wissen:

- **Abgebrochene Drucke** schätzt FilMaNH, wenn der Drucker keine Schicht meldet: bei Creality und Flashforge nach dem
  Fortschritt, bei Prusa nach der Druckzeit.
- **Von Hand eintragen** musst du den Verbrauch bei Elegoo für Dateien vom USB-Stick und am Creator 5, wenn mehr als
  eine Spule in Frage kommt. Er nennt nur die Summe.
- **War FilMaNH aus,** holt es Drucke bei Klipper, Creality und Elegoo aus dem Verlauf des Druckers nach. Prusa,
  Anycubic und Flashforge führen keinen. Ein abgebrochener Druck am Centauri Carbon 2 steht danach unter [Ende
  offen](#ende-offen).
- **Kamera:** Ist sie bei Anycubic, Elegoo oder Flashforge aus, schaltet FilMaNH sie für das Live-Bild ein und danach
  wieder aus. Der Anycubic macht dabei sein Licht an. Bleibt das Bild bei Elegoo aus, schließ andere Programme, die es
  zeigen. Der Drucker lässt nur wenige Zuschauer zu.
- **Speicher** zeigt und löscht Druckdateien bei allen außer Flashforge, nie während eines Drucks.
- **Spoolman** an einem Klipper-Drucker funktioniert wie beim [U1](#snapmaker-u1).
- Kobra 2 und ältere Anycubic-Drucker gehen nicht.

### Spule zuordnen

![Spule zuordnen](bilder/12-zuordnen.png)

Klick auf einen Slot, und FilMaNH fragt: **Welche Spule steckt in diesem Slot?** Passende Spulen stehen oben, dann die
freien, zuletzt die aus anderen Slots. Wählst du eine aus einem anderen Slot, zieht sie hierher um. **Slot ist leer**
löst die Zuordnung.

Kennt FilMaNH die Spule noch nicht, legt **Neue Spule …** sie an und ordnet sie gleich zu. Das klappt auch, während
der Druck schon läuft.

### Abgleich mit dem Drucker

![Abgleich](bilder/11b-abgleich.png)

Bambu-Drucker melden, was in ihren Slots eingestellt ist. Passt das nicht zu deinen Spulen, fragt FilMaNH nach. Die
Knöpfe sind schon die Antworten:

- **Welche Spule steckt drin?** Material, Farbe oder RFID-Chip sind anders als bei der zugeordneten Spule, oder es ist
  noch keine zugeordnet. Klick auf **#… steckt drin** oder such mit **Andere Spule …** die richtige.
- **… ist leer. … herausgenommen?** Der Drucker sieht kein Filament mehr. **Ja, herausgenommen** löst die Zuordnung,
  **Steckt noch drin** behält sie, z.B. wenn nur das Filament ausgefahren ist.

Bei Spulen ohne Bambu-Chip kann der Drucker die Farbe nicht sehen. Er meldet dann nur, was am Drucker oder im Slicer
eingestellt wurde. Deine Antwort gilt, bis er etwas Neues meldet.

### Wartung

![Wartung](bilder/10b-wartung.png)

Auf der Seite des Druckers steht sein Wartungsplan. FilMaNH zählt die Druckstunden mit und erinnert dich, wenn etwas
fällig ist. Zum Start schlägt es passend zum Modell vor:

| Aufgabe | Abstand |
|---|---|
| Düse prüfen, Hotend reinigen | alle 200 Druckstunden |
| Führungen reinigen und ölen, Z-Spindeln schmieren | alle 3 Monate |
| Riemenspannung prüfen | alle 6 Monate |
| Kohlefaserstangen reinigen (X1 und P1) | alle 30 Tage |
| Luftfilter prüfen (geschlossene Drucker) | alle 6 Monate |

**Erledigt** zählt von vorn. **Ändern** passt eine Aufgabe an oder löscht sie, **Aufgabe hinzufügen** legt eigene an.

## 7. Druckdatei prüfen

![Druckdatei prüfen](bilder/13-druckdatei.png)

Reicht das Filament? Das klärst du vor dem Druck: Exportiere die geslicte Platte in Bambu Studio oder OrcaSlicer als
`.gcode.3mf` und zieh die Datei auf das FilMaNH-Fenster. Oder klick auf **Druckdatei prüfen**.

FilMaNH zeigt dir, welche Spulen reichen, was der Druck ungefähr kostet und wie lange er dauert. Dauern Drucke auf
diesem Drucker erfahrungsgemäß anders, als der Slicer sagt, steht die erwartete Dauer vor seiner Angabe.

Steht da **reicht zusammen**, reicht keine Spule allein, aber zwei gleiche nacheinander. Hat die Datei mehrere Platten,
wählst du sie oben. **Verkaufspreis** rechnet aus, was du für das Teil nehmen könntest, siehe
[Projekte](#10-projekte). **Einplanen …** übernimmt den Druck in den Druckplan.

## 8. Druckplan

![Druckplan](bilder/57-druckplan.png)

Der Druckplan verteilt deine Drucke auf die Drucker und sagt dir, was als Nächstes dran ist. FilMaNH plant nur.
Gestartet wird wie bisher im Slicer oder am Drucker.

**Einen Druck einplanen:** Zieh die geslicte Datei (`.gcode.3mf`) auf die Seite oder klick auf **Druck einplanen …**.

![Druck einplanen](bilder/58-einplanen.png)

Sag FilMaNH, wie oft, bis wann, für welchen Auftrag und ob der Druck **über Nacht laufen** darf. Sofort siehst du, auf
welchem Drucker und wann er dran wäre, ob er rechtzeitig fertig wird und ob das Filament reicht. Hast du noch keine
Datei, legt **Nur vormerken** ihn mit einem Namen ab.

**Auf der Seite** findest du:

- **Als Nächstes:** Je Drucker der nächste Druck und ob sein Filament schon eingelegt ist. **Öffnen** öffnet ihn im
  Slicer.
- **Zeitstrahl:** Eine Zeile je Drucker. Zieh einen Druck an eine andere Stelle oder auf einen anderen passenden
  Drucker. Dort bleibt er, bis du ihn mit rechts anklickst und **Automatisch einplanen** wählst. **Liste** zeigt
  dasselbe nach Tagen.
- **Filament für den Plan:** Was alle Drucke zusammen brauchen und ob es reicht.
- **Noch nicht eingeplant:** Alles Vorgemerkte. **Datei wählen …** ergänzt die Druckdatei, **Einplanen** gibt ihm eine
  Zeit.

Ein Rechtsklick auf einen Druck bietet alles Weitere, z.B. **Bearbeiten …**, **Als gedruckt abhaken** und **Aus dem
Plan entfernen**.

**So wird verteilt:** Eine Datei kommt nur auf Drucker des Modells, für das sie geslict ist. Drucke mit Termin gehen
vor. In der Ruhezeit beginnt keiner, ein langer darf aber hineinlaufen. Danach zählt, wessen Filament schon eingelegt
ist und wo der Drucker am kürzesten stillsteht. Verzögert sich etwas, rechnet FilMaNH neu. Ruhezeit und Zeit zum
Wechseln stellst du unter [Einstellungen › Drucker](#drucker) ein.

**Abgehakt wird von selbst:** Startest du einen geplanten Druck, erkennt FilMaNH ihn und nimmt ihn aus dem Plan, sobald
er fertig ist. Bricht er ab, plant es ihn neu ein. Die Mitteilung am Ende eines Drucks nennt dir gleich den nächsten.

## 9. Verlauf

![Verlauf](bilder/14-verlauf.png)

Alle Drucke, Tag für Tag, mit Verbrauch und Kosten. Klick auf das Bild, um den Druck in 3D zu sehen, oder auf die Zeile
für alle Einzelheiten. Oben filterst du nach Zeitraum, Ergebnis, Drucker und Material. **CSV** exportiert die Liste für
Excel und Co.

**Löschen:** Hak die Drucke an, dann **Löschen** und **Wirklich löschen**. Druckdatei, Fotos und Zeitraffer gehen mit.
Der Verbrauch bleibt auf den Spulen gebucht.

### Druck im Detail

![Druck](bilder/15-druck.png)

**Bilder.** Das große Foto ist das letzte Bild des Zeitraffers. Dafür muss **Zeitraffer** beim Senden des Drucks an
gewesen sein. Drucker wie der P2S zeichnen auch ohne Zeitraffer auf, dann nimmt FilMaNH das letzte Bild davon. Eigene
Fotos ziehst du ins Fenster oder fügst sie mit **+** hinzu. **3D** zeigt das Modell in den Farben deiner Spulen.

**Zeitraffer.** Du kannst ihn abspielen und mit **Speichern …** sichern, am Mac gleich in einem Format, das QuickTime
abspielt. Fehlt er noch, holt **Zeitraffer suchen** ihn vom Drucker.

**Filament und Kosten.** Du siehst je Spule Menge, Spülabfall und Kosten, aufgeteilt in Material, Strom und Maschine.
Steht **Preis fehlt** da, hat eine Spule keinen Preis. Der Link daneben führt zu ihr.

**Gut geworden?** fragt FilMaNH nach jedem fertigen Druck: auf der Übersicht, beim Drucker und am Handy. **Ausschuss**
zählt ihn in der Auswertung als Fehldruck, ohne Antwort gilt er als gut. Die Frage verschwindet mit dem nächsten Druck,
spätestens nach einem Tag. Abschalten kannst du sie unter [Erfassung](#erfassung).

**Was du sonst tun kannst:**

- **Im Slicer öffnen** öffnet die aufbewahrte Druckdatei. Stammt das Modell von MakerWorld, führt **MakerWorld**
  dorthin.
- **Projekt** ordnet den Druck einem [Projekt](#10-projekte) zu, **Verkaufspreis** rechnet einen Preis für ihn aus.
- **Als Ausschuss markieren** (Menü **…**): Das Teil ist unbrauchbar und zählt in der Auswertung als Fehldruck.
- **Buchung zurücknehmen** (Menü **…**) gibt den Verbrauch zurück auf die Spulen. Danach bucht FilMaNH erst wieder, wenn
  du auf **Buchen** klickst.

#### Wenn etwas nicht stimmt

**Nicht gebucht – Spule wählen.** FilMaNH weiß nicht, von welcher Spule es abziehen soll. Entweder war im Slot keine
eingetragen, oder sie kam erst nach dem Druck hinein. Wähl die richtige und klick auf **Buchen**.

**Auf die falsche Spule gebucht.** Im Menü **…** **Buchung zurücknehmen**, die richtige Spule wählen, **Buchen**. Das
kann bei älteren Druckern wie P1S und A1 mini passieren. Sie melden nur beim Start, aus welchem Slot sie drucken. Lief
FilMaNH da noch nicht, nimmt es die eingetragene Spule mit gleichem Material und gleicher Farbe.

**Druckdatei nicht verfügbar.** Mit **Verbrauch eintragen …** trägst du Spule und Gramm selbst ein. Du musst nicht
warten: Der Knopf ist schon da, während FilMaNH nach dem Druck noch bis zu 15 Minuten sucht. Bei Bambu-Spulen schlägt
FilMaNH eine Menge aus der RFID-Anzeige vor, die ist aber grob. **Druckdatei neu suchen** im Menü **…** versucht es
noch einmal. Lief derselbe Druck schon einmal, nimmt FilMaNH die Angaben von damals und bucht von selbst. Name,
Schichtzahl und Dauer müssen dafür übereinstimmen.

**Die Druckdatei fehlt jedes Mal.** Dann legt der Drucker gesendete Dateien vielleicht nicht auf Stick oder Karte ab.
Beim X1, beim P2S und bei der H2-Reihe ist das ein Schalter in Bambu Studio: **Gerät › Druckoptionen › Gesendete
Dateien auf externem Speicher speichern**. Ist er aus, steht es auf der Seite des Druckers.

**Die Spule lief leer.** Meldet der Drucker sie als aufgebraucht, setzt FilMaNH sie auf 0 g und nimmt sie aus dem Slot.
Den Rest des Drucks bucht es von der nächsten: der Ersatzspule im AMS oder der, die du einlegst und zuordnest. Zeigt die
leere Spule noch einen Rest, hilft **Rest auf 0 setzen**.

**Spule im Druck gewechselt.** Dann steht das Filament in Abschnitten da, je Spule mit ihren Schichten. Jeder Abschnitt
wird einzeln gebucht.

**Objekte übersprungen.** Gebucht ist trotzdem die volle Menge der Druckdatei. Einmal wiegen, und der Bestand stimmt.

**Der Druck brach ab.** Der Grund steht oben, alle Fehler des Druckers unter **Meldungen des Druckers**.

### Ende offen

![Ende offen](bilder/16-druck-offen.png)

Manchmal weiß FilMaNH nicht, wie ein Druck ausging, zum Beispiel weil der Rechner aus war. Dann fragt es dich:
**Fertig gedruckt** oder **Abgebrochen …** mit der Schicht. Danach wird gebucht. Hat es den Druck nur als Datei auf der
Speicherkarte gefunden, gibt es auch **Nicht gedruckt**.

Damit das selten passiert, lass FilMaNH im Hintergrund laufen. Drucke, die komplett ohne FilMaNH liefen, findet es bei
Bambu-Druckern nur über die Speicherkarte oder den USB-Stick im Drucker. Steckt keins von beiden, sagt es die Seite des
Druckers.

## 10. Projekte

![Projekte](bilder/17a-projekte.png)

Ein Projekt fasst Drucke zusammen, die zusammengehören, etwa alle Teile einer Lampe. Du siehst Filament, Zeit und
Kosten auf einen Blick und bekommst einen Verkaufspreis dazu.

**Neues Projekt** legt eins an. Drucke fügst du mit **Drucke hinzufügen** dazu, oder du wählst das Projekt im Druck
selbst.

![Projekt](bilder/17b-projekt.png)

**Zukaufteile** sind alles, was nicht aus dem Drucker kommt: LED-Leiste, Schrauben, Versand. Mit **Zukaufteil
hinzufügen** trägst du Name, Menge und Stückpreis ein. Fotos vom Teil oder vom Beleg ziehst du auf die Zeile.
**Gesamtkosten** zählt Drucke und Zukaufteile zusammen.

**Der Verkaufspreis** entsteht so:

1. Druckkosten aus Material, Strom und Maschine
2. plus deine **Arbeitszeit** mal Stundensatz
3. plus **Zuschlag für Fehldrucke**. Liegen im Projekt schon Fehldrucke, sind ihre Kosten bereits dabei, und der
   Zuschlag wird entsprechend kleiner.
4. plus **Aufschlag**, dein Gewinn

Zukaufteile kommen ohne Zuschlag für Fehldrucke dazu. Den Aufschlag bekommen sie nur mit Häkchen, beim Versand lässt du
es zum Beispiel weg. Stundensatz und Vorgaben stehen unter [Einstellungen › Kosten](#kosten). Den Aufschlag kannst du je
Projekt ändern.

**Weiter damit:** **Angebot** und **Rechnung** legen einen Entwurf mit diesem Preis an, **Als Artikel anlegen …** macht
einen [Artikel](#artikel) daraus. **Drucken …** gibt eine Übersicht auf A4 aus, **CSV** exportiert die Drucke.

**Fertig?** **Abschließen** legt das Projekt zur Seite, **Wieder öffnen** holt es zurück. **Projekt löschen** entfernt
nur das Projekt und seine Fotos. Die Drucke bleiben.

## 11. Modelle

![Modelle](bilder/17-modelle.png)

Dein Katalog: alle Druckmodelle von deiner Festplatte an einem Ort, mit Bild. Bei geslicten Dateien siehst du gleich,
wie lange der Druck dauert und ob das Filament reicht. Was du schon gedruckt hast, ist auch dabei.

**Modelle hinzufügen:** Zieh Ordner oder Dateien ins Fenster oder klick auf **Hinzufügen …**. FilMaNH liest 3MF, STL,
STEP und OBJ. **Die Dateien bleiben, wo sie sind.** FilMaNH verschiebt und löscht dort nichts von selbst.

- **Unterordner als Sammlungen übernehmen** macht aus jedem Unterordner eine Sammlung.
- **Neue Dateien im Ordner von selbst aufnehmen** schaut beim Start und alle zehn Minuten nach. Sofort geht es unten bei
  **Ordner** im Menü **…** mit **Jetzt durchsuchen**. **Aus dem Katalog
  nehmen** entfernt dort nur den Eintrag, der Ordner selbst bleibt.
- Dateien, die nur in iCloud oder OneDrive liegen, stehen im Katalog, werden aber nicht heruntergeladen. Ihr Bild
  erscheint, sobald sie auf dem Rechner sind.

**Finden:** Filter wie **Favoriten**, **Will ich drucken**, **Nie gedruckt** und **Filament reicht** stehen oben,
darüber deine **Sammlungen**. Mit einem Rechtsklick auf ein Modell merkst du es, legst es in eine Sammlung, planst es
ein oder blendest es aus. **Mehrere auswählen** macht das für viele auf einmal.

![Modell](bilder/18-modell.png)

**Ein Modell öffnen:** Links findest du Bild, Schlagworte, Notiz und die Herkunft, etwa den Link zur Seite, von der es
stammt. Rechts stehen deine Drucke davon mit Kosten und Dauer.

- **Drucken** zeigt jede geslicte Datei. **Einplanen …** setzt sie in den [Druckplan](#8-druckplan), **Im Slicer
  öffnen** öffnet sie. Ungeslicte Dateien haben noch keine Druckzeit und keine Kosten.
- **Dateien** nimmt weitere Dateien auf, z.B. das Projekt aus dem Slicer. Angehängte legt FilMaNH als Kopie ab. Was du
  zuletzt im Slicer offen hattest, schlägt es zum **Anhängen** vor.
- Im Menü **…** legt **Mit anderem Modell zusammenführen** zwei Versionen zusammen. **Abtrennen** löst einen Druck, der
  nicht dazugehört.

An der Station und in den Handy-Apps siehst du den Katalog, merkst Modelle und planst sie ein. Hinzufügen und ordnen
geht am Rechner.

### Kaputte Modelle reparieren

![Modell reparieren](bilder/18b-reparieren.png)

Manche Modelle aus dem Netz haben Löcher oder andere Fehler. FilMaNH prüft STL- und 3MF-Dateien und zeigt im Katalog,
was beim Slicen stören würde, z.B. **3 Löcher**. Der Filter **Defekt** listet alle davon. **Kleine Fehler, druckbar**
kannst du ignorieren.

1. Öffne das Modell und klick bei der Datei auf **Reparieren …**.
2. Vergleich vorher und nachher. Ziehen dreht beide Ansichten, das Mausrad zoomt.
3. **Speichern** legt eine neue Datei neben das Original, z.B. „Badeente repariert.stl“. Das Original bleibt, wie es
   ist.

Fehlt viel, z.B. die Rückseite bei einem 3D-Scan, schätzt FilMaNH die Fläche und zeigt sie orange. Sieh dir das Ergebnis
dann genau an.

In 3MF-Projekten bleiben Platten, Bemalung und Einstellungen erhalten. Nur aus PrusaSlicer-Projekten wird eine STL.
Repariert wird auf deinem Rechner, hochgeladen wird nichts.

### Doppelte Modelle

![Doppelte Modelle](bilder/18c-doppelte.png)

Liegt dasselbe Modell mehrmals auf der Festplatte, erscheint im Katalog der Filter **Doppelt**. Ein Klick zeigt, was
mehrfach da ist:

- **Gleiche Datei**: Der Inhalt stimmt genau überein. **In den Papierkorb …** räumt die überzählige Datei nach einer
  Rückfrage weg. Vorher vergleicht FilMaNH beide noch einmal, und eine Datei bleibt immer.
- **Gleiche Form**: Dasselbe Modell steht zweimal im Katalog, z.B. als STL und als 3MF. **Zusammenlegen …** macht
  daraus einen Eintrag, beide Dateien bleiben. **Getrennt lassen** blendet den Hinweis aus.

## 12. Auswertung

![Auswertung](bilder/19-auswertung.png)

Wohin geht das Filament, und was kostet es? Oben wählst du Drucker und Zeitraum. Klickst du bei **Kosten je Monat** auf
einen Monat, zeigt die ganze Seite nur ihn. **Zurück** führt wieder heraus.

- **Kennzahlen** vergleichen mit dem Zeitraum davor. **Ausschuss** sind Drucke, die nach der ersten Schicht abgebrochen
  oder von dir als Ausschuss markiert wurden. **Spülabfall** ist das Filament, das beim Farbwechsel verloren geht, samt
  Spülturm.
- **Wofür das Geld geht** teilt die Kosten auf: Material, Spülabfall, Strom und Maschine.
- **Je Material**, **Je Drucker**, die teuersten **Modelle** und **Spülabfall je Modell** zeigen, wo sich Sparen lohnt.

![Farben und Druckzeiten](bilder/19b-auswertung-zeiten.png)

- **Farben:** Was du am meisten druckst. Je mehr Gramm, desto breiter.
- **Wann gedruckt wird:** Druckstunden nach Wochentag und Uhrzeit, dazu die **Auslastung** jedes Druckers.
- **Abbruchgründe:** Die häufigsten Meldungen abgebrochener Drucke.

![Feuchte und Schätzung](bilder/19c-auswertung-feuchte.png)

- **Feuchte und Fehldrucke:** Gehen bei feuchtem Filament mehr Drucke schief? Die Antwort gibt es ab 20 Drucken mit
  Messwert aus dem AMS. Abschalten kannst du das unter Einstellungen › Erfassung.
- **Schätzung und Wirklichkeit:** Wie weit der Slicer bei Zeit und Gewicht danebenliegt.
- **Lager:** Was dein Bestand wert ist, welche Spulen seit über 6 Monaten niemand angefasst hat und welche seit über 60
  Tagen offen und ungetrocknet sind. Das gilt immer für heute, egal welcher Zeitraum gewählt ist.

Frühere Drucke, die du von der Speicherkarte übernommen hast, zählen hier nicht mit.

## 13. Einkauf

![Einkauf](bilder/20-einkauf.png)

Damit dir nicht mitten im Projekt das Filament ausgeht: Leg für ein Filament einen **Mindestbestand** in Spulen fest,
entweder hier oder unter Spule › Bearbeiten.

- **Nachkaufen:** Filamente unter ihrem Mindestbestand, mit Händler und letztem Preis. Fast leere Spulen zählen nicht
  als Bestand. **Gekauft** legt die neue Spule gleich an, **Liste kopieren** kopiert die Liste zum Mitnehmen.
- **Bald leer** zeigt Filamente, die bei deinem Verbrauch der letzten 90 Tage keine 4 Wochen mehr reichen, auch ohne
  Mindestbestand.
- **Fast leer, ohne Mindestbestand:** Hier trägst du ihn gleich nach.

## 14. Verkauf

Wer Drucke verkauft, schreibt hier Angebote und Rechnungen, behält Zahlungen im Blick und bereitet die Steuer vor.
Gedacht ist das für Firmen in Deutschland und Österreich. Jede Rechnung ist zugleich eine E-Rechnung (ZUGFeRD, Profil
EN 16931): ein PDF zum Lesen, mit eingebetteten Daten für Buchhaltungsprogramme.

FilMaNH erstellt die Belege und bereitet die Zahlen auf. Buchführung und Steuererklärung bleiben bei dir oder deinem
Steuerbüro.

### Die erste Rechnung

1. **Firma eintragen:** Einstellungen › **Firma**. Mit dem Namen erscheint **Verkauf** in der Seitenleiste.
2. **Nummer prüfen:** Hast du bisher mit einem anderen Programm geschrieben, trag unter **Nummern** die nächste freie
   ein.
3. **Rechnung anlegen:** In **Rechnungen** auf **+**. Tipp den Namen des Kunden, dann was du verkaufst, Menge und Preis.
   Rechts siehst du das fertige PDF.
4. **Ausstellen:** Ab jetzt hat die Rechnung ihre Nummer und lässt sich nicht mehr ändern.
5. **Verschicken:** Mit **E-Mail** oder als **PDF**. Ist das Geld da, klick auf **Bezahlt …**.

Bei größeren Bestellungen lohnt sich ein [Auftrag](#aufträge). Er hält alles zusammen, vom Angebot über Drucke und
Lieferschein bis zur Zahlung. Verkaufst du immer wieder dasselbe, leg dafür [Artikel](#artikel) an.

Rechnungen ansehen, Zahlungen eintragen und Wiedervorlagen abhaken kannst du auch am [iPhone](iphone.md), auf
[Android](android.md) und an der [Station](station.md).

### Firma

![Firma](bilder/32-einst-firma.png)

Einstellungen › **Firma** enthält alles, was auf deinen Belegen steht. Rechts siehst du eine Beispielrechnung damit.

- **Anschrift und Kontakt:** Name, Inhaber oder Geschäftsführung, Anschrift, Handelsregister.
- **Steuer:** **Kleinunternehmer** oder **Mit Umsatzsteuer**, dazu Steuernummer und USt-IdNr. Was du mit Umsatzsteuer
  sonst noch einstellst, steht unter [Steuer](#steuer).
- **Bank und PayPal:** Die IBAN steht auf jeder Rechnung, daneben ein GiroCode, den Banking-Apps scannen. Unter
  **Weitere Konten** trägst du z.B. ein Tagesgeldkonto ein.
- **Briefkopf:** Logo (PNG, JPG oder SVG) und Farbe. Mehr Gestaltung bietet der [Briefbogen](#briefbogen).
- **Nummern:** Für jede Belegart die nächste Nummer. **Ändern …** legt den Aufbau fest, z.B. RE-2026-0001, und ob die
  Zählung jedes Jahr, jeden Monat oder nie neu beginnt. FilMaNH notiert jede Änderung, das ist dein Nachweis für einen
  Sprung in den Nummern.
- **Vorgaben:** Sprache, Zahlungsziel, Skonto, Gültigkeit von Angeboten, Mahnfrist und Mahngebühr für neue Belege.
- **Bruttopreise für Privatkunden:** Neue Belege an Privatleute beginnen mit Preisen inklusive Umsatzsteuer.
- **Verzugshinweis für Privatkunden** (nur Deutschland): Mit diesem Satz auf der Rechnung sind auch Privatkunden 30 Tage
  nach Fälligkeit im Verzug, ohne Mahnung (§ 286 Abs. 3 BGB).

### E-Mail

FilMaNH kann Belege und Mahnungen direkt verschicken. Dafür trägst du unter **Einstellungen › E-Mail** dein Postfach
ein. Ohne Postfach öffnet sich dein Mailprogramm.

E-Mail-Adresse und Passwort genügen meist, den **Mailserver** findet FilMaNH selbst. Schick dir dann mit **Testmail
senden** eine Probe.

- Einige Anbieter verlangen ein eigenes Passwort für Mailprogramme (App-Passwort), etwa Gmail, iCloud und Yahoo.
- Adressen von Outlook.com und Hotmail gehen nicht. Microsoft nimmt dort kein Passwort mehr an.
- **Absender je Zweck:** Rechnungen, Mahnungen, Angebote und Kontakt können eigene Absender haben. Leer gilt das
  Postfach oben.
- **Kopie in „Gesendet“ ablegen** legt jede Mail auch in deinem Postfach ab. Abgerufen werden Mails nie.

Vor dem Senden siehst du immer die fertige Mail und kannst alles ändern. Erst **Senden** schickt sie ab. Das Passwort
liegt im Schlüsselbund des Rechners. Ist eine Station das Hauptgerät, verschickt sie die Mails, und das Passwort liegt
verschlüsselt auf ihr.

### Kunden

![Kunden](bilder/34-kunden.png)

**+** legt einen Kunden an, ein Doppelklick bearbeitet ihn. Firmen, Privatleute, Archiv und Schlagworte filterst du
oben. Das Suchfeld findet jede Angabe, auch Ansprechpartner und USt-IdNr.

![Kunde bearbeiten](bilder/41-kunde-bearbeiten.png)

- **Kunde:** Firma oder privat, Anschrift und Kontakt. Behörden in Deutschland brauchen die **Leitweg-ID**. Die
  Kundennummer vergibt FilMaNH, wenn du keine einträgst.
- **Ansprechpartner** (bei Firmen): Der **Hauptkontakt** steht in neuen Belegen und in der Anrede.
- **Lieferanschriften:** Die mit **Vorgabe für neue Belege** kommt von selbst auf den Beleg.
- **Konditionen:** Was du mit diesem Kunden vereinbart hast, etwa Zahlungsziel, Skonto, Rabatt, netto oder brutto. Neue
  Belege übernehmen es.
- **Notiz:** Nur für dich.

Einige Konditionen haben es in sich:

- **Zahlungsart Lastschrift** trägt das SEPA-Mandat des Kunden in neue Rechnungen ein, ohne Skonto, siehe
  [Lastschriften](#lastschriften).
- **Versand** merkt sich, ob der Kunde Post, E-Mail oder **E-Mail mit XRechnung** möchte, und hebt im Beleg den
  passenden Knopf hervor.
- **Rechnungs-E-Mail** und **Kopie an** gelten für Rechnungen, Korrekturen, Mahnungen und Kontoauszüge. Alles andere
  geht an den Ansprechpartner.
- **Briefanrede** bildet FilMaNH selbst, z.B. „Sehr geehrte Frau Dr. Muster,“. Nur wenn sie anders lauten soll, trägst
  du etwas ein.
- **Mahnsperre** nimmt den Kunden vom Mahnen aus, auf Wunsch bis zu einem Datum.

**USt-IdNr. prüfen:** **Prüfen** fragt beim EU-Dienst VIES nach, ob die Nummer gültig ist. Nur auf deinen Klick, dabei
gehen sie und deine eigene Nummer an die EU. Mit eigener USt-IdNr. bekommst du eine **Bestätigungsnummer** als Nachweis.

**Kunden übernehmen:** Im Menü **…** oben liest **Importieren …** eine CSV-Datei (z.B. aus Lexware Office, sevdesk oder
Excel) oder eine vCard. In der **Vorschau** siehst du, was ankommt. Kunden, die es schon gibt, bleiben weg, außer du
hakst sie an. Exportieren geht dort ebenso.

**Doppelt angelegt?** **Zusammenführen …** im Menü **…** des Kunden verschiebt Belege, Aufträge und alles andere zum
richtigen und löscht den doppelten. Kunden mit Belegen lassen sich sonst nur archivieren.

### Kundenakte

![Kundenakte](bilder/39-kundenakte.png)

Klick einen Kunden an, und rechts steht seine Geschichte: Umsatz, offene Beträge, wie schnell er zahlt, dazu
Ansprechpartner, Aufträge, Belege und Zahlungen. Ein Klick öffnet jeden Eintrag. Das **Änderungsprotokoll** hält fest,
wann welche Angabe geändert wurde.

**Aktivitäten:** Notiere Anrufe, Mails und Treffen mit **+**. Eine **Wiedervorlage** erinnert dich an einem bestimmten
Tag. Ist sie fällig, steht sie auch in der Übersicht unter **Zu erledigen**.

**Bekannte Konten:** FilMaNH merkt sich, von welcher IBAN ein Kunde zahlt, und erkennt ihn im nächsten Kontoauszug
daran. **Vergessen** entfernt eine.

**Kontoauszug …** (Menü **…**) stellt dem Kunden seine Rechnungen auf deinem Briefbogen zusammen. **Offene Posten**
zeigt, was noch zu zahlen ist, **Zeitraum** alle Bewegungen mit Saldo. Du sicherst ihn als PDF oder schickst ihn per
E-Mail. Belege in fremder Währung sind nicht dabei.

**Datenschutz:** Auch das steht im Menü **…**.

- **Datenauskunft exportieren …** (Art. 15 DSGVO): Alle Daten und Belege des Kunden als ZIP, dazu ein Text mit den
  Pflichtangaben.
- **Sperren (Datenschutz) …:** Möchte ein Kunde gelöscht werden, dessen Belege du noch aufbewahren musst, löscht das
  sofort alles, was nicht auf den Belegen steht. Der Rest bleibt gesperrt im Archiv, bis die Frist abläuft. **Sperre
  aufheben** gibt ihn wieder frei, Gelöschtes kommt aber nicht zurück.
- **Anonymisieren …:** erst, wenn alle Aufbewahrungsfristen abgelaufen sind. Dann verschwinden Belege, Zahlungen und
  Protokoll endgültig, nur die Kundennummer bleibt. Die Fristen stehen unter [Archiv](#archiv).
- **Löschen …:** Nur für Kunden ohne ausgestellte Belege.

### Artikel

![Artikel](bilder/42-artikel.png)

Was du öfter verkaufst, legst du mit **+** als Artikel an: Name, Preis, Einheit, fertig. Tippst du später im Beleg
seinen Namen, seine Nummer oder EAN, übernimmt FilMaNH alles.

- **Staffelpreise:** Ab einer bestimmten Menge gilt ein anderer Preis. Im Beleg passt er sich der Menge an, solange du
  ihn nicht selbst änderst.
- **Kosten je Einheit:** Daraus rechnet FilMaNH die **Marge**. Liegt der Preis unter den Kosten, steht **unter Kosten**
  da. **Preis-Check** heißt: Der Aufschlag aus Einstellungen › Kosten wird nicht erreicht.
- **EAN, Warennummer, Ursprungsland:** Für E-Rechnung und Zoll.

**Aus einem Projekt:** **Als Artikel anlegen …** im Projekt übernimmt Verkaufspreis und Selbstkosten je Stück. Die
Kosten folgen dem Projekt danach von selbst, etwa wenn Drucke dazukommen. Warte damit, bis alle Drucke gebucht sind
und alle Spulen einen Preis haben. Sonst fehlen die Kosten und der Preis wird zu niedrig.

**Aus einer Liste:** **Importieren …** im Menü **…** oben liest eine CSV-Datei. Nur die Spalte **Name** ist Pflicht.
Staffelpreise stehen als „Menge: Preis“, mehrere mit „|“ getrennt, z.B. „10: 11,50 | 50: 10“. Was sich nicht lesen
lässt, zeigt die **Vorschau**. Schon vorhandene Artikel bleiben weg, außer du hakst sie an.

Artikel, die in einem Beleg stehen, lassen sich nicht löschen, nur archivieren. FilMaNH schlägt sie dann nicht mehr vor.

#### Bestand und Lagerplatz

![Artikel mit Bestand](bilder/63-artikel-bestand.png)

Du druckst auf Vorrat? Öffne den Artikel und klick auf **Bestand führen …**. FilMaNH weiß dann, wie viele fertig sind
und wo sie liegen. Für Leistungen lässt du es einfach aus.

- **Entnehmen …** und **Einlagern …** ändern den Bestand, **Zählen …** setzt ihn auf die gezählte Menge. Vertan? Im
  **Verlauf** nimmt **Rückgängig** eine Buchung zurück.
- **Lagerplatz** und **Mindestbestand** änderst du mit einem Klick darauf.

**Vieles bucht FilMaNH selbst:**

- Ein fertiger Druck kommt ins Lager, wenn seine Druckdatei mit dem Artikel verknüpft ist. Abgebrochene Drucke und
  Ausschuss zählen nicht. Abschalten kannst du das mit **Fertige Drucke von selbst einlagern**.
- Ein ausgestellter Lieferschein nimmt die Artikel heraus, eine Rechnung nur, was noch kein Lieferschein erfasst hat.
  Ein Storno bucht zurück.
- Reicht der Bestand nicht, kannst du trotzdem ausstellen. Er steht dann im Minus.

**Nachdrucken:** Mit **Druckdatei verknüpfen …** sagst du FilMaNH, welche Datei zum Artikel gehört und wie viele Stück
ein Druck ergibt. Fällt der Bestand unter das Minimum, steht der Artikel unter **Nachdrucken**. **Einplanen …** legt
so viele Drucke in den [Druckplan](#8-druckplan), dass es wieder reicht.

**Etikett …** druckt Name und Nummer, auf Wunsch mit Preis, Lagerplatz, QR-Code und Strichcode. Wer den Code am Rechner,
an der Station oder mit dem Handy scannt, landet beim Artikel. Drucker und Vorlagen sind dieselben wie bei den
[Spulen](#etiketten).

![Etikett für einen Artikel](bilder/64-artikel-etikett.png)

### Aufträge

![Aufträge](bilder/43-auftraege.png)

Ein Auftrag hält alles zusammen, was zu einer Bestellung gehört: Angebot, Drucke, Lieferschein, Rechnung, Arbeitszeit
und Dateien. Du siehst jederzeit, was fertig ist, was noch geliefert und was noch berechnet werden muss.

**+** legt einen Auftrag an, Titel, Kunde und Liefertermin genügen. Eine **Priorität** hebt eilige hervor. Hast du
schon ein Angebot ausgestellt, macht **Auftrag anlegen** in dessen Menü **…** einen Auftrag daraus. Bedarfs- und
Alternativpositionen kommen nicht mit.

Die Liste ist nach Liefertermin sortiert, überschrittene Termine sind rot. Oben stehen vier Zahlen:

- **Auftragsbestand:** Was du für beauftragte Aufträge noch berechnen kannst
- **In Aussicht:** Der Wert deiner Anfragen und Angebote
- **Offene Forderungen:** Was dir Kunden noch schulden
- **Termin überschritten:** Was dringend ist

Löschen lässt sich ein Auftrag nur, solange kein Beleg ausgestellt ist. Sonst markierst du ihn mit einem Rechtsklick als
storniert oder verloren.

#### Im Auftrag

![Auftrag](bilder/44-auftrag.png)

Jede Änderung ist sofort gesichert. Unter **Positionen** steht, was der Kunde bestellt hat. Zwei Balken zeigen je
Position, wie viel geliefert und wie viel berechnet ist. Führst du für einen Artikel [Bestand](#bestand-und-lagerplatz),
siehst du auch, was auf Lager liegt und was noch fehlt. **Einplanen …** druckt den Rest nach.

**Der Status läuft mit.** Du musst ihn nicht pflegen, er folgt Belegen, Drucken und Zeiten:

| Status | Das ist passiert |
|---|---|
| **Anfrage** | noch kein Beleg ausgestellt |
| **Angeboten** | ein Angebot ist ausgestellt |
| **Beauftragt** | Angebot angenommen, Auftragsbestätigung oder erste Rechnung ausgestellt |
| **In Arbeit** | es wurde gedruckt, Zeit erfasst oder ein Teil geliefert oder berechnet |
| **Fertig** | alle Projekte des Auftrags sind abgeschlossen |
| **Geliefert** | alle Positionen sind geliefert |
| **Berechnet** | alle Positionen sind berechnet |
| **Bezahlt** | alles ist berechnet und keine Rechnung mehr offen |
| **Verloren** | alle Angebote sind abgelehnt |

Ein Klick auf den Status setzt ihn von Hand, auch auf **Storniert**. Ein Punkt dahinter zeigt das an. **Status aus den
Belegen** lässt ihn wieder mitlaufen.

Ohne Positionen nimmt der **Auftragswert** die Auftragsbestätigung oder das jüngste Angebot, das nicht abgelehnt ist.

#### Belege aus dem Auftrag

**Beleg** legt den nächsten Entwurf an und füllt ihn mit dem, was noch offen ist:

- **Angebot** und **Auftragsbestätigung:** alle Positionen
- **Lieferschein:** was noch nicht geliefert ist
- **Rechnung über das Offene** und **Proformarechnung:** was noch nicht berechnet ist
- **Anzahlungsrechnung …:** ein Anteil (vorgeschlagen 30 %) oder ein fester Betrag
- **Teilrechnung …:** die Positionen, die du anhakst
- **Schlussrechnung:** der Rest, die Anzahlungen schon abgezogen. Nach einer Anzahlung legt auch **Rechnung über das
  Offene** sie an.

Kunde, Bestellnummer, Lieferanschrift und Projekt kommen mit. Hast du schon Belege ohne Auftrag geschrieben, holt sie
**Belege zuordnen …** im Menü **…** dazu. Sie zählen in den Summen mit, ändern aber den Stand der Positionen nicht.
**Eingangsrechnung erfassen** ordnet dem Auftrag eine Ausgabe zu.

#### Fertigung und Zeiten

**Fertigung** zeigt die [Projekte](#10-projekte) des Auftrags und wie weit ihre Drucke sind. **Projekt anlegen**
beginnt ein neues, **Projekt zuordnen …** nimmt ein vorhandenes. Sind die ersten Teile fertig, steht **Teillieferung
möglich** da.

**Zeiten:** Tipp die Tätigkeit ein und klick auf **Starten**. Die Stoppuhr läuft weiter, auch wenn du FilMaNH beendest.
**Stoppen** rundet auf volle Minuten auf. Vergessen? **Zeit erfassen** trägt nach.

**Abrechnen** macht aus allen offenen abrechenbaren Zeiten eine Rechnung im Entwurf, je Tätigkeit eine Position.
Löschst du den Entwurf, sind die Zeiten wieder offen.

#### Nacharbeit

![Nacharbeit](bilder/44b-nacharbeit.png)

Nach dem Drucken geht es oft weiter: Stützen ab, schleifen, prüfen, verpacken. **Nacharbeit …** unter den Positionen
legt je Position fest, was zu tun ist. **Für künftige Aufträge am Artikel merken** übernimmt die Schritte beim
nächsten Auftrag von selbst.

Ein Klick auf einen Schritt hakt alle Stück ab, noch ein Klick nimmt das zurück. Mit einem Rechtsklick trägst du nur
einen Teil ein, z.B. 12 von 25. Der Auftrag wird erst **Fertig**, wenn alle Schritte erledigt sind. Abhaken kannst du
auch an der Station und mit dem Handy.

#### Termine im Kalender

Mit **In den Kalender** landet ein Termin im Kalender deines Rechners. Das Kalendersymbol dafür steht neben dem
Liefertermin eines Auftrags und an jeder offenen Wiedervorlage in der Kundenakte. Bei offenen Rechnungen findest du
**In den Kalender** im Menü **…**, eingetragen wird der Tag, an dem sie fällig sind.

Dein Kalender zeigt den Eintrag, und du bestätigst ihn. Verschiebt sich der Termin später, klick noch einmal darauf
und lösch den alten Eintrag, falls er noch da ist. Ist ein Termin vorbei, verschwindet der Knopf. Mit dem Handy geht
es genauso.

#### Nachkalkulation

![Nachkalkulation](bilder/45-nachkalkulation.png)

Hat sich der Auftrag gelohnt? **Nachkalkulation** stellt **Plan** und **Tatsächlich** gegenüber:

- **Deckungsbeitrag I:** Erlös minus Material, Strom, Maschine, Zukaufteile und Eingangsrechnungen
- **Deckungsbeitrag II:** davon noch deine Arbeit abgezogen, mit dem **Stundensatz für deine Arbeit** aus den
  Einstellungen
- **Marge:** was vom Erlös übrig bleibt

**Kosten über Plan** erscheint bei mehr als 10 % über dem Plan. Steht **Unvollständig** da, sind nicht alle Drucke gebucht,
oder eine Spule hat keinen Preis. Plankosten gibt es nur, wenn jede Position ein Artikel mit Kosten ist.

#### Dateien und Verlauf

**Dateien** nimmt Zeichnungen, 3D-Modelle, Fotos oder die Bestellung auf, bis 25 MB je Datei. Sie sind in jeder
Sicherung dabei. Der **Verlauf** hält fest, was wann passiert ist, und lässt sich nicht ändern.

#### Sammelrechnung

Mehrere Lieferscheine, eine Rechnung: Klick in **Angebote** mit rechts auf einen ausgestellten Lieferschein und wähle
**Sammelrechnung …**. Hak die Lieferscheine an, die mitkommen sollen, auch aus anderen Aufträgen desselben Kunden.
**Rechnung anlegen** macht daraus einen Entwurf, gegliedert nach Lieferscheinen. Sie tragen danach **berechnet**.
Löschst oder stornierst du die Rechnung, sind sie wieder offen.

#### Materialnachweis

Braucht dein Kunde einen Nachweis, womit gedruckt wurde? Für Lieferscheine zu einem Auftrag oder Projekt listet
FilMaNH je Druck Teil, Datum, Drucker, Material, Farbe, Spule und **Charge** auf. Im Entwurf hängt **Anhängen** ihn an
den Lieferschein, **Sichern …** speichert ihn als PDF. Beim ausgestellten Lieferschein findest du ihn im Menü **…**.
Die Charge kommt aus den Angaben deiner Spule.

### Angebote und Rechnungen

![Rechnungen](bilder/35-rechnungen.png)

**Angebote** enthält alles vor der Rechnung: Angebote, Auftragsbestätigungen, Lieferscheine und Proformarechnungen.
**Rechnungen** enthält Rechnungen, Korrekturen und Serien. **+** legt an, ein Klick mit rechts zeigt, was mit einem
Beleg geht. **Zu mahnen** zeigt überfällige Rechnungen, bei denen auch die letzte Mahnfrist vorbei ist.

#### Entwurf

![Neue Rechnung](bilder/36-rechnung.png)

Ein neuer Beleg ist ein **Entwurf**. Er wird beim Tippen gespeichert, rechts siehst du das PDF. Du kannst ihn jederzeit
ändern oder löschen.

- **Kunde:** Tipp Name, Nummer oder Ort. Einen neuen legst du gleich mit an. **Ohne Kundendaten** schreibt die Anschrift
  nur in diesen Beleg. Mit dem Kunden kommen seine Konditionen.
- **Datum:** Rechnungen tragen immer den Tag, an dem du sie ausstellst. **Leistungsdatum** ist ein Tag oder ein
  Zeitraum.
- **Zahlung:** **Noch offen** mit Zahlungsziel und auf Wunsch Skonto. Hat der Kunde schon bezahlt, wähl den Weg, dann
  bestätigt die Rechnung den Erhalt.
- **Steuer:** FilMaNH wählt den Steuerfall nach Land und USt-IdNr. und schreibt den passenden Hinweis auf den Beleg,
  z.B. bei Lieferungen in die EU, Steuerschuldnerschaft des Leistungsempfängers oder Ausfuhr. Ware in Länder außerhalb
  der EU, auch in die Schweiz, ist eine Ausfuhr. Für reine Leistungen dorthin, z.B. eine Konstruktion, wähl **Leistung
  außerhalb der EU, nicht steuerbar**.
- **Preise:** **Netto** oder **Brutto**. Beim Umschalten rechnet FilMaNH um.

**Bar bezahlt?** FilMaNH ist keine Kasse und führt kein Kassenbuch. Bareinnahmen erfasst du in deiner Kasse. Die
Rechnung hält nur fest, dass das Geld dort angekommen ist.

#### Positionen

![Angebot mit Überschrift und Bedarfsposition](bilder/46-angebot-positionen.png)

Beim Tippen schlägt FilMaNH Artikel und frühere Positionen vor, ↓ und Enter übernehmen. Enter im Preis der letzten Zeile
beginnt die nächste.

Das Menü **…** neben jeder Position bietet mehr:

- **Rabatt, Artikelnummer …:** Rabatt nur für diese Position, dazu Angaben für E-Rechnung und Zoll. Ein **Rabatt** unter
  den Summen gilt für den ganzen Beleg.
- **Überschrift, Text, Zwischensumme, Seitenumbruch:** Gliedern längere Belege.
- **Bedarfsposition** (auf Wunsch zusätzlich) und **Alternativposition** (statt einer anderen): Nur im Angebot. Der
  Kunde sieht den Preis, in der Summe zählen sie nicht. Machst du aus dem Angebot eine Rechnung, fragt FilMaNH, welche
  davon dazugehören.
- **Als Artikel anlegen …:** Merkt sich die Position fürs nächste Mal.

**Texte:** Einleitung und Schluss kommen aus den [Textvorlagen](#textvorlagen) und lassen sich im Beleg ändern.

#### Weitere Angaben

**Angabe hinzufügen** unter den Texten holt dazu, was nicht jeder Beleg braucht:

- **Lieferanschrift**, wenn sie abweicht
- **Bezüge:** Auftragsnummer, Projekt, Vertrag oder Lieferschein
- **Fremdwährung:** Währung und Kurs mit Quelle. Die Umsatzsteuer steht dann zusätzlich in Euro auf dem Beleg (§ 16
  Abs. 6 UStG). GiroCode, Lastschrift und Kleinbetragsrechnung gibt es nur in Euro.
- **SEPA-Lastschrift**, siehe [Lastschriften](#lastschriften)
- **Versand und Zoll:** Versandart, Sendungsnummer, Gewicht, Incoterms, EORI-Nummer
- **Anlagen:** PDF, Bilder, CSV, XLSX oder ODS. Höchstens 20 Dateien, je 10 MB, zusammen 20 MB. Sie stecken danach im
  PDF und in der E-Rechnung.

#### Anzahlung und Schlussrechnung

Bei größeren Aufträgen rechnest du in Etappen ab. Im Entwurf wählst du die **Art**, aus einem
[Auftrag](#belege-aus-dem-auftrag) entstehen diese Rechnungen direkt.

- **Anzahlungsrechnung:** Geld vor der Leistung.
- **Teilrechnung:** Für einen Teil, der schon fertig ist. In der Schlussrechnung wird sie nicht abgezogen.
- **Schlussrechnung:** **Anzahlung absetzen …** zieht die Anzahlungen mit Nummer, Datum und Steuer ab. **Noch zu
  zahlen** nennt den Rest.

#### Proformarechnung und Lieferschein

**Proformarechnung:** Für den Zoll, nicht zum Bezahlen. Sie hat eine eigene Nummer und keine E-Rechnung. Trag **Versand
und Zoll** ein und je Position Warennummer und Ursprung.

**Lieferschein:** Positionen und Mengen ohne Preise. Hast du im Entwurf welche eingetragen, übernimmt sie später die
Rechnung.

#### Ausstellen

**Vor dem Ausstellen** listet auf, was noch fehlt, z.B. die USt-IdNr. bei einer Lieferung in die EU.

**Ausstellen** zeigt zur Kontrolle Nummer, Empfänger, Datum und Betrag. Danach ist der Beleg fest: Er lässt sich weder
ändern noch löschen, und das PDF bleibt, wie es ist. Hast du dich vertan, hilft [Stornieren](#stornieren).

**Kleinbetragsrechnungen** bis 250 € brutto (Österreich 400 €) brauchen keinen Empfänger. Ohne ihn enthalten sie keine
E-Rechnung. Das gilt nur in Euro und nur mit Umsatzsteuer oder als Kleinunternehmer, nicht für steuerfreie Lieferungen
ins Ausland, Schlussrechnungen, Lastschriften und Fernverkäufe.

#### Ausgestellte Belege

- **PDF** sichert den Beleg.
- **E-Mail** öffnet die fertige Mail mit dem PDF im Anhang. Behörden und Kunden mit **E-Mail mit XRechnung** bekommen
  die XRechnung dazu.
- **Bezahlt …** trägt die [Zahlung](#zahlungen-an-der-rechnung) ein, auch in Teilen.
- **Mahnen …** erscheint, sobald eine Rechnung überfällig ist, siehe [Mahnungen](#mahnungen).

Im Menü **…** machst du aus einem Beleg den nächsten: aus dem Angebot eine Auftragsbestätigung oder Rechnung, aus der
Rechnung einen Lieferschein. Dort findest du auch **Kopie als Entwurf**, **XRechnung sichern …** und bei Angeboten
**Angenommen** und **Abgelehnt**. Stellst du aus einem Angebot eine Auftragsbestätigung oder Rechnung aus, gilt es von
selbst als angenommen.

Der **Verlauf** zeigt, wann der Beleg ausgestellt, versendet, bezahlt oder gemahnt wurde. **Aufbewahren bis** nennt das
Ende der gesetzlichen Frist, siehe [Archiv](#archiv).

### Stornieren

Ausgestellte Belege werden nie gelöscht, ihre Nummern bleiben lückenlos. Stattdessen gibt es **Stornieren** im Menü
**…**.

- **Rechnung:** FilMaNH stellt sofort eine Rechnungskorrektur über den ganzen Betrag aus. Hat der Kunde schon gezahlt,
  steht das als Erstattung darauf. **Erstattet …** trägt ein, dass du das Geld zurückgegeben hast.
- **Nur ein Teil ist falsch?** **Rechnungskorrektur erstellen** im Menü **…** korrigiert einzelne Positionen.
- **Anzahlungsrechnung:** Hat eine Schlussrechnung sie schon abgezogen, stornierst du zuerst diese.
- **Angebot, Auftragsbestätigung, Lieferschein und Proformarechnung** stehen danach auf **Storniert**. **Wieder offen**
  macht das rückgängig.

### Serienrechnungen

![Serie](bilder/47-serien.png)

Für alles, was regelmäßig kommt, etwa einen Wartungsvertrag. Am schnellsten geht es mit einer Rechnung, die es schon
gibt: im Menü **…** **Als Serie anlegen …**. Leer beginnst du in **Rechnungen** mit **+** › **Neue Serie …**.

Leg fest, wie oft, ab wann und bis wann. Rechts siehst du die nächsten Termine. Wichtig ist diese Wahl:

- **Als Entwurf prüfen:** Du siehst jede Rechnung, bevor sie rausgeht.
- **Gleich ausstellen:** FilMaNH stellt sie selbst aus.

Schreib `{Monat}`, `{Quartal}`, `{Jahr}` oder `{Leistungszeitraum}` in Betreff oder Positionen, und FilMaNH setzt den
Zeitraum ein. Aus „Wartung {Monat}“ wird „Wartung Dezember 2026“.

**War FilMaNH aus,** holt es verpasste Termine nach. Anschrift und Lastschriftmandat kommen jedes Mal frisch vom Kunden.
Klappt etwas nicht, bleibt die Rechnung ein Entwurf, oder die Serie hält an. Beides meldet die Übersicht.

Auf der Seite der Serie änderst du die Vorlage und die Einstellungen. **Jetzt anlegen** zieht den nächsten Termin vor,
**Pausieren** überspringt Termine bis **Fortsetzen**. Löschst du die Serie, bleiben ihre Rechnungen erhalten.

### Zahlungen

![Zahlungen](bilder/48-zahlungen.png)

Wer hat bezahlt? Am schnellsten beantwortet das dein Kontoauszug. Die Zahl neben **Zahlungen** in der Seitenleiste nennt
überfällige Rechnungen, die du mahnen könntest.

#### Kontoauszug

1. Lade den Auszug aus deinem Onlinebanking oder von PayPal herunter. FilMaNH liest **camt.052, camt.053, camt.054**
   (XML oder ZIP), **MT940** und **CSV** jeder Bank.
2. Klick auf **Kontoauszug einlesen …**. Bei CSV zeigt dir FilMaNH, wie es die Spalten versteht. Du kannst das ändern.
3. Zu jedem Umsatz schlägt FilMaNH die passende Rechnung vor. **… sichere Vorschläge übernehmen** ordnet alle mit grünem
   Punkt auf einmal zu.

Überschneiden sich zwei Auszüge, kommt trotzdem nichts doppelt hinein. Vorgemerkte Umsätze lässt FilMaNH weg.

Woran FilMaNH eine Zahlung erkennt: an der Rechnungsnummer, am Betrag (auch mit Skonto) und am Konto des Kunden. Es
erkennt auch Sammelzahlungen, Teilzahlungen, Überzahlungen und Rücklastschriften.

**Kein passender Vorschlag?** **Andere …** oder **Zuordnen …** öffnet den Umsatz. Dort suchst du die Rechnung selbst und
sagst, was mit einer Differenz passiert: **Rest bleibt offen**, **Rest als Skonto** oder **Rest als Bankgebühr**.
Privates und Kontogebühren verschwinden mit **Ausblenden**. **Zuordnung aufheben** im Rechtsklick macht einen Fehler
rückgängig.

Kommt eine **Rücklastschrift**, bucht FilMaNH die Zahlung zurück, und die Rechnung ist wieder offen.

#### Zahlungen an der Rechnung

**Bezahlt …** an der Rechnung trägt eine Zahlung von Hand ein. Zahlt der Kunde in der Skontofrist den Betrag mit Abzug,
gilt die Rechnung als bezahlt.

Nicht alles ist eine Zahlung. **Ausgleich ohne Zahlung …** im Menü **…** schließt eine Rechnung, ohne dass Geld kommt:

- **Skonto** und **Bankgebühr** für kleine Differenzen
- **Nachlass**, wenn du dem Kunden entgegenkommst
- **Forderungsausfall**, wenn du das Geld nicht mehr bekommst

Bei Nachlass und Forderungsausfall gehört ein Grund dazu. Skonto, Nachlass und Ausfall mindern bei Soll-Versteuerung die
Umsatzsteuer in dem Monat, in dem du sie einträgst (§ 17 UStG).

**Zu viel gezahlt?** Das steht als **Guthaben des Kunden** an der Rechnung. Im Menü **…** trägst du ein, dass du es
zurückgezahlt hast (**Guthaben erstatten …**), oder nimmst es für eine andere Rechnung (**Mit anderer Rechnung
verrechnen …**).

**Vertippt?** **×** neben der Zahlung entfernt sie wieder.

#### Offene Posten

![Offene Posten](bilder/49-offene-posten.png)

Wer schuldet dir was, und seit wann? **Offene Posten** zeigt es nach Kunden sortiert. Ein Klick auf eine Stufe oben,
z.B. **31–60 Tage**, filtert die Liste. Mit **Stichtag** siehst du den Stand eines früheren Tages, etwa für den
Jahresabschluss. **PDF** und **CSV** sichern die Liste.

#### Lastschriften

Mit SEPA-Lastschrift ziehst du Rechnungen selbst ein. Einmal einrichten:

1. Trag unter Einstellungen › **Firma** deine **Gläubiger-ID** ein. Du bekommst sie bei der Bundesbank, in Österreich
   bei der Nationalbank. **Vorlauf der Lastschrift** legt fest, wie viele Tage nach der Rechnung eingezogen wird, ab
   Werk 14.
2. Stell beim Kunden unter **Konditionen** die Zahlungsart auf Lastschrift und trag in seiner Akte unter
   **SEPA-Mandate** mit **+** das Mandat ein, das er dir unterschrieben hat. Für Firmen gibt es die
   **Firmenlastschrift**. Nach 36 Monaten ohne Lastschrift verfällt ein Mandat.

Ab dann tragen neue Rechnungen an diesen Kunden die Lastschrift von selbst, ohne Skonto. Die Rechnung kündigt den Einzug
auch gleich an, eine eigene Vorabankündigung brauchst du nicht.

Zum Einziehen gehst du auf Zahlungen › **Lastschriften**. **Lastschriftdatei erstellen …** sichert eine Datei
(pain.008), die du im Onlinebanking hochlädst. Fehlt einer Rechnung etwas, steht der Grund daneben. Liegt der Tag zu
früh, nimmt FilMaNH den nächsten Bankarbeitstag.

Mit **Zahlungen zum Einzugstag eintragen** gelten die Rechnungen an diesem Tag als bezahlt. Ohne Häkchen wartet
FilMaNH auf den Kontoauszug. Hat die Bank die Datei nicht angenommen, hilft **Verwerfen …**. Schon eingetragene
Zahlungen bleiben dabei stehen: Entferne sie in der Rechnung mit **×**, dann ziehst du neu ein.

### Mahnungen

![Mahnen](bilder/37-mahnen.png)

Ist eine Rechnung überfällig, öffnet **Mahnen …** ein fertiges Schreiben. Stufe, neue Frist und Text schlägt FilMaNH
vor, von der freundlichen **Zahlungserinnerung** bis zur **Letzten Mahnung**. **Erstellen** legt die Mahnung fest ab,
dann gehst du auf **PDF** oder **E-Mail**.

Hat der Kunde noch mehr überfällige Rechnungen, hakst du sie an, und alles kommt in ein Schreiben.

**Was du verlangen darfst,** rechnet FilMaNH nach dem Gesetz aus. Du entscheidest, ob du es nimmst:

| | Deutschland | Österreich |
|---|---|---|
| **Verzugszinsen** bei Firmen | Basiszins + 9 Punkte (§ 288 BGB) | Basiszins + 9,2 Punkte (§ 456 UGB) |
| **Verzugszinsen** bei Privatkunden | Basiszins + 5 Punkte | 4 % |
| Verzug beginnt | 30 Tage nach Fälligkeit oder nach der ersten Mahnung | am Tag nach der Fälligkeit |
| **Pauschale 40,00 €** | nur bei Firmen (§ 288 Abs. 5 BGB) | nur bei Firmen (§ 458 UGB) |

- Privatkunden in Deutschland sind erst nach einer Mahnung in Verzug, außer auf der Rechnung steht der
  **Verzugshinweis für Privatkunden** (siehe [Firma](#firma)).
- **Mahngebühr:** Ab der 2. Mahnung schlägt FilMaNH deine Vorgabe vor. Die erste Mahnung, die den Verzug erst auslöst,
  darf nichts kosten. Auf die Pauschale wird die Gebühr angerechnet.
- Den Basiszinssatz bringt FilMaNH mit. Fehlt ein neuer, sagt es dir der Dialog, das nächste Update liefert ihn.

**Einen Kunden nicht mahnen:** Setz in seinen **Konditionen** eine **Mahnsperre**, auf Wunsch mit Enddatum.

#### Mahnlauf

![Mahnlauf](bilder/50-mahnlauf.png)

Alle auf einmal mahnen: Zahlungen › **Mahnlauf** listet überfällige Rechnungen nach Kunden. Angehakt sind die, deren
letzte Frist vorbei ist.

1. Haken prüfen. **Je Kunde ein Schreiben** fasst mehrere Rechnungen zusammen.
2. **… Mahnschreiben erstellen**.
3. **Alle als PDF sichern …** zum Drucken oder **E-Mail** je Schreiben.

Nach einer **Letzten Mahnung** ist nichts mehr angehakt. Dann hilft der nächste Schritt.

#### Forderungsaufstellung

Zahlt jemand trotz Mahnung nicht, brauchen Inkassobüro, Anwalt oder Mahngericht eine Aufstellung. Klick in **Kunden**
mit rechts auf den Kunden und wähle **Forderungsaufstellung …**. FilMaNH rechnet Hauptforderung, Zinsen, Mahnkosten
und Pauschale zusammen.

**Text für den Mahnantrag kopieren** legt die Zahlen in die Zwischenablage, passend für den Online-Mahnantrag.

### Ausgaben

![Ausgaben](bilder/51-ausgaben.png)

Hier landen die Rechnungen, die du selbst bekommst: Filament, Ersatzteile, Strom, Software. FilMaNH erinnert dich, bevor
eine fällig wird oder ein Skonto abläuft.

#### Eingangsrechnung erfassen

![Eingangsrechnung](bilder/52-ausgabe.png)

Zieh die Rechnung ins Fenster, als PDF, E-Rechnung oder Foto.

- **E-Rechnungen** (XRechnung, ZUGFeRD, Factur-X) füllt FilMaNH komplett aus und prüft Pflichtangaben, Summen und
  Steuer.
- **Bei anderen PDF und Fotos** tippst du die Angaben ab. Die Datei hängt schon dran.

Kennt FilMaNH den Lieferanten, setzt es dessen Vorgaben ein. Neue legt es beim **Erfassen** an. Passt etwas nicht, steht
es oben, zum Beispiel wenn die Steuer nicht zum Satz passt oder du die Rechnung schon hast.

- **Kategorie:** Danach sortiert die Einnahmen-Überschuss-Rechnung, z.B. **Material und Waren** oder **Software und
  Abos**. **Geringwertige Wirtschaftsgüter** gehen bis 800 € netto (Österreich 1.000 €), darüber sind es
  **Anlagegüter**.
- **Steuerfall:** Mit **Nach Land: …** wählt FilMaNH selbst. Rechnungen aus der EU sind ein Erwerb und brauchen die
  USt-IdNr. des Lieferanten, bei allen anderen Ländern nimmt es § 13b. Kommt Ware von außerhalb der EU, z.B. Filament
  aus China, wähl selbst **Einfuhr (Einfuhrumsatzsteuer)**.
- **Beträge:** Ein Betrag genügt, FilMaNH rechnet die anderen aus. **Weiterer Satz oder Kategorie** teilt eine Rechnung
  auf.
- **Auftrag:** Damit zählt die Rechnung in dessen [Nachkalkulation](#nachkalkulation).

Die Originaldatei bleibt unverändert gespeichert. Eine E-Rechnung zeigt FilMaNH rechts so, dass du sie lesen kannst.
Hat der Lieferant dir etwas gutgeschrieben, hak **Gutschrift des Lieferanten** an. Falsch erfasst? **Stornieren …** im
Rechtsklick, solange nichts bezahlt ist.

#### Lieferanten

**Lieferanten** zeigt, bei wem du wie viel kaufst. Unter **Vorgaben** hinterlegst du, was bei jeder Rechnung gleich ist,
z.B. Kategorie, Zahlungsweg oder Skonto. Löschen geht nur ohne Rechnungen, sonst **Archivieren**.

#### Zahlen

Alle offenen Rechnungen auf einmal überweisen: **Zahlen** hakt an, was in den nächsten 7 Tagen fällig wird oder dessen
Skonto dann abläuft. **Überweisungsdatei erstellen …** sichert eine Sammelüberweisung (pain.001) fürs Onlinebanking.
Vorher brauchst du nur deine IBAN in den Firmendaten.

Lastschrift, Karte und PayPal zahlen von selbst, diese Rechnungen stehen getrennt. **Zahlungen zum Ausführungstag
eintragen** funktioniert wie bei den [Lastschriften](#lastschriften). **Verwerfen …** entfernt hier auch die
Zahlungen, die mit der Datei eingetragen wurden und noch nicht auf dem Kontoauszug stehen.

#### Einnahmen-Überschuss

**Einnahmen-Überschuss** stellt Einnahmen und Ausgaben je Monat gegenüber, nach dem Tag der Zahlung. **PDF** sichert sie
als vorläufig: Abschreibungen, Privatentnahmen, Zahlungen ans Finanzamt und Ausgaben ohne Rechnung fehlen. Eine
Steuererklärung ersetzt das nicht.

### Umsatz

![Umsatz](bilder/38-umsatz.png)

**Umsatz** zeigt, wie dein Jahr läuft: Umsatz netto, eingegangenes Geld, offene Beträge und der Umsatz je Kunde.
Kleinunternehmer sehen, wie nah sie an der Grenze sind. Gezählt wird nur deine eigene Währung, Belege in anderer nennt
ein Hinweis oben. **CSV** sichert jede Tabelle.

#### Deckungsbeitrag

![Deckungsbeitrag](bilder/53-deckungsbeitrag.png)

Umsatz ist nicht Gewinn. **Deckungsbeitrag** zeigt, was nach den Kosten übrig bleibt, je Kunde, Artikel oder Auftrag.
Bei Aufträgen zählen die echten Kosten aus der [Nachkalkulation](#nachkalkulation), sonst die Kosten des Artikels.

Ein **!** heißt: unvollständig. Dann fehlt zum Beispiel ein Spulenpreis, oder ein Druck ist nicht gebucht. Halt die Maus
darauf, dann steht da, was fehlt.

#### Kennzahlen

- **Stand heute:** Was offen, überfällig oder bald fällig ist. Ein Klick führt hin.
- **Angebotsquote:** Wie viele deiner Angebote angenommen werden, nach Anzahl und nach Wert.
- **Zahlungsdauer:** Wie lange deine Kunden brauchen und wer sich am meisten Zeit lässt.
- **Top-Kunden und -Artikel:** Die zehn mit dem meisten Umsatz.

### Steuer

![Steuer](bilder/54-steuer.png)

FilMaNH rechnet deine Meldungen ans Finanzamt aus und erinnert dich an die Fristen. **Abschicken musst du selbst:** Du
überträgst die Werte in Mein ELSTER oder FinanzOnline oder lädst dort die Datei hoch.

Vorher stellst du unter Einstellungen › **Firma** › **Steuer** ein, was für dich gilt. Dein Steuerbescheid oder dein
Steuerbüro weiß es:

- **Versteuerung:** **Soll** zählt eine Rechnung mit der Leistung, **Ist** erst mit dem Geld. Anzahlungen zählen immer
  mit der Zahlung.
- **Voranmeldung:** monatlich, vierteljährlich oder nur jährlich.
- **Dauerfristverlängerung** (nur Deutschland): Jede Voranmeldung einen Monat später. Wer monatlich meldet, trägt dazu
  die **Sondervorauszahlung** ein, FilMaNH zieht sie im Dezember ab.
- **Zusammenfassende Meldung:** monatlich oder vierteljährlich, sobald du eine USt-IdNr. hast. In Österreich folgt sie
  der UVA.
- **Fernverkauf in der EU:** Für Verkäufe an Privatleute in anderen EU-Ländern über den One-Stop-Shop (OSS). FilMaNH
  rechnet dann mit der Steuer des Ziellands.

#### Fristen

**Fristen** listet alle Meldungen des Jahres mit ihrem Stand. Nach dem Abschicken klickst du in der Meldung auf **Als
gemeldet vermerken …**. Ändern sich die Zahlen danach noch, meldet sich FilMaNH: **Seit der Meldung geändert**. Dann
schickst du eine berichtigte Meldung.

| Meldung | Deutschland | Österreich |
|---|---|---|
| Voranmeldung (UVA) | 10. des Folgemonats, mit Dauerfristverlängerung einen Monat später | 15. des übernächsten Monats |
| nur jährlich | 31. Juli des Folgejahres | |
| Zusammenfassende Meldung | 25. des Folgemonats | Ende des Folgemonats |
| OSS | Ende des Monats nach dem Quartal | ebenso |

Fällt eine Frist auf ein Wochenende oder einen bundesweiten Feiertag (Österreich: auch Karfreitag und 24.12.), gilt
der nächste Werktag, nur bei OSS nicht. Regionale Feiertage zählen nicht.

**FilMaNH warnt dich vor Grenzen:**

| Grenze | Deutschland | Österreich |
|---|---|---|
| Kleinunternehmer | 25.000 € im Vorjahr, 100.000 € im laufenden Jahr | 55.000 €, im laufenden Jahr 60.500 € |
| Ist-Versteuerung | 800.000 € Umsatz im Vorjahr | 110.000 € |
| Voranmeldung monatlich | über 9.000 € Umsatzsteuer im Vorjahr | über 100.000 € Umsatz |
| Voranmeldung vierteljährlich | über 2.000 € Umsatzsteuer im Vorjahr | |
| Zusammenfassende Meldung monatlich | Lieferungen in die EU über 50.000 € im Quartal | folgt der UVA |
| Fernverkauf | 10.000 € | 10.000 € |

Kleinunternehmer sehen statt der Meldungen ihren Umsatz und die Grenze.

#### Voranmeldung

![Voranmeldung](bilder/55-voranmeldung.png)

Die Tabelle folgt dem Formular, mit denselben Kennzahlen. Klick auf eine, und du siehst jeden Beleg dahinter. Die
Vorsteuer kommt aus deinen [Ausgaben](#ausgaben).

- **PDF** und **Belegliste** (CSV) sind zum Übertragen und Ablegen.
- **Datei für FinanzOnline** (Österreich) sichert die UVA (U30) als XML. Dafür braucht es die 9-stellige Steuernummer in
  den Firmendaten.

#### Zusammenfassende Meldung

**ZM** listet Lieferungen und Leistungen an Firmen in anderen EU-Ländern, je USt-IdNr. in vollen Euro. Fehlt eine Nummer
oder ist sie ungeprüft, steht es daneben, siehe [Kunden](#kunden). **Datei für ELSTER** (CSV) oder **Datei für
FinanzOnline** (XML) lädst du dort hoch.

#### OSS

Hier siehst du, wie nah du an der **Lieferschwelle** von 10.000 € bist, und darunter die Meldung des Quartals je Land.
**CSV** sichert sie zum Übertragen ins Portal: in Deutschland beim BZSt, in Österreich in FinanzOnline.

### Archiv

![Archiv](bilder/56-archiv.png)

Steuer › **Archiv** ist für den Tag, an dem jemand nachfragt.

- **Datenträgerüberlassung:** Bei einer Betriebsprüfung möchte das Finanzamt deine Daten elektronisch (§ 147 Abs. 6 AO).
  **Exportieren …** packt sie in ein ZIP, das Prüfprogramme wie IDEA lesen.
- **Verfahrensdokumentation:** FilMaNH schreibt dir einen Entwurf, wie bei dir Rechnungen entstehen und gesichert
  werden. Die Stellen in eckigen Klammern ergänzt du selbst.
- **Alle Verkaufsdaten:** Ein ZIP mit allem, falls du umziehst oder eine eigene Kopie willst.
- **Kunden mit abgelaufenen Fristen:** Ihre Daten sind zu löschen, wenn nichts dagegen spricht (Art. 17 DSGVO).
  **Anonymisieren …** führt zum Kunden.

**So lange musst du aufbewahren,** gerechnet ab Ende des Jahres:

| Unterlage | Deutschland | Österreich |
|---|---|---|
| Rechnungen, Korrekturen, Eingangsrechnungen, Kontoauszüge | 8 Jahre | 7 Jahre |
| Angebote, Auftragsbestätigungen, Proformarechnungen, Mahnungen | 6 Jahre | 7 Jahre |
| Verfahrensdokumentation | 10 Jahre | 7 Jahre |
| Lieferscheine | bis zur Rechnung | 7 Jahre |

Die Frist beginnt mit dem Ende des Kalenderjahres. Sie endet nicht, solange das Finanzamt die Steuer noch ändern darf
(Festsetzungsfrist). Frag im Zweifel dein Steuerbüro. FilMaNH löscht nichts von selbst.

### Für das Steuerbüro

**Für das Steuerbüro …** oben in **Rechnungen** packt alles für einen Zeitraum in ein ZIP: deine Belege und Mahnungen
als PDF, die Eingangsrechnungen im Original und Listen als CSV. Zeitraum wählen, **Sichern …**, verschicken, fertig.

**Arbeitet dein Steuerbüro mit DATEV?** Hak **DATEV-Buchungsstapel** an (nur Deutschland). Es sagt dir, was du eintragen
sollst, FilMaNH merkt es sich:

- **Beraternummer**, **Mandantennummer** und **Kontenrahmen** (SKR 03 oder SKR 04)
- **Debitoren** und Kreditoren: alle auf einem Sammelkonto oder jeder mit eigenem Konto, aus K-1001 wird dann z.B. 11001
- abweichende **Konten**, falls gewünscht. Leer gelten die des Kontenrahmens. Nur für Erlöse mit 0 % Umsatzsteuer
  musst du das Konto selbst eintragen.

Zahlungen, Skonto und Bankgebühren kommen nur mit, wenn du **Zahlungen, Skonto und Bankgebühren mitbuchen** anhakst.
Sonst bucht sie das Steuerbüro aus den Kontoauszügen. Der Stapel ist nicht festgeschrieben, das macht die Kanzlei nach
ihrer Prüfung. Fehlt einem Beleg in fremder Währung der Kurs, bricht das Sichern mit einem Hinweis ab.

### Briefbogen

![Briefbogen](bilder/33-briefbogen.png)

Logo und Farbe reichen dir nicht? **Briefbogen gestalten …** unter Einstellungen › **Firma** zeigt die Seite so, wie sie
gedruckt wird. Jede Änderung gilt für neue Belege. Ausgestellte behalten ihr Aussehen.

- **Vorlage:** **Klassisch**, **Modern**, **Kompakt** oder **Leer** als Anfang.
- **Einfügen:** Text, Bild, Linie, Fläche, Fußzeile oder Logo. Zieh sie an ihren Platz, die Griffe ändern die Größe, ein
  Doppelklick bearbeitet Text.
- **Feld einfügen** setzt eine Angabe aus den Firmendaten ein, z.B. die IBAN. Änderst du sie dort, ändert sie sich hier
  mit.
- **Ebenen** links: Was oben steht, liegt vorn. Das Auge blendet aus, das Schloss sperrt.
- **Schrift:** Sechs sind dabei. **Auf diesem Rechner** nimmt eine installierte, **Schrift laden …** eine TTF- oder
  OTF-Datei.
- **Briefpapier:** Wähl das PDF deiner Druckerei oder ein Bild in A4. Seite 2 gilt für die Folgeseiten.

Anschriftfeld, Infoblock und Positionen sitzen fest nach DIN 5008, damit der Fensterumschlag passt. Liegt ein Element
im Anschriftfeld oder verdeckt es Infoblock oder Text, ist es rot umrandet.

**Tasten:** Elemente rasten beim Ziehen ein, mit gedrückter ⌘-Taste (Windows: Strg) nicht. Pfeiltasten schieben um
0,5 mm, mit ⇧ um 5 mm. ⌘Z macht rückgängig, ⌘D verdoppelt, ⌘+ und ⌘− zoomen.

### Textvorlagen

![Textvorlagen](bilder/40-textvorlagen.png)

FilMaNH bringt Texte für Belege, Mahnungen und E-Mails mit. Möchtest du eigene, öffne Einstellungen › **Firma** ›
**Textvorlagen** › **Bearbeiten …**.

1. Links den Zweck wählen, z.B. **Rechnung** oder **1. Mahnung**, oben die Sprache.
2. **Als eigene Vorlage anlegen** beginnt mit dem eingebauten Text.
3. Schreiben. Rechts siehst du die Vorschau mit echten Werten.
4. **Vorgabe für neue Belege** anhaken, damit sie ab jetzt gilt.

Hast du mehrere, wählst du im Beleg und beim Mahnen neben **Texte**, welche du willst.

**Platzhalter** setzt FilMaNH beim Ausstellen durch die echten Werte. Du fügst sie mit **{ }** ein, das Menü zeigt nur
passende. Die wichtigsten:

| Bereich | Platzhalter |
|---|---|
| Kunde | `{Anrede}`, `{Kunde}`, `{Kundennummer}`, `{Ansprechpartner}` |
| Beleg | `{Nummer}`, `{Datum}`, `{Fällig}`, `{Gültig bis}`, `{Betreff}`, `{Bestellnummer}`, `{Auftrag}`, `{Projekt}`, `{Liefertermin}` |
| Zeitraum | `{Leistungszeitraum}`, `{Monat}`, `{Quartal}`, `{Jahr}` |
| Beträge | `{Betrag}`, `{Netto}`, `{Offen}`, `{Skonto}`, `{Skontobetrag}`, `{Skontodatum}` |
| Druck | `{Material}`, `{Gewicht}`, `{Druckzeit}` aus dem Projekt des Belegs |
| Mahnung | `{Mahnstufe}`, `{Rechnungen}`, `{Mahngebühr}`, `{Zinsen}`, `{Frist}`, `{Mehrere}` |
| Firma | `{Firma}`, `{Absender}` |

Auf dem Beleg steht die Anrede schon über dem Text, `{Anrede}` ist für E-Mails gedacht.

**Text nur manchmal zeigen:** `{wenn Skonto}…{sonst}…{/wenn}` zeigt den ersten Teil, wenn es einen Wert gibt, sonst den
zweiten. Beispiel: `{wenn Skonto}Bei Zahlung bis {Skontodatum} ziehen Sie {Skonto} ab.{sonst}Zahlbar bis {Fällig} ohne
Abzug.{/wenn}`. `{wenn nicht Skonto}` kehrt es um. In Mahnungen gilt `{wenn Mehrere}` für Schreiben über mehrere
Rechnungen.

## 15. Einstellungen

**Einstellungen** steht in der Seitenleiste, am Mac auch im Menü FilMaNH (⌘,).

### Allgemein

- **Darstellung:** Hell, Dunkel oder wie das System.
- **Farben:** **Bunt** oder **Neutral**. Neutral nimmt Symbolen und Karten ihre eigene Farbe.
- **Sprache:** sieben zur Wahl. Ohne Auswahl gilt die Sprache des Systems.
- **Beim Schließen weiterlaufen** und **Mit dem Rechner starten:** Lass am besten beides an, dann entgeht FilMaNH kein
  Druck.

### Mitteilungen

![Mitteilungen](bilder/21b-einst-mitteilungen.png)

Für jeden Anlass legst du fest, ob **Rechner** und **Handy** sich melden. Ab Werk eingeschaltet sind:

- **Fertig**, auf beiden
- **Störung**, auf beiden: Der Drucker hat angehalten, abgebrochen oder ist mitten im Druck nicht mehr erreichbar. Hast
  du selbst Pause gedrückt oder abgebrochen, kommt nichts. Nur Drucker, die nicht sagen, wer Pause gedrückt hat (die
  meisten außer Bambu Lab), melden sich nach einer Minute trotzdem.
- **Gleich Pause**, auf beiden: 5 Minuten, bevor der Druck zum Einlegen oder für einen Farbwechsel anhält.
- **Spule reicht nicht** und **Neue Spule erkannt**, nur am Rechner

Den Rest schaltest du ein, wenn du ihn brauchst: **Erste Schicht fertig**, **Halbzeit**, **Bett abgekühlt** (dann lässt
sich das Teil abnehmen), **Spule fast leer**, **AMS zu feucht** (ab 50 %), **Trocknung fertig** und **Wartung fällig**.

Darunter stellst du ein:

- **Mitteilungen auf diesem Rechner:** Ist das aus, erscheint hier keine mehr. Das Handy meldet weiter.
- **Auch bei geschlossener Handy-App:** Ab Werk aus. Eingeschaltet kommen die Mitteilungen sofort aufs Handy, über die
  freie App ntfy. Lade sie, tipp dort auf **+** und trag das Thema ein, das FilMaNH dir zeigt. Verschickt werden nur
  Druckername und Anlass, bei Spulen auch Nummer und Filament, nie der Name des Drucks, über ntfy.sh. Wer das Thema
  kennt, kann mitlesen; **Neues Thema** sperrt ihn aus. Mit **Eigener Server** nimmst du deinen eigenen. Für iPhones
  braucht er `upstream-base-url: "https://ntfy.sh"`, sonst kommt die Meldung verspätet an.
- **Töne:** Für **Fertig** und **Fehler**. Mit **Datei wählen …** nimmst du einen eigenen, bis 15 Sekunden lang.

### Drucker

![Drucker-Einstellungen](bilder/22-einst-drucker.png)

**Hinzufügen:** **Im Netzwerk suchen** findet neue Drucker. Steckt einer in einem anderen Netz, trag es daneben ein oder
gib gleich seine IP-Adresse an. Dieselbe Eingabe hilft bei neuer Adresse oder neuem Zugangscode: Dann heißt der Knopf
**Aktualisieren**, und Zuordnungen und Verlauf bleiben.

**Druckstunden bisher:** Trag ein, was am Display des Druckers steht. FilMaNH zählt von dort weiter.

**Innenlicht:** **Beim Druckstart an** und **Nach dem Druck ausschalten**, sofort oder nach bis zu 30 Minuten. Nach
einem Abbruch bleibt das Licht an, damit du siehst, was los ist. Beides klappt nur, solange FilMaNH läuft.

**Druckplan:** In der **Ruhezeit** beginnt kein geplanter Druck, ab Werk von 22 bis 7 Uhr. **Zeit zum Wechseln** ist die
Pause zwischen zwei Drucken, ab Werk 15 Minuten.

### Kosten

![Kosten](bilder/23-einst-kosten.png)

Aus diesen Angaben rechnet FilMaNH, was ein Druck kostet:

- **Währung und Mehrwertsteuer:** Vorbelegt nach deinem Land. **Brutto** oder **Netto** legt fest, wie Preise angezeigt
  und eingegeben werden.
- **Strom:** **Strompreis** je kWh und die Leistung des Druckers. Gibst du keine an, nimmt FilMaNH Bambus gemessenen
  Durchschnitt, z.B. 80 W für den A1 mini mit PLA. Für Drucker ohne Messwert, etwa den Snapmaker U1, steht **Leistung
  fehlt** da, bis du sie einträgst.
- **Anschaffung der Drucker:** Kaufpreis geteilt durch **Nutzungsdauer**. 799 € über 5.000 Druckstunden sind 0,16 € je
  Stunde. Der Betrag zählt immer mit dem aktuellen Kaufpreis, auch bei älteren Drucken. Ohne **In die Kosten
  einrechnen** bleibt er weg.
- **Verkaufspreis:** Stundensatz, **Aufschlag** und **Zuschlag für Fehldrucke** für den Preisrechner. Der Stundensatz
  gilt nur für deine Arbeitszeit, nie für die Druckzeit.

### Firma und E-Mail

Diese beiden gehören zum Verkauf und stehen dort: [Firma](#firma) und [E-Mail](#e-mail).

### Erfassung

![Erfassung](bilder/24-einst-erfassung.png)

- Ab wann eine Spule als **fast leer** gilt
- ob FilMaNH aus Wiegungen lernt und Bambu-Spulen mit RFID selbst anlegt
- **Druckdateien aufbewahren:** Datei und Bild oder nur das Bild, und wie viel Platz sie höchstens belegen
- **Zeitraffer herunterladen:** Einmal nach dem Druck. Danach brauchst du den Drucker dafür nicht mehr.
- **Druckdateien aus dem Slicer übernehmen:** Druckst du aus Bambu Studio oder OrcaSlicer auf diesem Rechner, nimmt
  FilMaNH die Datei gleich von dort. So wird auch gebucht, wenn der Drucker sie nicht herausgibt.
- **Feuchte in der Auswertung:** Zeigt dort **Feuchte und Fehldrucke**. Gemessen wird auch, wenn der Schalter aus ist.
- **Nach dem Druck fragen: Gut geworden?** Ab Werk an.

### Handy

![Handy](bilder/28-einst-iphone.png)

**QR-Code zeigen** koppelt ein Handy: In der App **Mit Rechner koppeln** antippen und scannen. Koppeln kannst du
beliebig viele. Unter **Gekoppelte Geräte** nimmst du eins wieder heraus.

![Handy koppeln](bilder/29-iphone-koppeln.png)

Beim ersten Mal fragt das System, ob FilMaNH Verbindungen annehmen darf. Sag **Erlauben**, unter Windows für private
Netzwerke. Klappt es unter Windows trotzdem nicht, richtet **Freigeben** neben **Windows-Firewall** das ein.

Die Verbindung bleibt in deinem Netzwerk und ist verschlüsselt. Was die Apps können, steht in den Handbüchern für
[iPhone](iphone.md) und [Android](android.md).

### Station

![Station](bilder/30-einst-station.png)

Die [FilMaNH Station](https://github.com/NikolausH76/FilMaNH-Station/blob/main/README.de.md) ist ein Touch-Display neben den Druckern, auf
Wunsch mit Waage und Etikettendrucker. So koppelst du sie:

1. **Station erlauben** einschalten.
2. An der Station diesen Rechner wählen.
3. Beide zeigen denselben sechsstelligen Code. Stimmt er, klick auf **Erlauben**.

![Station koppeln](bilder/31-station-koppeln.png)

Findet die Station den Rechner unter Windows nicht, hilft auch hier **Freigeben** neben **Windows-Firewall**. Was sie
kann, steht im [Handbuch für die Station](station.md).

### Station als Hauptgerät

Die Station kann auch die Führung übernehmen. Dann verfolgt sie die Drucke rund um die Uhr, und dein Rechner darf aus
sein. FilMaNH am Rechner bedienst du wie vorher, alles, was du änderst, landet auf der Station.

**So geht es:**

1. **Station suchen**, dann **Koppeln** und den Code an der Station erlauben. Findet FilMaNH sie nicht, trag ihre
   IP-Adresse ein. Sie steht im Router.
2. **Übertragen …** schickt alle Daten auf die Station, nur die Zeitraffer-Videos bleiben hier.
3. Hat die Station die Übernahme bestätigt, startet FilMaNH neu. Fertig.

Eine neue Station ohne Bildschirm heißt in der Liste **neu, ohne Display**. **Einrichten** koppelt sie ohne Code, siehe
[Station ohne Display](station.md#ohne-display).

Danach stellst du hier auch ihr WLAN, ihre Sprache und ihre Zeitzone ein, aktualisierst sie oder startest sie neu.

**Gut zu wissen:**

- **Handys koppelst du einmal neu,** denn sie sprechen jetzt mit der Station. Den QR-Code zeigt FilMaNH wie bisher
  unter Einstellungen › **Handy**. Dasselbe gilt nach dem Zurückholen.
- **Ist die Station aus,** verbindet sich dieser Rechner nach etwa 15 Sekunden selbst mit den Druckern. Du siehst den
  laufenden Druck und das Live-Bild. Gebucht wird erst wieder, wenn die Station zurück ist.
- **Verschiedene Versionen** meldet FilMaNH oben im Fenster. Ist die Station neuer, führt **Aktualisieren** zum Update
  von FilMaNH. Ist sie älter, aktualisierst du sie unter Einstellungen › **Station**.
- **Zurückholen …** macht diesen Rechner wieder zum Hauptgerät, mit allen Daten der Station. Die Station arbeitet dann
  mit ihm weiter. **Zurückholen und entkoppeln …** trennt sie ganz.
- **Station kaputt?** **Ohne Station weiterarbeiten** nimmt den letzten Stand, den dieser Rechner alle 30 Sekunden
  mitschreibt. Fotos und Zeitraffer der Drucke seit der Übertragung bleiben auf der Station.

### Daten

![Daten](bilder/25-einst-daten.png)

**Sicherung:** FilMaNH sichert jeden Tag und behält die letzten 14 Stände. **Jetzt sichern** macht sofort eine,
**Wiederherstellen …** holt einen Stand zurück.

Die Sicherungen liegen ebenfalls im Datenordner, also auf derselben Platte. Geht die kaputt, sind sie mit weg. Wähl
deshalb unter **Zweiter Ordner** eine andere Platte, einen Stick oder einen Cloud-Ordner. Ist der gerade nicht da, holt
FilMaNH die Kopien nach.

**Was drin ist:** Spulen, Buchungen, Drucke und Einstellungen. Fotos, Druckdateien und Zeitraffer sind zu groß dafür.
Sie liegen im **Datenordner**. Ziehst du auf einen neuen Rechner um, kopier ihn mit.

**Wenn etwas kaputtgeht:** Ist die Datenbank beschädigt, repariert FilMaNH sie beim Start oder nimmt die letzte lesbare
Sicherung. Was passiert ist, sagt es dir. Wird der Platz auf der Festplatte knapp, warnt es rechtzeitig.

**Export** und **Import:** Alle Daten als JSON-Datei. Ein Import ersetzt die aktuellen, sie bleiben als Sicherung
erhalten. **Druckverlauf** sichert alle Drucke mit Kosten als CSV.

**Rechnungen in alten Sicherungen:** Fehlen in einem alten Stand Belege, die du seither ausgestellt hast, warnt dich
FilMaNH vor dem Zurückspielen. Ihre Nummern vergibt es danach nicht noch einmal.

**Mit einer Station als Hauptgerät** liegen die Sicherungen auf deren SD-Karte und auf einem USB-Stick, wenn einer
steckt. Dieser Rechner behält zusätzlich täglich eine Kopie. **Wiederherstellen …** und **Import** ersetzen dann die
Daten auf der Station.

### Spoolman

Du nutzt Spoolman? Dann halten sich beide auf demselben Stand. Unter Einstellungen › **Daten** gibst du die Adresse ein,
**Prüfen** zeigt, was in welche Richtung wandert, **Verbinden** legt los. Abgeglichen wird jede Minute.

- **Neue Spulen** erscheinen auf der anderen Seite, mit Filament und Hersteller.
- **Verbrauch** geht in beide Richtungen. Was andere Drucker in Spoolman abbuchen, steht in FilMaNH als **Aus
  Spoolman**.
- **Lagerort, Charge, Notiz und NFC-Aufkleber** gleichen sich ab. Ändern sich beide Seiten zugleich, gilt FilMaNH.
- **Löschen:** Spulen, die du in FilMaNH löschst, verschwinden in Spoolman nur, wenn FilMaNH sie dort angelegt hat und
  dort nichts davon verbraucht wurde. Umgekehrt löscht Spoolman nichts in FilMaNH.
- **Trennen** beendet den Abgleich. Verbindest du dich wieder, wird alles nachgeholt.

**Nur einmal umziehen?** **Aus Spoolman übernehmen** liest die Spulen vom Server oder aus einer Exportdatei, ohne
dauerhafte Verbindung.

Spulen mit einem anderen Durchmesser als 1,75 mm bleiben immer in Spoolman.

### Updates und Über FilMaNH

![Über FilMaNH](bilder/26-einst-ueber.png)

FilMaNH sucht stündlich nach Updates und lädt sie im Hintergrund. Installiert werden sie beim nächsten Start oder
sofort mit **Version … installieren**. Was neu ist, steht unter **Neu in …**. Beides lässt sich abschalten. Jedes
Update wird vor dem Installieren auf Echtheit geprüft.

Der **Filament-Katalog** hält sich selbst frisch. **Aktualisieren** holt den neuesten sofort.

**Diagnose** › **Kopieren** hilft uns, wenn etwas nicht klappt, siehe [Häufige Fragen](#19-häufige-fragen).

**Weiterempfehlen** kopiert den Link zu FilMaNH. **Unterstützen** führt zu Ko-fi. FilMaNH bleibt kostenlos. Wer mag,
spendiert einen Kaffee.

### Hilfe

Dieses Handbuch, durchsuchbar und in deiner Sprache. **F1** öffnet es von überall. Unter **Tour** startest du die
Einführung noch einmal, ganz oder ab einem bestimmten Kapitel.

## 16. Im Hintergrund

Schließt du das Fenster, läuft FilMaNH weiter und verfolgt deine Drucke. Du erkennst es an seinem Symbol: am Mac oben
rechts in der Menüleiste, unter Windows unten rechts neben der Uhr.

Während eines Drucks wird das Symbol zu einer Spule in der Farbe des Filaments. Am Mac steht der Fortschritt daneben,
unter Windows zeigt er sich, wenn du die Maus darauf hältst. Drucken mehrere Drucker, siehst du mehrere Spulen.

**Symbol nicht zu sehen?** Windows 11 versteckt neue Symbole hinter dem Pfeil **^**. Zieh es von dort auf die
Taskleiste.

**Ganz beenden:** **Beenden** im Menü des Symbols, am Mac auch ⌘Q.

## 17. Tastatur und Scanner

![Befehle](bilder/27-befehle.png)

Die eine Taste, die sich zu merken lohnt: **⌘K** (Mac) oder **Strg+K** (Windows). Tipp, was du suchst, eine Spule, einen
Kunden, einen Druck, oder was du tun willst, z.B. **Neuer Auftrag**.

| Mac | Windows | Was passiert |
|---|---|---|
| ⌘K | Strg+K | Suche und Befehle |
| F1 | F1 | Hilfe |
| ⌘[ oder ⌘← | Alt+← | zurück, die Zurück-Taste der Maus geht auch |
| ⌘] | Alt+→ | wieder vor |
| ⌘F | Strg+F | suchen, in den Listen im Verkauf |
| ⌘N | Strg+N | neu anlegen, in den Listen im Verkauf |

**Ziehen statt klicken:** Eine Druckdatei auf dem Fenster wird geprüft. Bilder auf einem Druck oder Projekt werden
Fotos. Dateien auf einem Modell werden angehängt.

**Barcodescanner:** Scannst du das Etikett einer Spule oder eines [Artikels](#bestand-und-lagerplatz), öffnet es sich.
Die EAN einer neuen Rolle öffnet **Neue Spule**.

## 18. Daten und Datenschutz

Kurz gesagt: Alles bleibt bei dir. Kein Konto, keine Cloud.

- **Alle Daten liegen auf deinem Rechner,** auch Druckdateien, Fotos und Zeitraffer. Den Ordner öffnest du unter
  Einstellungen › **Daten** › **Datenordner**.
- **Zugangscodes und Passwörter** für Mail und Kameras liegen im Schlüsselbund des Systems.
- **Das Kamerabild** kommt direkt vom Drucker oder von deiner eigenen Kamera, nur solange du es ansiehst, und wird nicht
  gespeichert.
- **Am Drucker** liest FilMaNH nur. Es schaltet das Innenlicht, bei manchen Druckern für **Live** die Kamera, und löscht
  nur Dateien, die du unter **Speicher** auswählst.
- **Aus dem Slicer** liest FilMaNH nur die Druckdateien, die Bambu Studio und OrcaSlicer beim Drucken ablegen.
  Abschalten kannst du das unter [Erfassung](#erfassung).

**Im Netzwerk** antwortet FilMaNH nur, wenn du ein Handy gekoppelt oder **Station erlauben** eingeschaltet hast. Die
Verbindung ist verschlüsselt, Daten bekommen nur gekoppelte Geräte (Port 47474 oder einer der nächsten neun).

**Ist eine Station Hauptgerät,** liegen die Daten samt Zugangscodes auf ihr. Dieser Rechner holt sich alle 30 Sekunden
eine Kopie des Bestands.

**Ins Internet** geht FilMaNH nur dafür:

- nach Updates suchen und sie laden, den Filament-Katalog auffrischen
- E-Mails über deinen Mailanbieter senden, wenn du ein Postfach einrichtest
- Mitteilungen über ntfy schicken, wenn du das einschaltest: nur Druckername und Anlass, bei Spulen auch Nummer und
  Filament
- die Seite eines Shop-Links lesen, wenn du einen einfügst
- eine USt-IdNr. beim EU-Dienst VIES prüfen, wenn du auf **Prüfen** klickst
- die Spoolman-Adresse, die du selbst einträgst

Die vollständige Datenschutzerklärung: [DATENSCHUTZ.md](../DATENSCHUTZ.md).

## 19. Häufige Fragen

### Drucker und Verbindung

**Der Drucker wird nicht gefunden.** Ist er an und im selben Netzwerk? Steckt er in einem anderen, gib unter
Einstellungen › Drucker das Netz oder seine IP-Adresse ein.

**Beim Drucker steht „verbinde …“, obwohl er an ist.** Drucker lassen nur wenige Verbindungen gleichzeitig zu. Auch
Bambu Studio, OrcaSlicer und Home Assistant belegen eine, die Bambu-Handy-App dagegen nicht. Schließ eins davon.
FilMaNH versucht es von selbst weiter und holt den Druck nach.

**„macOS verweigert FilMaNH den Zugriff aufs lokale Netzwerk“.** Schalte FilMaNH in den Systemeinstellungen unter
Datenschutz & Sicherheit › **Lokales Netzwerk** ein und starte es neu. Der Knopf **Systemeinstellungen öffnen** in der
Übersicht führt hin. Ist es schon an, einmal aus- und wieder
einschalten.

**Der Drucker hat eine neue IP-Adresse.** FilMaNH findet ihn nach ein paar Minuten selbst wieder. Wenn nicht, klick
unter Einstellungen › Drucker auf **Im Netzwerk suchen** und dann auf **Neue Adresse übernehmen**.

**„Zugangscode falsch“.** Der Code am Drucker hat sich geändert, z.B. nach einem Zurücksetzen. Öffne den Drucker in der
Seitenleiste und gib dort den neuen ein.

**Muss ich den LAN-Modus oder Entwicklermodus einschalten?** Bei Bambu Lab und Snapmaker nicht. Anycubic, der Elegoo
Centauri Carbon 2 und meist auch Flashforge brauchen den LAN-Modus, siehe
[Weitere Drucker](#weitere-drucker-experimentell).

**Live zeigt kein Bild.** Bei „Video über LAN ist am Drucker aus“ schaltest du am Drucker **LAN Mode Liveview** ein. Bei
„Kamera belegt“ schließt du andere Live-Ansichten, etwa in Bambu Studio.

### Bestand und Kosten

**Der Bestand stimmt nicht.** Einmal [wiegen](#wiegen). Aus jeder Wiegung lernt FilMaNH und rechnet danach genauer.

**„Preis fehlt“ bei den Kosten.** Eine Spule des Drucks hat keinen Preis. Trag ihn unter Spule › **Bearbeiten** ein, die
Kosten rechnet FilMaNH nach.

**Der Rechner war während eines Drucks aus.** Macht nichts. Beim nächsten Start holt FilMaNH den Druck nach und bucht
ihn, auch wenn der Drucker inzwischen aus ist.

**Wie bekomme ich ein Foto vom fertigen Teil?** Schalt beim Senden in Bambu Studio den Zeitraffer ein, das gilt für
jeden Druck einzeln. Oder füg im Druck ein eigenes Foto hinzu.

### Hilfe bekommen

**Etwas funktioniert nicht.** Schreib uns auf GitHub, am besten gleich, nachdem es passiert ist:

1. In FilMaNH Einstellungen › Über FilMaNH › **Diagnose** › **Kopieren**.
2. Auf GitHub das Formular [Fehler melden](https://github.com/NikolausH76/FilMaNH/issues/new/choose) öffnen und die
   Diagnose dort einfügen.

Die Diagnose zeigt, was die Drucker zuletzt gemeldet haben und was FilMaNH daraus gemacht hat. Seriennummern, Adressen,
Zugangscodes und die Namen deiner Drucke stehen nicht darin.

---

© 2026 N. Hass. FilMaNH ist ein unabhängiges Projekt und mit keinem Druckerhersteller verbunden.
