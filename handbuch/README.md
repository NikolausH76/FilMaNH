# FilMaNH – Handbuch

*Deutsch · [English](../handbook/README.md) · [iPhone-App](iphone.md) · [Android-App](android.md) · [Station](station.md) · [als PDF](https://github.com/NikolausH76/FilMaNH/raw/main/handbuch/FilMaNH-Handbuch.pdf)*

FilMaNH verwaltet deine Filamentspulen und bucht den Verbrauch jedes Drucks automatisch ab. Das Programm läuft
lokal auf deinem Rechner und liest die Drucker im Netzwerk aus (Bambu Lab, Snapmaker U1, experimentell auch Klipper, Creality, Prusa, Anycubic, Elegoo und Flashforge); auf einem Drucker löscht es nur Dateien,
wenn du es bestätigst.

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

## 1. Installation

Download unter [Releases](https://github.com/NikolausH76/FilMaNH/releases/latest).

**macOS** (Apple Silicon und Intel): `FilMaNH_…_universal.dmg` öffnen und FilMaNH in den Ordner „Programme“
ziehen. Die App ist von Apple geprüft (notarisiert); beim ersten Öffnen nur bestätigen, dass die aus dem Internet
geladene App geöffnet werden soll. Nicht direkt aus dem DMG starten – dort lassen sich keine Updates einspielen.
Läuft FilMaNH doch einmal aus dem DMG, bietet die Übersicht **In Programme verschieben** an.

**Windows 10/11** (64 Bit): `FilMaNH_…_x64-setup.exe` starten. Bei „Der Computer wurde durch Windows geschützt“:
**Weitere Informationen › Trotzdem ausführen**. Administratorrechte sind nicht nötig.

Rechner und Drucker müssen im selben Netzwerk erreichbar sein. Bei Bambu Lab und am Snapmaker U1
muss am Drucker nichts umgestellt werden; Anycubic, der Elegoo Centauri Carbon 2 und meist auch Flashforge brauchen den
LAN-Modus (siehe [Weitere Drucker](#weitere-drucker-experimentell)). Mit Bambu-Druckern verbindet sich FilMaNH über die
Ports 8883 (Zustand) und 990 (Druckdateien), für das Kamerabild über 322 (Video) bzw. 6000 (Einzelbilder) – liegt eine
Firewall dazwischen, müssen sie offen sein.

## 2. Ersteinrichtung

Beim ersten Start begrüßt dich FilMaNH und bietet eine **Tour** an. Sie begleitet die Einrichtung und zeigt danach
Schritt für Schritt, was du wo einträgst – Drucker, Kosten und Mehrwertsteuer, Firma, die ersten Spulen – und alle
Bereiche der App. Die gezeigte Stelle bekommt einen Rahmen, dazu gibt es eine Ansage auf Deutsch und Englisch (der
Lautsprecher schaltet sie ab). **Weiter** bzw. → geht zum nächsten Schritt, **Zurück** bzw. ← zum vorigen, Esc beendet
die Tour. Wer FilMaNH schon nutzt, bekommt sie nach dem Update einmal angeboten.

Dann sucht FilMaNH die Drucker im Netzwerk und fragt für jeden einzeln, ob er hinzugefügt werden soll.

![Drucker gefunden](bilder/02-setup-suche.png)

- **Zugangscode:** Ist Bambu Studio oder OrcaSlicer auf dem Rechner eingerichtet, übernimmt FilMaNH den Code von dort.
  Sonst steht er am Drucker unter **Einstellungen › WLAN**. Für Flashforge und den Elegoo Centauri Carbon 2 siehe
  [Weitere Drucker](#weitere-drucker-experimentell).
- **Passwort** (Prusa): steht am Drucker unter **Einstellungen › Netzwerk › PrusaLink**, siehe [Weitere
  Drucker](#weitere-drucker-experimentell).
- **Kaufpreis** (optional): für die Maschinenkosten, siehe [Einstellungen](#15-einstellungen).
- **Kein Drucker gefunden:** Liegt der Drucker in einem anderen Netz (z.B. einem eigenen Netz für Smart-Home-Geräte),
  das Netz wie `192.168.2` oder die IP-Adresse des Druckers eingeben.

Danach fragt FilMaNH, was mit den Drucken passieren soll, die schon auf der Speicherkarte liegen:

![Drucke auf der Speicherkarte](bilder/03-setup-karte.png)

- **Ab jetzt beginnen:** Alte Drucke bleiben außen vor.
- **Frühere Drucke in den Verlauf übernehmen:** Sie erscheinen im Verlauf und unter Modelle, es wird aber nichts
  von Spulen abgebucht, und in der Auswertung zählen sie nicht.

Zum Schluss fragt FilMaNH nach dem **Strompreis** je kWh (für die Stromkosten der Drucke) und ob es **mit dem Rechner
starten** soll – empfohlen, so verfolgt FilMaNH jeden Druck.

Die Einrichtung lässt sich mit **Später einrichten** überspringen und unter Einstellungen › Drucker nachholen.

## 3. So arbeitet FilMaNH

- Jede Spule hat eine Nummer (#001, #002 …) und einen Restbestand.
- Steckt eine Spule im AMS oder am externen Halter, ist sie diesem Slot zugeordnet. **Bambu-Spulen mit RFID** legt
  FilMaNH beim Einlegen selbst an. Bei allen anderen fragt es einmal, welche Spule das ist.
- **Am Ende jedes Drucks** liest FilMaNH aus der Druckdatei, wie viel Filament aus welchem Slot verbraucht wurde,
  und bucht es von der Spule ab, das Spülen beim Farbwechsel eingeschlossen. Bei einem Abbruch wird nur bis zur
  erreichten Schicht gebucht. Meldet der Drucker keine Schicht, schätzt FilMaNH den Anteil nach der Druckzeit. Liegen zwei Filamente der Datei im selben Slot, lässt der Drucker den Wechsel zwischen ihnen samt Spülen aus; FilMaNH bucht dieses Spülen nicht (ein Spülturm wird trotzdem gedruckt und zählt).
- **War der Rechner aus oder im Ruhezustand**, holt FilMaNH beim Aufwachen bzw. nächsten Start nach, was der Drucker in
  der Zwischenzeit gedruckt hat. Ist der Drucker dann nicht erreichbar, entscheidet FilMaNH aus Beginn und geplanter
  Dauer: Ist das erwartete Ende deutlich vorbei, wird gebucht; meldet der Drucker später anderes, wird korrigiert.
  Was sich nicht sicher klären lässt, erscheint als Hinweis und wird mit einem Klick bestätigt.
- **Nicht gebucht?** Ist ein Druck vorbei, aber nicht gebucht (z.B. weil keine Spule zugeordnet war), steht oben auf
  jeder Seite ein rotes Banner **Nicht gebucht**, bis es erledigt ist, und es kommt eine Mitteilung.
- **Wiegen** macht den Bestand genau. Aus den Wiegungen lernt FilMaNH, wie stark der echte Verbrauch je Filament
  von der Berechnung abweicht, und rechnet das ab der zweiten Wiegung ein (abschaltbar unter Einstellungen ›
  Erfassung).
- **„ca.“** vor einem Gewicht heißt: geschätzt, kann etwas abweichen. Wiegen macht den Wert wieder genau.

## 4. Übersicht

![Übersicht](bilder/01-uebersicht.png)

- **Drucker** links, druckende zuerst: beim laufenden Druck Fortschrittsbalken mit Restzeit, Ende, Schicht und
  geschätzten Kosten; Hinweise zu diesem Druck (falsches Material, andere Farbe, abrasives Filament, Spule reicht
  nicht) direkt darunter. Dann je AMS die Slots: jede Spule als Ring in ihrer Farbe mit Nummer, Farbe und Rest, der
  geladene Slot markiert, ein Slot mit Filament, aber ohne zugeordnete Spule gestrichelt; dazu Feuchte und Temperatur
  des AMS und eine laufende Trocknung. Daneben die externe Spule. Ein Klick auf den Drucker öffnet ihn. Im Kopf der
  Karte stehen Zustand und Druckstunden gesamt, rechts **Licht** und **Live** (siehe [Drucker](#6-drucker)).
- **Kennzahlen:** Bestand in Kilogramm, dazu Drucke, Kosten und Druckzeit des Monats. Ein Klick öffnet die Spulen bzw.
  die Auswertung.
- **Zuletzt gedruckt** mit Menge und Kosten.
- **Zu erledigen** rechts, jeweils mit der passenden Aktion:
  - Druck mit offenem Ende ([Ende offen](#ende-offen)): **Fertig gedruckt** bucht mit einem Klick, wenn alle Spulen
    des Drucks bekannt sind, sonst **Ansehen**.
  - Nicht gebuchte Drucke, auch solche, deren Druckdatei nicht zu bekommen war.
  - Slots, die nicht zur Meldung des Druckers passen ([Abgleich mit dem Drucker](#abgleich-mit-dem-drucker)).
  - Fällige [Wartung](#wartung) mit **Erledigt**.
  - Spulen im Drucker, die zu lange offen sind ([Feuchte](#feuchte)), mit **Getrocknet**.
  - Spulen im Drucker ohne Preis mit **Preis eintragen** – erst, sobald irgendeine Spule einen Preis hat.
  - Bambu-Spulen, deren Rest laut RFID um 15 Prozentpunkte oder mehr vom berechneten abweicht: **Wiegen** oder
    **Ignorieren**. In den letzten 7 Tagen gewogene Spulen bleiben außen vor.
  - Fällige Steuermeldungen ([Steuer](#steuer)), höchstens drei, mit **Öffnen**; rot, sobald die Frist verstrichen
    ist.
  - Eingangsrechnungen, die zu zahlen sind oder deren Skonto ausläuft: **Zahlen** ([Ausgaben](#ausgaben)).
  - Rechnungen zu mahnen – überfällig, letzte Mahnfrist verstrichen, noch ohne **Letzte Mahnung**, ohne Mahnsperre:
    **Mahnlauf**.
  - Aufträge, deren Liefertermin in den nächsten 7 Tagen liegt oder schon verstrichen ist und die noch nicht geliefert
    sind: **Ansehen**.
  - Serienrechnungen, die angehalten sind oder zuletzt nicht ausgestellt wurden, mit **Ansehen**; Entwürfe aus Serienrechnungen mit **Prüfen**.
  - Fällige Wiedervorlagen bei Kunden, höchstens drei, mit **Anzeigen**.
  - Fast leere Spulen; **Anzeigen** öffnet sie in der Spulenliste.

Das Dringendste steht oben. Sind es viele Einträge, zeigt **Alle … anzeigen** den Rest.

### Übersicht anpassen

![Übersicht anpassen](bilder/01b-anpassen.png)

Mit einem Rechtsklick auf die Seite › **Übersicht anpassen** oder dem Knopf ganz unten:

- **Verschieben:** Karte ziehen, auch in die andere Spalte. Mit der Tastatur: Karte auswählen, Pfeiltasten.
- **Ausblenden:** auf das Minus klicken oder die Karte nach unten in die Leiste ziehen.
- **Dazuholen:** in der Leiste anklicken oder von dort auf die Seite ziehen. Zur Auswahl stehen auch **Druckplan**,
  **Will ich drucken**, **Fast leer**, **Kosten je Monat** und – mit eingerichteter Firma – **Offene Rechnungen**. Eine
  Karte, die gerade nichts zu zeigen hat, bleibt bis dahin weg.
- **Seitenleiste:** Seiten, die du nicht brauchst, blendet das Minus daneben aus. **Übersicht** und **Einstellungen**
  bleiben immer da. Ausgeblendet wird nur der Eintrag, die Daten bleiben.

**Fertig** beendet das Anpassen, **Zurücksetzen** stellt die ursprüngliche Anordnung wieder her. Die Anordnung gilt für
diesen Rechner.

### Spiel

![Spiel](bilder/90-spiel.png)

**Spiel** in der Seitenleiste: Lola, Mandy und Rico bringen Filament zum Drucker und halten Staubmäuse, Motten und
Spaghetti vom Druck fern. 18 Level in drei Werkstätten. Das Spiel ist eine Alpha-Version: Es ist spielbar, aber noch in
Arbeit.

- **Pfeiltasten** oder **WASD**: laufen, Rollen schieben. **Leertaste**: springen, in der Luft noch einmal für einen
  Salto.
- **X**: greifen, basteln, schießen. **1**, **2**, **3**: Figur wechseln. **Esc**: Pause, **M**: Ton aus. Ein
  Spielecontroller geht auch.
- Drei Sterne je Level: geschafft, vier von fünf Filamentresten gesammelt, Geschenk gefunden.
- An der **Werkbank** (Schraubstock im Auswahlraum) tauschst du Filamentreste gegen Verbesserungen.

In den Bilderrahmen hängen deine letzten Drucke. Spulen, Verlauf und Drucker ändert das Spiel nicht, der Spielstand bleibt
auf diesem Rechner. Den Eintrag in der Seitenleiste blendest du unter [Übersicht anpassen](#übersicht-anpassen) aus.

## 5. Spulen

![Spulen](bilder/05-spulen.png)

Filter nach Zustand (Voll, Angebrochen, Fast leer, Leer, Archiv), Material, Hersteller und Lagerort; Suche, Ansicht
als **Raster** oder **Liste**. Voll heißt: Von der Spule wurde noch nichts gedruckt. **Etiketten drucken** (Symbol oben)
druckt Etiketten für alle angezeigten Spulen. **Fehlende Etiketten** steht da, sobald neue Spulen noch kein Etikett haben (auch am
Handy angelegte), und druckt genau diese.
Im Raster sehen die Spulen aus wie die Rolle ihres Herstellers; kennt FilMaNH sie nicht, erscheint eine neutrale.
**Durchsichtig** (rechts neben den Filtern) zeigt alle auf einer durchsichtigen Rolle, auf der gut zu sehen ist, wie viel
noch drauf ist; **Original** zeigt wieder die Rollen der Hersteller.

Die **Sortierung** (Nummer, Füllstand in beide Richtungen, Name, Hersteller, Material, zuletzt benutzt, neueste
zuerst) bleibt gespeichert. Ein Klick auf eine Spule zeigt sie rechts neben der Liste; Filter, Suche und Bildlauf
bleiben dabei stehen.

### Neue Spule

![Neue Spule](bilder/04-neue-spule.png)

Hersteller, Material oder Farbe ins Suchfeld tippen, z.B. „sunlu petg weiß“. Filamente, die du schon hast, stehen oben
unter **Vorhanden**, darunter der **Katalog** mit über 7.000 Filamenten; die Auswahl füllt Farbe, Füllmenge und
Leergewicht aus. Dazu optional Preis (brutto oder netto), Lagerort und **Anzahl**: Bei 3 entstehen drei Spulen mit
eigener Nummer. Steht ein Filament nicht im Katalog: **Ohne Katalog** und selbst eintragen. Auch deine eigenen
Filamentprofile aus Bambu Studio und OrcaSlicer stehen im Katalog.

**Nummer:** Leer bleibt sie automatisch, die Spule bekommt die nächste nie benutzte Nummer. Für ein eigenes
Lagersystem trägst du sie selbst ein – auch die Nummer einer leeren (archivierten) Spule, deren altes Etikett mit ihr
weggeht. Die Nummer einer Spule im Bestand ist vergeben. Bei mehreren Spulen bekommt die erste die eingetragene
Nummer, die weiteren die nächsten freien.

**Rest jetzt** ist für eine schon angebrochene Spule; leer heißt voll. **Leere Spule** ist das Leergewicht aus dem
Katalog. Stimmt es nicht, trag das richtige ein: FilMaNH merkt es sich und nimmt es für jede neue Spule dieses
Filaments, auch in anderen Farben. Vorhandene Spulen bleiben unverändert.

Mit angeschlossener Waage übernimmt der Waagen-Knopf neben **Rest jetzt** und **Leere Spule** das Gewicht; bei **Rest
jetzt** zieht FilMaNH das Leergewicht ab.

Unter **Weitere Angaben**: Füllung, MwSt, Kaufdatum, Händler, Charge und EAN.

![Farbe wählen](bilder/04c-farbe.png)

Die **Farbe** kommt dann aus über 80 Filamentfarben, sortiert nach **Standard**, **Matt**, **Seide**, **Galaxy**,
**Transparent** und **Mehrfarbig** – oder du stellst sie selbst ein. **+** fügt weitere Farben hinzu (bis zu acht),
für Verlaufs- und mehrfarbiges Filament.

Das Suchfeld nimmt auch eine **EAN** (Strichcode auf Spule oder Karton) und einen **Shop-Link**:

- **EAN:** scannen oder eintippen und Enter. Beim ersten Mal das Filament auswählen, FilMaNH merkt sich die EAN.
  Beim nächsten Mal ist das Filament schon gewählt, mit Preis und Händler der letzten Spule.
- **Shop-Link:** den Link zur Produktseite einfügen. FilMaNH liest Name, Preis und Shop von der Seite und schlägt
  passende Filamente aus dem Katalog vor; Preis (in deiner Währung) und Shop werden übernommen. Das klappt nicht bei
  jedem Shop – manche geben diese Daten nicht heraus.

![Shop-Link](bilder/04b-shop-link.png)

Nach dem Anlegen bietet FilMaNH an, gleich das Etikett zu drucken. Bambu-Spulen mit RFID müssen nicht angelegt
werden – einlegen genügt.

### Spule im Detail

![Spule](bilder/06-spule.png)

Restbestand, Ort (Slot oder Lagerort; ein Klick ändert ihn), Material, Preis, Feuchte, **Bewertung** und jede
Buchung im Verlauf. Ist der Rest nur geschätzt, steht **Seit … nicht gewogen.** dabei. **Mehr** zeigt
Restwert und Preis je kg, Genauigkeit, Charge, wann die Spule angelegt, geöffnet und getrocknet wurde, Bambu-ID, EAN,
die gelernte **Korrektur** (wirkt ab der zweiten Wiegung), Mindestbestand und Notiz.

Ein Klick auf eine Buchung im Verlauf zeigt Quelle und Genauigkeit. Wiegungen und Korrekturen lassen sich dort mit
**Rückgängig** zurücknehmen, Drucke im Druck mit **Buchung zurücknehmen**.

Ist die Spule fast leer oder unter 30 %, listet **Reste aufbrauchen** einfarbige Modelle im selben Material, die du
schon gedruckt hast und für die der Rest noch reicht.

![Menü einer Spule](bilder/07-spule-mehr.png)

**Wiegen** und **Etikett drucken** stehen unter dem Rest, **Schließen** (×) blendet die Spule aus. Im Menü **…**:
Bearbeiten, Rest korrigieren, Ort ändern, Weitere Spule wie diese, NFC-Aufkleber, Foto hinzufügen (bzw. ändern und entfernen), Archivieren (bzw. **Zurückholen**) und Löschen. Ein **Foto**
gilt für alle Spulen dieses Filaments und zeigt die echte Farbe im Kreis unten rechts an der Spule; ohne Foto steht dort die
Struktur des Filaments in seiner Farbe – glänzend bei Seide, mit Glitzer bei Galaxy.

**Löschen** entfernt eine Spule endgültig, etwa eine versehentlich angelegte oder eine leere, die nicht mehr gebraucht
wird. Das geht nur, solange kein Druck im **Verlauf** auf sie gebucht ist; sind diese Drucke dort gelöscht, lässt sich
auch die Spule löschen. Sonst **Archivieren** – das behält Verlauf und Kosten.

Die **Bewertung** (1–5 Sterne) gilt für das Filament, also für alle Spulen dieser Sorte; derselbe Stern noch einmal
löscht sie. Unter **Bearbeiten** lassen sich EANs von Hand eintragen, mehrere durch Komma getrennt (z.B. mit Spule
und Refill). Dort lassen sich auch **Hersteller**, **Bezeichnung**, **Material** und **Farbe** ändern (mit derselben Farbauswahl
wie beim Anlegen); das gilt für alle Spulen dieses Filaments.

Unter **Bearbeiten** lässt sich auch die **Nummer** ändern, nach denselben Regeln. Danach gilt das Etikett als fehlend
und steht unter **Fehlende Etiketten**. Holst du mit **Zurückholen** eine leere Spule zurück, deren Nummer inzwischen
eine andere Spule trägt, bekommt sie eine neue Nummer.

Bekommt eine Spule erst nachträglich einen **Preis**, rechnet FilMaNH die Kosten ihrer schon gebuchten Drucke damit
nach. Ändert sich ein vorhandener Preis, bleiben die bisherigen Kosten – außer mit **Kosten bisheriger Drucke mit
dem neuen Preis rechnen**.

### Wiegen

![Wiegen](bilder/08-wiegen.png)

Spule samt Rolle wiegen und das Gewicht eintragen. FilMaNH zieht das Leergewicht ab und übernimmt den Rest. Ohne
Leergewicht geht das nicht – dann unter **Bearbeiten** bei **Leere Spule** eintragen. Weicht das Ergebnis deutlich
vom gerechneten Rest ab, sagt FilMaNH das (fehlt ein Druck? stimmt das Leergewicht?). Korrigierst du das Leergewicht später, rechnet FilMaNH den Rest ab der letzten Wiegung mit dem neuen Wert neu.

**Mit USB-Waage:** Steckt eine Waage am Rechner (z. B. Dymo M5), trägt FilMaNH ihr Gewicht selbst ein. Darunter steht
**Waage · steht** oder **Waage · schwankt**; **Übernehmen** geht erst, wenn der Wert steht. Selbst Getipptes hat
Vorrang, **Wert der Waage übernehmen** schaltet zurück. Die Dymo-Waagen schalten sich nach 3 Minuten ab, dann steht
dort **Waage aus – Taste an der Waage drücken**. Einzurichten ist nichts; FilMaNH rechnet immer in Gramm, auch wenn
die Waage Unzen zeigt. Unter Windows ist das noch nicht mit einer echten Waage geprüft.

**Rest korrigieren** setzt den Rest direkt, auf Wunsch mit Grund.

### Etiketten

![Etiketten](bilder/09-etiketten.png)

Auf dem Etikett: Nummer, Farbe (davor das Material, wenn es nicht schon in der Bezeichnung steht), Hersteller und
Bezeichnung, wann die Spule geöffnet wurde, und ein QR-Code mit der Nummer (abschaltbar: **QR-Code mit der
Spulennummer**). Bei ungeöffneten Spulen steht „Geöffnet“ mit einem Strich zum Eintragen von Hand. Unter **Auf dem
Etikett** kommen auf Wunsch **Drucktemperatur** (laut Filamentkatalog, wo bekannt), **Lagerort**, **Kaufdatum**,
**Preis**, **Füllmenge** und **Rest** in eine Zusatzzeile; das Etikett rückt dafür etwas zusammen, eine zu lange Zeile
wird gekürzt. **Füllmenge** ist die volle Rolle, **Rest** das, was beim Drucken des Etiketts noch drauf ist („Rest 930
g“). FilMaNH merkt sich die Auswahl.

Unter **Drucken über:**

- **Brother QL per USB** (Mac, z.B. QL-570): FilMaNH druckt direkt, ohne Treiber. Unter **Format** stehen alle
  Rollen, die der Drucker kann; die eingelegte ist markiert. Passt das gewählte Format nicht zur eingelegten Rolle,
  sagt FilMaNH das und druckt nicht; nach dem Wechsel **Erneut prüfen**. Das Etikett passt sich dem Format an, die
  Vorschau zeigt genau das Druckbild.
- **Drucker des Systems:** jeder eingerichtete Drucker mit Namen und Modell, der Standarddrucker ist markiert.
  FilMaNH druckt direkt darauf, ohne weiteren Dialog – Etikettendrucker (Brother, Dymo, Niimbot, Phomemo, Zebra,
  Rollo) ebenso wie ein Bürodrucker für Etikettenbögen.
- **Druckdialog des Systems …** öffnet den gewohnten Dialog, etwa um als PDF zu sichern.

Die Vorschau zeigt alle Etiketten bzw. alle Bögen so, wie sie gedruckt werden.

![Etikettenbögen](bilder/09b-etiketten-bogen.png)

Unter **Vorlage** stehen Etikettenrollen sowie A4-Bögen von Avery Zweckform und Herma und US-Letter-Bögen von Avery,
jeweils mit Bestellnummer (gleichwertige zusammengefasst), Größe und Anzahl je Bogen. Passt keine, legt **Eigene
Größe …** ein einzelnes Etikett oder einen Bogen mit Spalten, Zeilen, Rändern und Abständen an. Ein einzelnes Etikett
ist immer quer gestaltet; führt der Druckertreiber es hochkant (etwa Dymo 36 × 89 mm), druckt FilMaNH quer darauf.

**Anzahl je Spule** druckt mehrere gleiche Etiketten, **Beginnen bei Etikett** nutzt angefangene Bögen weiter.
**Rahmen mitdrucken** druckt die Umrisse mit – zum Ausrichten erst auf Normalpapier. Im Druckdialog die Skalierung
auf 100 % lassen. FilMaNH merkt sich, welche Spulen ein Etikett haben.

**NFC-Aufkleber** im Menü **…** einer Spule zeigt den Inhalt für einen Aufkleber als QR-Code (offenes Format
OpenSpool), dazu Material, Drucktemperatur und Größe. Die Android-App und die Station mit NFC-Leser beschreiben
Aufkleber direkt; für andere NFC-Apps den QR-Code scannen oder den Inhalt mit **Kopieren** übernehmen. **Nach dem
Anlegen gleich zeigen** öffnet das Fenster nach jeder neuen Spule. Wie viele Aufkleber und eingebaute Chips eine Spule
hat, steht in ihrer Ansicht.

### Feuchte

PETG, PCTG und PET zeigen nach 30 Tagen offen einen Hinweis, TPU und TPE nach 14 Tagen, PA, PPA, PC, PVA und BVOH
nach 7 Tagen. Gezählt wird ab dem Öffnen bzw. der letzten Trocknung. Steckt die Spule in einem AMS mit unter 20 %
Feuchte, gibt es keinen Hinweis. **Getrocknet** (am Hinweis oder in der Spule) setzt die Zeit zurück.

## 6. Drucker

![Drucker](bilder/10-drucker.png)

In der Seitenleiste stehen alle Drucker, beim Drucken mit Fortschritt; ein Klick öffnet die Seite des Druckers.

Der laufende Druck in 3D in den Farben der zugeordneten Spulen – der schon gedruckte Teil voll, der Rest
durchscheinend –, dazu Fortschritt, Schicht, Restzeit und Uhrzeit des Endes. Darunter die Filamente des Drucks mit der
Spule im Slot (Nummer wie auf dem Etikett); ein Klick darauf ordnet neu zu, das Modell färbt sich sofort um.

Die Schicht, die gerade entsteht, glüht. Die Kamera umkreist das Modell von selbst und fliegt ab und zu an die Düse;
wo die Düse ist, schätzt FilMaNH aus dem Drucktempo. Ziehen dreht, das Mausrad zoomt, ein Doppelklick setzt zurück; nach
15 Sekunden ohne Bedienung fährt die Kamera weiter. Ist im System „Bewegung reduzieren“ an, steht sie still. Schafft der
Rechner die Ansicht nicht flüssig, zeigt FilMaNH eine einfachere aus Linien.

Die **Restzeit** rechnet FilMaNH genauer als der Drucker: Es kennt aus den bisherigen Drucken die Zeit fürs Vorbereiten
und merkt ab 10 %, ob dieser Druck schneller oder langsamer läuft als vom Slicer vorhergesagt. Dann steht **angepasst**
dabei; hält man die Maus darauf, zeigt es auch die Angabe des Druckers. Das geschieht je Drucker erst ab drei Drucken und
nur, wenn es dort nachweislich genauer ist.

Beim Druckstart prüft FilMaNH:

- **Falsches Material oder andere Farbe** als in der Druckdatei vorgesehen, mit dem Slot. **Spule zuordnen** öffnet
  die Auswahl für diesen Slot, Vorschläge passend zur Druckdatei; **Ignorieren** blendet den Hinweis für diesen Druck
  überall aus.
- **Spule reicht nicht:** mit Uhrzeit, wann sie leer wird, und ob eine Ersatzspule im AMS steckt.
- **Abrasives Filament** (mit Kohle- oder Glasfaser, Glow) auf einer Düse aus Edelstahl oder Messing: Die Düse
  verschleißt, besser eine gehärtete. Welche Düse eingebaut ist, meldet der Drucker.

![AMS](bilder/11-drucker-ams.png)

Weiter unten: Drucker und AMS als Bild. Jede Spule steht in ihrer Farbe im Fenster, auf der Zuführung das Material;
der geladene Slot ist markiert, ein Slot mit Filament, aber ohne zugeordnete Spule gestrichelt. Darunter Nummer,
Name und Rest; ein Klick auf einen Slot öffnet die [Zuordnung](#spule-zuordnen). Feuchte und Temperatur stehen auf
dem AMS, beim AMS HT in seiner Anzeige; eine laufende Trocknung mit Restzeit darüber. Ohne Verbindung zeigt FilMaNH
die gespeicherten Zuordnungen. Danach der Feuchteverlauf der letzten 7 Tage mit der letzten Trocknung und die externe
Spule. H2D und H2C haben zwei externe Halter (links und rechts); ein leerer, nicht zugeordneter wird nicht gezeigt.
Eine Spule aus **Spulen im Regal** auf einen Slot ziehen ordnet sie zu. Dazu die [Wartung](#wartung), die letzten
Drucke dieses Druckers und ganz unten Modell, Firmware und IP-Adresse. **Einrichtung** oben rechts führt zu den
Druckereinstellungen.

Am H3C steht das AMS 3H mit seinen neun Slots als Bild und darunter als Kacheln; die externen Eingänge heißen
**extern 1** bis **extern 9**. Der P3C mit dem AMS 3P (sieben Slots) ist genauso eingebaut, aber noch nicht an einem
echten Gerät geprüft. Hat ein Drucker verschieden große Düsen, steht die Größe am Platz, z.B. „7 · ⌀ 0,6“ – am H3C noch
nicht mit gemischten Düsen geprüft.

![Live](bilder/10c-live.png)

**Live** oben rechts zeigt das Kamerabild, solange die Seite offen ist; hängt es, steht links oben, wie alt es ist. In
der Übersicht öffnet **Live** an der Druckerkarte die Seite gleich mit Bild. X1, H2D, H2S, H2C und P2S
liefern Video, A1, A1 mini, P1P und P1S Einzelbilder. Für Video muss am Drucker **LAN Mode Liveview** eingeschaltet
sein (Einstellungen am Drucker, oft ab Werk aus). Ist es aus, steht das auf der Druckerseite, und die Übersicht zeigt
kein **Live**. Bricht das Bild ab, verbindet **Erneut versuchen** neu. Bei Bambu-Druckern sieht FilMaNH nur zu;
bei manchen anderen schaltet es für das Bild die Kamera ein.

Ein Klick aufs laufende Bild koppelt es aus: Es läuft dann nur noch in einem eigenen Fenster ohne Titelleiste. Ziehen
verschiebt das Fenster, an den Rändern ändert sich die Größe; ein Klick ins Bild öffnet das Menü mit **Immer im
Vordergrund** und **Schließen**. **Zurück ins Programm** auf der Druckerseite holt es wieder herein.

Während eines Drucks stehen unten im Fenster Restzeit, Schicht und – bei mehrfarbigen Drucken – die Zeit bis zum
nächsten Farbwechsel, mit einem Punkt in der Farbe, die dann kommt. **Restzeit**, **Schicht** und **Nächster
Farbwechsel** im Menü blenden die Angaben einzeln ein und aus.

**Speicher** zeigt nach **Anzeigen**, was auf der Speicherkarte bzw. im internen Speicher des Druckers liegt:
Kameraaufzeichnungen, Zeitraffer und Druckdateien, je mit Zahl und Größe. **Löschen …** entfernt einen ganzen Bereich;
aufgeklappt lassen sich einzelne Dateien auswählen. FilMaNH fragt vorher nach und löscht nur, wenn der Drucker
verbunden ist und nicht druckt – System- und Protokolldateien des Druckers nie. Zeitraffer von Drucken in FilMaNH
sichert es vorher im Druckordner, Druckdateien bei **Druckdateien aufbewahren** ebenso, soweit die Speichergrenze
reicht. **in FilMaNH gesichert** heißt: Die Datei liegt schon auf dem Rechner.

**Licht** oben rechts schaltet das Innenlicht des Druckers an oder aus (beim H2C beide Innenlichter), in der Übersicht
das Lampensymbol an der Druckerkarte. Es erscheint nur, wenn der Drucker verbunden ist und ein Innenlicht meldet. Außer
dem Innenlicht schaltet FilMaNH am Drucker nur bei manchen Marken die Kamera für **Live**.

### Snapmaker U1

![Snapmaker U1](bilder/10d-u1.png)

FilMaNH liest auch den Snapmaker U1, mit Original- und mit Extended Firmware. Die Suche findet ihn über mDNS, auch in
einem anderen Netz, wenn der Router mDNS weiterreicht; sonst die IP-Adresse eingeben. Einen Zugangscode braucht er
nicht. Nur wenn der Drucker eine Anmeldung verlangt (Extended Firmware mit „Require Login“), fragt FilMaNH nach dem
**API-Schlüssel**. Verbunden wird über Port 80 bzw. 7125.

Die vier Köpfe stehen unter **Köpfe** als **T1** bis **T4**, jeder mit seiner Spule. Snapmaker-Spulen mit Chip legt
FilMaNH beim Einlegen selbst an, mit Sorte, Farbe und Füllmenge vom Chip. Jedes Filament eines Drucks wird von der
Spule in dem Kopf gebucht, auf dem es lief. Läuft eine Spule leer und der U1 macht mit einem Kopf mit gleicher Spule
weiter (Auto-Refill), teilt FilMaNH den Verbrauch auf beide auf. Was lief, während FilMaNH aus war, holt es aus dem
Druckverlauf des U1 nach: Fertige Drucke werden gebucht, abgebrochene stehen unter **Ende offen**.

Ist am U1 Spoolman eingerichtet (Extended Firmware, eigener Spoolman-Server), meldet er je Kopf die Spoolman-Spule.
FilMaNH nimmt dann die aus Spoolman übernommene Spule in den Kopf; eine, die es noch nicht kennt, liest es über den
Drucker aus Spoolman und legt sie an, wie Spulen mit Chip. Ist FilMaNH mit demselben Spoolman verbunden
(Einstellungen › Daten › **Spoolman**), meldet der U1 seinen Verbrauch selbst an Spoolman; FilMaNH bucht den Druck aus
der Druckdatei und überträgt ihn nicht noch einmal. NFC-Aufkleber, die du in FilMaNH einer Spule zuordnest, stehen
dann auch in Spoolman, wo die Extended Firmware sie sucht. Ohne Verbindung ändert FilMaNH in Spoolman nichts.

**Live** zeigt mit der Extended Firmware das Video der Kamera flüssig (25 Bilder pro Sekunde); mit der Original-Firmware
etwa ein Bild pro Sekunde, dafür fordert FilMaNH die Kamera an, solange das Bild offen ist. **Licht**
schaltet die Kammerbeleuchtung, **Speicher** zeigt die Druckdateien auf dem U1 und löscht sie auf Wunsch. Zeitraffer
holt FilMaNH vom U1 nicht.

### Weitere Drucker (experimentell)

FilMaNH liest auch Klipper-Drucker, Creality, Prusa, Anycubic, Elegoo und Flashforge. Diese Anbindungen sind nach den Quellen offener Projekte gebaut
und im Simulator geprüft, aber noch an keinem echten Gerät erprobt; solche Drucker tragen den Hinweis **experimentell**.
Eine kurze [Rückmeldung](https://github.com/NikolausH76/FilMaNH/issues) hilft.

- **Klipper** (Moonraker, z.B. Qidi, Sovol, Elegoo Neptune 4, Voron): Die Suche findet ihn über Port 7125, einen
  Zugangscode braucht er nicht. Nach einem **API-Schlüssel** fragt FilMaNH nur, wenn der Drucker eine Anmeldung
  verlangt. Als Name schlägt es den Rechnernamen des Druckers vor. Ein Extruder ist die externe Spule, mehrere stehen
  unter **Köpfe**; Mehrfarbsysteme erscheinen als **MMU** (Happy Hare), **AFC** oder **QIDI Box**. **Licht** gibt es,
  wenn am Drucker ein Ausgang oder eine LED als Licht benannt ist (z.B. `caselight`); **Live** zeigt die erste Kamera,
  die Moonraker kennt. Spoolman am Drucker gilt wie beim U1.
- **Creality** (K1-Familie, K2-Familie mit CFS, Hi, Ender-3 V3, K3): über den WebSocket des Druckers, ohne Anmeldung und
  ohne Einstellung am Drucker. Die Plätze im CFS heißen **A** bis **D** wie am Drucker. Den Verbrauch nimmt FilMaNH aus
  der Dateiliste des Druckers, den G-Code selbst gibt er nicht heraus; abgebrochene Drucke schätzt es über den
  Fortschritt. **Live** gibt es nur mit älterer Firmware (Standbilder), neuere hat nur WebRTC.
- **Prusa** (MK3.5, MK3.9, MK4/MK4S, MINI, XL, CORE One) über PrusaLink: FilMaNH fragt nach dem **Passwort**, es steht
  am Drucker unter **Einstellungen › Netzwerk › PrusaLink**. Die Seriennummer kennt FilMaNH erst danach. Der MMU3
  erscheint als **MMU**, der XL unter **Köpfe**. PrusaLink hat weder Kamera noch Licht; abgebrochene Drucke bucht
  FilMaNH nach der Druckzeit.
- **Anycubic** (Kobra 3, Kobra 4, Kobra S1, Kobra X): nur im **LAN-Modus**, einzuschalten am Drucker unter
  **Einstellungen › Netzwerk › LAN-Modus**; einen Zugangscode braucht er nicht. Im LAN-Modus gehen die Anycubic-App und
  das Drucken über die Cloud nicht; mit neuerer Firmware nimmt er den Drucker auch aus deinem Anycubic-Konto, und dort
  bleibt er nach dem Ausschalten entfernt. Die Plätze erscheinen als **ACE 1** mit **Slot 1** bis **4**, ohne ACE als
  externe Spule. Den Verbrauch meldet der Drucker, oft erst nach dem Ende; abgebrochene Drucke schätzt FilMaNH über die
  Schicht. **Licht** gibt es am Kobra S1. Für das **Live-Bild** schaltet FilMaNH die Kamera ein und danach wieder aus;
  solange macht der Drucker sein Licht an, und bis zum ersten Bild dauert es einige Sekunden. Kobra 2 und ältere gehen
  nicht.
- **Elegoo** (Centauri Carbon): ohne Anmeldung, am Drucker ist nichts einzustellen. Die vier Plätze des Canvas erscheinen
  als **Canvas** mit **Slot 1** bis **4**, ohne Canvas hängt die Spule extern. Im Druck gibt der Drucker die Druckdatei
  nicht heraus: Gramm und Buchung kommen kurz nach dem Ende, abgebrochene Drucke bis zur letzten Schicht. Bei Dateien
  vom USB-Stick trägst du den Verbrauch von Hand ein. **Licht** und **Live** gehen; für das Bild hat der Drucker nur
  wenige Plätze – bleibt es aus, schließe andere Programme, die es zeigen.
- **Elegoo Centauri Carbon 2**: nur im **LAN-Modus**, einzuschalten am Drucker unter **Einstellungen › Netzwerk ›
  LAN-Modus**. Ist dort ein **Zugangscode** vergeben, fragt FilMaNH danach. Im LAN-Modus gehen die Elegoo-App und das
  Drucken über die Cloud nicht. Canvas, Verbrauch, **Licht** und **Live** wie beim Centauri Carbon. Lief ein Druck,
  während FilMaNH aus war, und wurde abgebrochen, steht er unter **Ende offen**: Wie weit er kam, sagt der Drucker
  nicht.
- **Flashforge** (Adventurer 5M und 5M Pro, AD5X, Creator 5 und 5 Pro, Guider 4): meist nur im **LAN-Modus**,
  einzuschalten am Drucker in den Netzwerk-Einstellungen. Dort steht auch der **Zugangscode** („Check Code“, acht
  Zeichen aus Ziffern und Kleinbuchstaben). Im LAN-Modus gehen die Flashforge-App und das Drucken über die Cloud nicht.
  Die Plätze des AD5X erscheinen als **IFS** mit **Slot 1** bis **4**, der Halter daneben als externe Spule; der Creator
  5 steht unter **Köpfe**. Nur der AD5X nennt die Gramm je Filament, die anderen die Summe: Kommt am Creator 5 mehr als
  eine Spule in Frage, trägst du den Verbrauch von Hand ein. Abgebrochene Drucke schätzt FilMaNH über den Fortschritt.
  **Licht** gibt es am 5M Pro und am Creator 5, **Live** nur, wenn der Drucker eine Kamera hat.

Läuft die Kamera bei Elegoo oder Flashforge nicht, schaltet FilMaNH sie für **Live** ein und danach wieder aus.

Außer bei Flashforge zeigt **Speicher** die Druckdateien und löscht sie auf Wunsch, nie während eines Drucks. Was lief,
während FilMaNH aus war, holt es bei Klipper, Creality und Elegoo aus dem Druckverlauf des Druckers nach; Prusa,
Anycubic und Flashforge führen keinen.

### Spule zuordnen

![Spule zuordnen](bilder/12-zuordnen.png)

Ein Klick auf einen Slot fragt **Welche Spule steckt in diesem Slot?** Darüber steht, was FilMaNH zugeordnet hat und
was der Drucker meldet. Die Liste zeigt zuerst die Spulen, die dazu passen, dann die, die in keinem Drucker stecken,
zuletzt die aus anderen Slots – jeweils mit Nummer, Lagerort bzw. Slot und Rest. Eine Spule aus einem anderen Slot
wechselt hierher. **Slot ist leer** löst die Zuordnung.

Fehlt die Spule noch im Bestand, legt **Neue Spule …** sie an und ordnet sie gleich diesem Slot zu – bei laufendem
Druck gilt sie für ihn. Die Suche beginnt mit Material und Farbe vom Drucker bzw. aus der Druckdatei.

### Abgleich mit dem Drucker

![Abgleich](bilder/11b-abgleich.png)

Jeder Bambu-Drucker meldet je Slot, was eingestellt ist (Material, Farbe, bei Bambu-Spulen der RFID-Chip) und ob
Filament steckt. FilMaNH vergleicht das mit der zugeordneten Spule, auch ohne laufenden Druck:

- **Welche Spule steckt drin?** Der Drucker meldet anderes Material, eine deutlich andere Farbe oder einen anderen
  RFID-Chip als die zugeordnete Spule – oder es ist noch keine zugeordnet. Darunter steht, was **In FilMaNH**
  zugeordnet ist und was der **Drucker meldet**. Die Knöpfe sind die Antworten: **#… steckt drin** für die bisherige
  Spule oder die eine, die zur Meldung passt; **Andere Spule …** bzw. **Spule wählen …** öffnet die Auswahl.
- **… ist leer. … herausgenommen?** Der Slot ist laut Drucker leer. **Ja, herausgenommen** löst die Zuordnung,
  **Steckt noch drin** behält sie (z.B. wenn nur das Filament ausgefahren ist).

Ohne Bambu-Chip sieht der Drucker die Farbe nicht: Er meldet, was für den Slot am Drucker oder in Bambu Studio
eingestellt ist (**am Drucker eingestellt**). Das kann von der eingelegten Spule abweichen – gedruckt wird trotzdem,
was im Slot steckt.

Eine Antwort gilt, bis der Drucker etwas anderes meldet; ebenso eine Zuordnung von Hand. Zugeordnet wird nur auf Klick
– automatisch nur Bambu-Spulen mit RFID, denn nur deren Kennung ist eindeutig.

### Wartung

![Wartung](bilder/10b-wartung.png)

Auf der Druckerseite steht der Wartungsplan: jede Aufgabe mit ihrem Abstand in Druckstunden oder Tagen, Wochen bzw.
Monaten und dem, was bis zur nächsten bleibt. Die Druckstunden zählt FilMaNH aus den erfassten Drucken, ohne Pausen. Beim ersten
Mal legt es Vorschläge für das Modell an:

- **Düse prüfen, Hotend reinigen:** alle 200 Druckstunden
- **Führungen reinigen und ölen** und **Z-Spindeln schmieren:** alle 3 Monate
- **Riemenspannung prüfen:** alle 6 Monate
- **Kohlefaserstangen reinigen** (X1 und P1): alle 30 Tage
- **Luftfilter prüfen** (geschlossene Drucker): alle 6 Monate

**Erledigt** zählt ab jetzt neu. **Ändern** passt Name und Abstand an oder löscht die Aufgabe, **Aufgabe hinzufügen**
legt eigene an. Fällige Aufgaben stehen auch in der Übersicht, dort ebenfalls mit **Erledigt**.

## 7. Druckdatei prüfen

![Druckdatei prüfen](bilder/13-druckdatei.png)

Vor dem Druck klären, ob das Filament reicht: In Bambu Studio oder OrcaSlicer die geslicte Platte als `.gcode.3mf`
exportieren und auf das FilMaNH-Fenster ziehen oder über **Druckdatei prüfen** auswählen. FilMaNH zeigt je Filament,
welche Spulen reichen, und schätzt die Kosten (Material, Strom, Maschine). Dauern Drucke auf diesem Drucker erfahrungsgemäß
länger oder kürzer, als der Slicer sagt, steht die erwartete Dauer vor der des Slicers. Reicht keine Spule allein, aber zwei
gleiche zusammen, steht **reicht zusammen** mit beiden Nummern. Ist das Filament abrasiv und die Düse aus Edelstahl
oder Messing, steht eine Warnung dabei. **Verkaufspreis** (aufklappen) rechnet aus den Kosten einen Preis wie bei den
[Projekten](#10-projekte). Hat die Datei mehrere Platten, lässt sich oben die Platte wählen.

**Einplanen …** übernimmt die Datei in den [Druckplan](#8-druckplan).

## 8. Druckplan

![Druckplan](bilder/57-druckplan.png)

Der Druckplan verteilt Drucke auf deine Drucker und zeigt, was als Nächstes dran ist. FilMaNH plant nur; gestartet
wird wie bisher im Slicer oder am Drucker.

![Druck einplanen](bilder/58-einplanen.png)

**Druck einplanen …** nimmt eine geslicte Datei (`.gcode.3mf` aus Bambu Studio oder OrcaSlicer); auf dieser Seite
lässt sie sich auch ins Fenster ziehen. Dazu **Anzahl**, **Fertig bis**, **Auftrag** (setzt den Liefertermin, 18 Uhr)
und **Darf über Nacht laufen**. Darunter steht sofort, auf welchen Drucker und wann der Druck käme, ob er rechtzeitig
fertig wird und ob das Filament reicht. **Nur vormerken** legt ihn ohne Zeit ab; ohne Datei geht das nur mit einem
Namen.

- **Als Nächstes**: je Drucker der nächste Druck und ob sein Filament eingelegt ist. **Öffnen** öffnet die Datei im
  Slicer, **Einkauf** steht da, wenn Filament fehlt.
- **Zeitstrahl**: eine Zeile je Drucker, die Ruhezeit schraffiert, Liefertermine gestrichelt. Einen Druck ziehen
  verschiebt ihn, auch auf einen anderen passenden Drucker; er bleibt dann dort, bis du **Automatisch einplanen**
  wählst. **Liste** zeigt dasselbe nach Tagen.
- **Filament für den Plan**: was alle geplanten Drucke zusammen brauchen, ob es reicht und was danach übrig ist.
- **Noch nicht eingeplant**: Vorgemerktes. **Datei wählen …** ergänzt die Druckdatei, **Einplanen** gibt dem Druck
  eine Zeit.

Ein Rechtsklick auf einen Druck bietet **Im Slicer öffnen**, **Bearbeiten …**, **Als gedruckt abhaken**, **Nur diesen
Druck entfernen** (bei mehreren gleichen) und **Aus dem Plan entfernen**.

**So wird verteilt:** Eine Datei kommt nur auf Drucker des Modells, für das sie geslict ist. Drucke mit Termin gehen
vor. In der Ruhezeit beginnt kein Druck, ein langer darf aber hineinlaufen. Sonst kommt zuerst, wessen Filament schon
eingelegt ist und wonach der Drucker am kürzesten stillsteht. Läuft ein Druck länger oder kommt einer dazu, rechnet
FilMaNH neu.

**Abgehakt wird von selbst:** Startest du einen geplanten Druck, erkennt FilMaNH ihn am Namen oder an Dauer und
Gewicht. Ist er fertig, verschwindet er aus dem Plan; wird er abgebrochen, wird er neu eingeplant. Ist ein Druck zu
Ende, nennt die Mitteilung den nächsten.

## 9. Verlauf

![Verlauf](bilder/14-verlauf.png)

Jeder Druck mit Bild, Drucker, Uhrzeit, Dauer, Verbrauch und Kosten; gibt es ein Foto vom fertigen Teil, steht es
statt der Vorschau. Ein Klick auf das Bild zeigt den Druck in 3D. Filter nach Zeitraum, Ergebnis (Fertig,
Abgebrochen, Läuft oder offen, Nicht gebucht), Drucker und Material, Suche, Brutto oder Netto. **CSV** exportiert die
Liste. Unten blättern, wahlweise **10**, **25** oder **50 je Seite**.
Je Tag stehen rechts Menge und Kosten zusammen.

**Löschen:** Drucke anhaken (das Kästchen über der Liste wählt alle der Seite), dann **Löschen** und **Wirklich
löschen**. Eintrag, Druckdatei, Fotos und Zeitraffer verschwinden; der Verbrauch bleibt auf den Spulen gebucht.
Laufende Drucke lassen sich nicht löschen.

### Druck im Detail

![Druck](bilder/15-druck.png)

- **Foto:** das letzte Bild des Zeitraffers, wenn beim Senden des Drucks „Zeitraffer“ eingeschaltet war. Ohne
  Zeitraffer das letzte Bild der Kameraaufzeichnung, falls der Drucker während des Drucks aufzeichnet (z.B. P2S).
  **3D** (in den Farben der Spulen) und **Bild** zeigen die Druckdatei.
- **Eigene Fotos:** darunter beliebig viele – mit **+** oder indem du Bilder ins Fenster ziehst. Ohne Bild aus
  Zeitraffer oder Kamera steht das erste groß. Ein Klick öffnet die große Ansicht: **←** **→** blättern, **Esc**
  schließt, **Löschen** entfernt das Foto.
- **Zeitraffer** abspielen. Mit **Zeitraffer herunterladen** (Einstellungen › Erfassung) liegt er nach dem Druck auf
  dem Rechner, sonst kommt er beim Abspielen vom Drucker. **Speichern …** sichert ihn; auf dem Mac wird ein AVI dabei
  zu einer `.mov`, die QuickTime abspielt. War der Zeitraffer beim Drucken aus, steht das hier. Sonst holt
  **Zeitraffer suchen** ihn (oder das letzte Bild der Kameraaufzeichnung) nachträglich vom Drucker.
- **Filament** je Spule mit Menge (davon Spülen) und Kosten; **Kosten** aufgeschlüsselt nach Material, Strom und
  Maschine, netto und brutto. Während des Drucks stehen die aus der Druckdatei geschätzten Kosten da. Hat eine Spule
  keinen Preis, steht **Preis fehlt** bzw. „+ ?“ hinter dem bekannten Betrag (auch im Verlauf), darunter die Spule
  mit Link.
- **Spule im Druck gewechselt** (z.B. auf die Ersatzspule im AMS): Das Filament steht mit seinen Abschnitten je Spule
  und Schicht da; gebucht wird je Abschnitt.
- **Im Slicer öffnen** öffnet die aufbewahrte Druckdatei mit dem Programm, das das System für 3MF-Dateien nimmt, z.B.
  Bambu Studio oder OrcaSlicer. Stammt das Modell von MakerWorld, führt **MakerWorld** dorthin.
- **Projekt:** den Druck einem [Projekt](#10-projekte) zuordnen oder mit **Neues Projekt …** eines anlegen;
  abgeschlossene Projekte stehen nicht zur Auswahl. **Verkaufspreis** (aufklappen) rechnet den Preis für diesen
  Druck. Darunter eine **Notiz**.
- Menü **…**: **Als Ausschuss markieren** (Teil unbrauchbar – zählt in der Auswertung als Fehldruck; **Kein
  Ausschuss** hebt das auf), **Buchung zurücknehmen** (danach bucht FilMaNH erst wieder auf **Buchen**) und, solange
  nicht gebucht ist, **Druckdatei neu suchen**.
- Jede Druckdatei prüft FilMaNH am Inhalt: Schichtzahl und die Filamente, die der Drucker tatsächlich nutzt. Eine
  ältere Datei gleichen Namens wird so nicht verwendet.
- **Nicht gebucht – Spule wählen.** erscheint, wenn für ein Filament keine eingetragene Spule in Frage kommt (im Slot,
  aus dem gedruckt wurde, ist keine) oder die Spule erst nach dem Druck in den Slot kam (sie könnte schon für den
  nächsten Druck sein). Die Spule wählst du selbst und klickst **Buchen**.
- Ältere Drucker wie P1S und A1 mini melden nur beim Druckstart, aus welchem Slot gedruckt wird. Lief FilMaNH da
  nicht, bucht es auf die eingetragene Spule mit gleichem Material und gleicher Farbe. Stimmt sie nicht: im Menü **…**
  **Buchung zurücknehmen**, die richtige Spule wählen und **Buchen**.
- **Druckdatei nicht verfügbar** oder ohne Filamentangaben: **Verbrauch eintragen …** – je Zeile Spule und Gramm,
  **Weitere Spule** für mehrere, dann **Buchen**. Bei Bambu-Spulen schlägt FilMaNH die Menge aus der RFID-Anzeige vor
  („laut RFID, grob“).
- **Spule leer gelaufen:** Meldet der Drucker im Druck „aufgebraucht“, setzt FilMaNH die Spule auf 0 g und nimmt sie
  aus dem Slot. Den Rest des Drucks liefert die nächste Spule – die Ersatzspule im AMS oder die, die du dem Slot
  zuordnest. Ist sie FilMaNH unbekannt (ohne RFID nachgefüllt), fragt es nach ihr und bucht, sobald sie zugeordnet ist
  (**Spule zuordnen** am Abschnitt). Lief FilMaNH beim Nachfüllen nicht, teilt es beim Buchen: Die alte Spule hat
  geliefert, was sie zu Druckbeginn noch hatte. Zeigt eine leer gelaufene Spule doch noch Rest, setzt **Rest auf 0
  setzen** ihn auf 0.
- Hat der Drucker Objekte übersprungen, ist trotzdem die volle Menge der Druckdatei gebucht; Wiegen macht den Bestand
  wieder genau.
- Bei Abbrüchen steht der Grund oben. Alle Fehlermeldungen des Druckers während des Drucks stehen unter **Meldungen
  des Druckers**.

### Ende offen

![Ende offen](bilder/16-druck-offen.png)

Konnte FilMaNH das Ende eines Drucks nicht beobachten und auch später nicht sicher klären: **Fertig gedruckt**
oder **Abgebrochen …** mit der Schicht wählen, wo nötig auch die Spule. Danach wird gebucht. Hat FilMaNH den Druck
nur als Datei auf der Speicherkarte gefunden (der Rechner war aus), gibt es zusätzlich **Nicht gedruckt**.

Drucke, die ganz liefen, während FilMaNH aus war, findet es nur über ihre Datei auf der Speicherkarte bzw. dem
USB-Stick des Druckers. Steckt keins von beiden im Drucker, sagt das die Druckerseite; **Im Hintergrund weiterlaufen**
schaltet dort **Mit dem Rechner starten** und **Beim Schließen weiterlaufen** ein.

## 10. Projekte

![Projekte](bilder/17a-projekte.png)

Ein Projekt fasst Drucke für einen Auftrag oder Kunden zusammen, mit Summen für Filament, Zeit und Kosten.
**Neues Projekt** legt eines an. Drucke kommen über **Drucke hinzufügen** dazu oder im Druck unter **Projekt**.

![Projekt](bilder/17b-projekt.png)

- **Name**, **Kunde** und **Notiz**.
- **Drucke** mit Datum, Drucker, Menge und Kosten; abgebrochene und Ausschuss sind markiert. **×** nimmt einen Druck
  wieder heraus.
- **Zukaufteile:** was dazukommt, ohne gedruckt zu sein – z.B. LED-Leiste, Schrauben, Versand. **Zukaufteil hinzufügen**
  mit **Name**, **Menge** und **Stückpreis brutto** oder **netto**, je nachdem, wie die Beträge gerade angezeigt
  werden. Ein Klick auf die Zeile ändert sie, **×** entfernt sie. **Gesamtkosten** zählt Drucke und Zukaufteile zusammen.
  **Foto hinzufügen …** (Kamerasymbol) hängt Fotos an, z.B. vom Teil oder vom Beleg; Bilder lassen sich auch auf die
  Zeile ziehen. Sie stehen zusätzlich unter **Fotos**; ein entferntes Zukaufteil lässt seine Fotos im Projekt.
- **Verkaufspreis:** die Druckkosten (Material, Strom, Maschine) plus **Arbeitszeit** zum Stundensatz aus
  Einstellungen › Kosten, darauf der **Zuschlag für Fehldrucke** und darauf der **Aufschlag** – netto, brutto und je
  **Stück**. Der Aufschlag gilt je Projekt; leer bleibt die Vorgabe aus den Einstellungen. Gehören Fehldrucke (abgebrochen oder Ausschuss) zum Projekt, stecken sie schon in den Druckkosten; der Zuschlag wird um sie kleiner. Zukaufteile kommen ohne Zuschlag für Fehldrucke dazu; den Aufschlag bekommen sie nur mit Häkchen bei
  **Aufschlag** (ohne z.B. für den Versand). **Als Artikel anlegen …** macht daraus einen [Artikel](#artikel) für
  Angebote und Rechnungen; die Artikel des Projekts stehen darunter mit Preis.
- **Angebot** und **Rechnung** oben legen einen Entwurf mit dem Verkaufspreis an. Rechts stehen der **Auftrag**, zu dem
  das Projekt gehört ([Aufträge](#aufträge)), und die **Belege** des Projekts.
- **Fotos:** eigene Fotos des Projekts und die seiner Drucke, mit Link zum Druck. **Foto hinzufügen …** oder Bilder
  ins Fenster ziehen; ein Klick öffnet die große Ansicht.
- **CSV** exportiert die Drucke, **Drucken …** eine Übersicht als A4-Seite mit Zukaufteilen, Summe und Verkaufspreis (im Druckdialog
  auch als PDF).
- **Abschließen** markiert das Projekt als abgeschlossen, **Wieder öffnen** hebt das auf. **Projekt löschen** löscht
  nur das Projekt und seine Fotos; die Drucke bleiben.

## 11. Modelle

![Modelle](bilder/17-modelle.png)

Dein Katalog: alle eigenen Druckmodelle an einem Ort, dazu die Modelle aus dem Verlauf. Jede Kachel zeigt das Bild,
bei geslicten Dateien auch die Druckzeit und ob das Filament reicht.

**Hinzufügen:** Ordner oder Dateien ins Fenster ziehen, oder **Hinzufügen …** › **Ordner …** bzw. **Einzelne Dateien
…**. FilMaNH liest 3MF, STL, STEP und OBJ.

- Die Dateien bleiben, wo sie sind. FilMaNH liest sie nur und verschiebt oder löscht dort nichts.
- **Unterordner als Sammlungen übernehmen** macht aus jedem Unterordner eine Sammlung.
- **Neue Dateien im Ordner von selbst aufnehmen**: FilMaNH sieht beim Start und alle zehn Minuten nach. Sofort geht es
  unten bei **Ordner** im Menü **…** mit **Jetzt durchsuchen**; **Aus dem Katalog nehmen** entfernt dort nur den
  Eintrag, nicht die Dateien.
- Dateien, die nur in der Cloud liegen (z.B. iCloud, OneDrive), stehen im Katalog, werden aber nicht heruntergeladen.
  Bild und Angaben kommen, sobald sie auf dem Rechner sind.

**Finden und ordnen:** Oben stehen die **Sammlungen**. Darunter filterst du nach **Favoriten**, **Will ich drucken**,
**Nie gedruckt** und **Filament reicht**, dazu nach Schlagwort und Drucker. Rechtsklick auf ein Modell: einplanen,
merken, in eine Sammlung legen, **Mehrere auswählen** oder **Ausblenden**.

![Modell](bilder/18-modell.png)

Links stehen Bild, Schlagworte, Sammlungen, Notiz und Herkunft (z.B. der Link zur Seite, von der das Modell stammt),
rechts Drucke, Kosten und Dauer.

- **Drucken**: jede geslicte Datei mit Druckzeit, Gewicht, ungefähren Kosten und ob das Filament reicht. **Einplanen
  …** setzt sie in den [Druckplan](#8-druckplan), **Im Slicer öffnen** öffnet sie. Ohne Slicen gibt es keine Druckzeit
  und keine Kosten.
- **Dateien**: **Datei anhängen …** (oder Dateien ins Fenster ziehen) legt eine Kopie im Datenordner von FilMaNH ab.
  Zuletzt im Slicer geöffnete Dateien schlägt FilMaNH zum **Anhängen** vor. **3D** zeigt bei STL und 3MF das echte
  Modell.
- Menü **…**: **Umbenennen**, **Mit anderem Modell zusammenführen** (z.B. für zwei Versionen) und **Ausblenden**.
  **Abtrennen** an einem Druck löst ihn aus diesem Modell.

An der Station und in den Handy-Apps siehst du den Katalog, markierst Modelle und planst sie ein. Hinzufügen und
Ordnen geht am Rechner.

### Kaputte Modelle reparieren

![Modell reparieren](bilder/18b-reparieren.png)

FilMaNH prüft STL- und 3MF-Dateien, die noch nicht geslict sind, auf Fehler. Stört einer beim Slicen, steht er im
Katalog, z.B. **3 Löcher** oder **unvollständig**, und der Filter **Defekt** zeigt alle davon. Kleinigkeiten, mit denen
Slicer zurechtkommen, stehen nur bei der Datei (**kleine Fehler, druckbar**).

- **Reparieren …** neben der Datei zeigt das Modell vorher und nachher. Ziehen dreht beide, das Mausrad zoomt.
- **Speichern** legt eine neue Datei neben das Original, z.B. „Badeente repariert.stl“. Das Original bleibt, wie es ist.
- In 3MF-Projekten bleiben Platten, Bemalung und Einstellungen erhalten. Nur aus Projekten von PrusaSlicer wird eine
  STL.
- Fehlt viel, z.B. die Rückseite bei einem 3D-Scan, schätzt FilMaNH die Fläche und zeigt sie orange. Sieh dir das
  Ergebnis dann genau an.

Repariert wird auf deinem Rechner, hochgeladen wird nichts.

## 12. Auswertung

![Auswertung](bilder/19-auswertung.png)

Filter nach Drucker (bei mehreren) und Zeitraum (**30 Tage**, das laufende Jahr, **Alles**), Brutto oder Netto.
Ausschuss sind nach der ersten Schicht abgebrochene und als Ausschuss markierte Drucke. Von der Speicherkarte
übernommene frühere Drucke zählen nicht.

- **Kennzahlen:** Drucke, Filament, Kosten mit der Änderung zum Vorzeitraum (die 30 Tage davor, dieselbe Zeit im
  Vorjahr bzw. der Vormonat), Ausschuss und **Spülabfall**: beim Farbwechsel gespültes Filament (auch im Spülturm),
  seine Kosten und sein Anteil am Filament. Sind nicht alle Drucke gebucht oder fehlen Preise, steht das unter den
  Kosten.
- **Kosten je Monat:** die letzten 12 Monate. Ein Klick auf einen Monat zeigt seine Tage, und die ganze Seite gilt
  dann für diesen Monat; **Zurück** führt zum vorigen Zeitraum.
- **Filament je Monat:** die Menge in den gedruckten Farben, bei gewähltem Monat je Tag.
- **Wofür das Geld geht:** Material, Spülabfall, Strom und Maschine (Anschaffung der Drucker) als Anteile der Kosten.
- **Je Material**, **Je Drucker**, die teuersten **Modelle** und **Spülabfall je Modell**.

![Farben und Druckzeiten](bilder/19b-auswertung-zeiten.png)

- **Farben:** die meistgedruckten Farben, je mehr Gramm, desto breiter; beim Darüberfahren Filament und Menge.
- **Wann gedruckt wird:** Druckstunden nach Wochentag und Uhrzeit (je kräftiger, desto mehr) und die **Auslastung**
  je Drucker: Druckstunden im Verhältnis zu den Stunden des Zeitraums.
- **Abbruchgründe:** die häufigsten Meldungen abgebrochener Drucke.

![Feuchte und Schätzung](bilder/19c-auswertung-feuchte.png)

- **Feuchte und Fehldrucke:** Anteil der Fehldrucke nach der Feuchte im AMS beim Druckstart und danach, ob alle
  Spulen des Drucks in den 7 Tagen davor getrocknet wurden. Erst ab 20 Drucken mit Messwert, jede Zeile ab 5 Drucken.
  Drucke von der externen Spule haben keinen Messwert. Abschaltbar unter Einstellungen › Erfassung.
- **Schätzung und Wirklichkeit:** wie viel länger oder kürzer normal beendete Drucke dauerten als vom Slicer
  vorhergesagt (Median, ab 3 Drucken je Drucker), und um wie viel gewogene Spulen vom Gewicht laut Slicer abweichen
  (je Filament, aus allen Wiegungen).
- **Je Monat** bzw. **Je Tag:** die Zahlen hinter dem Diagramm.
- **Lager:** der aktuelle Bestand, unabhängig vom Zeitraum: Wert der Restmengen, Spulen ohne Verbrauch seit über
  6 Monaten und Spulen, die seit über 60 Tagen offen und seitdem nicht getrocknet sind.

## 13. Einkauf

![Einkauf](bilder/20-einkauf.png)

Für ein Filament einen **Mindestbestand** in Spulen festlegen (unter Spule › Bearbeiten oder hier unter **Fast leer,
ohne Mindestbestand**). Fällt der Bestand darunter, steht es unter **Nachkaufen**, mit Händler und letztem Preis;
fast leere Spulen zählen dabei nicht mit. **Gekauft** legt die neue Spule mit den Daten des letzten Kaufs an.
**Liste kopieren** kopiert die Einkaufsliste. Sterne zeigen deine Bewertung des Filaments.

**Bald leer** zeigt Filamente, die nach dem Verbrauch der letzten 90 Tage in weniger als 4 Wochen aufgebraucht sind,
auch ohne Mindestbestand. Bei jedem Filament steht, wie lange der Bestand noch ungefähr reicht.

**Fast leer, ohne Mindestbestand** listet fast leere Spulen, deren Filament keinen Mindestbestand hat; dort lässt er
sich gleich eintragen.

## 14. Verkauf

Kunden, Artikel und Aufträge, dazu Angebote, Auftragsbestätigungen, Lieferscheine, Proformarechnungen, Rechnungen und
Rechnungskorrekturen mit eigenem Briefkopf, für Firmen in Deutschland und Österreich. Jede Rechnung ist zugleich eine
E-Rechnung (ZUGFeRD, Profil EN 16931): ein PDF/A mit eingebetteten Rechnungsdaten, das Menschen lesen und
Buchhaltungsprogramme einlesen. Dazu Zahlungen und Kontoauszüge, Mahnungen, Ausgaben, Umsatz, die Meldungen zur
Umsatzsteuer und das Archiv für die Betriebsprüfung. FilMaNH erstellt die Belege und bereitet die Zahlen auf;
Buchführung und Steuererklärung bleiben bei dir oder deinem Steuerbüro.

**Verkauf** erscheint in der Seitenleiste, sobald unter Einstellungen › **Firma** ein Name eingetragen ist. Ist die
Station das Hauptgerät, liegen Kunden, Aufträge und Belege dort; der Rechner zeigt und bearbeitet sie wie gewohnt.
Rechnungen ansehen, Zahlungen eintragen, Aufträge und Kunden ansehen und Wiedervorlagen erledigen geht auch in den
Handy-Apps ([iPhone](iphone.md), [Android](android.md)) und an der [Station](station.md).

### Firma

![Firma](bilder/32-einst-firma.png)

Einstellungen › **Firma:** Name, **Inhaber oder Geschäftsführung**, Anschrift (Deutschland oder Österreich),
**Handelsregister** und **Kontakt**. Unter **Steuer** **Kleinunternehmer** oder **Mit Umsatzsteuer**, dazu
**Steuernummer** und **USt-IdNr.** (Österreich: **UID-Nummer**). **Bank** mit IBAN und BIC steht auf jeder Rechnung,
daneben ein GiroCode, den Banking-Apps einlesen. **PayPal** (E-Mail-Adresse oder paypal.me-Link) nennen Rechnungen und
Mahnungen als weiteren Zahlungsweg, ohne Konto als einzigen.

Mit Umsatzsteuer stehen unter **Steuer** außerdem die Angaben für Voranmeldung und Meldungen:

- **Versteuerung:** **Soll** (nach vereinbarten Entgelten) oder **Ist** (nach Zahlungseingang, § 20 UStG).
- **Voranmeldung:** **monatlich**, **vierteljährlich** oder **keine, nur jährlich**.
- **Dauerfristverlängerung** (nur Deutschland): Die Voranmeldung ist einen Monat später fällig. Bei monatlicher
  Voranmeldung dazu die festgesetzte **Sondervorauszahlung**; sie wird in der Voranmeldung für Dezember abgezogen
  (Kz 39).
- **Zusammenfassende Meldung** (nur Deutschland, mit eigener USt-IdNr.): **monatlich** oder **vierteljährlich**. In
  Österreich folgt sie dem Zeitraum der Voranmeldung.
- **Fernverkauf in der EU:** Neue Belege an Kunden ohne USt-IdNr. in anderen EU-Ländern bekommen den Steuerfall
  **Fernverkauf EU, Steuer des Bestimmungslands** mit den Steuersätzen dieses Landes; gemeldet wird über den
  One-Stop-Shop (OSS).

Passt eine Angabe nicht mehr zum Umsatz, etwa **Ist** bei mehr als 800.000 € Umsatz im Vorjahr (Österreich
110.000 €), steht ein Hinweis unter **Steuer** › **Fristen**. Die **EORI-Nummer** (für Ausfuhren) übernimmt jeder
Beleg, dem du **Versand und Zoll** hinzufügst.

Unter **Zahlung** neben Bank und PayPal:

- **Gläubiger-ID:** für SEPA-Lastschriften; FilMaNH prüft die Prüfziffer. Dazu **Vorlauf der Lastschrift** (2 bis 30
  Tage, Vorgabe 14): So viele Tage später setzt eine neue Rechnung mit Lastschrift den Tag der Belastung an. Die
  Rechnung ist zugleich die Vorabankündigung.
- **Weitere Konten:** **Konto hinzufügen** mit Name und **IBAN (optional)**, z.B. ein Tagesgeldkonto. Neben
  **Bankkonto**, PayPal und **Kasse** stehen sie zur Wahl, wenn du eine Zahlung einträgst oder einen Kontoauszug
  einliest; Zahlungen aus einem Kontoauszug mit ihrer IBAN zählen zu diesem Konto.

Weiter unten:

- **Briefkopf:** **Logo** (PNG, JPG oder SVG) und **Farbe** für Name, Titel und Linien; **Schwarz** setzt sie zurück.
- **Gestaltung:** **Briefbogen gestalten …** öffnet den Editor ([Briefbogen](#briefbogen)).
- **Texte:** **Textvorlagen** › **Bearbeiten …** öffnet die [Textvorlagen](#textvorlagen); darunter steht, wie viele
  eigene es gibt.
- **Nummern:** je Belegart, für Aufträge und für Eingangsrechnungen die nächste Nummer; **Ändern …** legt den Aufbau
  fest: eine Vorlage wie RE-2026-0001 oder RE-2612-001 oder eigener Text mit **Jahr**, **Jahr, zweistellig**,
  **Monat** und **Laufende Nummer**, dazu **Stellen**, **Beginnt neu** (**Jedes Jahr**, **Jeden Monat** oder **Nie**)
  und **Nächste Nummer**. Wer vorher mit einem anderen Programm geschrieben hat, trägt dort die nächste freie Nummer
  ein. Unter **Änderungen** steht, wann Aufbau oder nächste Nummer geändert wurden – der Nachweis für einen Sprung in
  den Nummern.
- **Vorgaben:** **Sprache der Belege**, **Zahlungsziel**, **Skonto** für neue Rechnungen (Satz und Frist in Tagen),
  wie lange **Angebote gültig** sind, **Mahnfrist** und **Mahngebühr** (ab der 2. Mahnung).
- **Bruttopreise für Privatkunden:** Neue Belege an Privatkunden beginnen mit Preisen inklusive Umsatzsteuer.
- **Verzugshinweis für Privatkunden** (nur Deutschland): Rechnungen an Privatkunden tragen den Hinweis nach § 286
  Abs. 3 BGB. Damit sind auch Privatkunden 30 Tage nach Fälligkeit ohne Mahnung im Verzug.

Rechts steht eine Beispielrechnung mit den aktuellen Angaben.

### E-Mail

Unter **Einstellungen › E-Mail** richtest du das Postfach ein, über das FilMaNH Belege, Mahnungen und Mails an Kunden
verschickt. Ohne Postfach öffnet FilMaNH dafür dein Mailprogramm.

- **E-Mail-Adresse** und **Passwort** eintragen; den **Mailserver** findet FilMaNH bei den meisten Anbietern selbst,
  mit **Ändern …** trägst du ihn von Hand ein. Einige Anbieter verlangen ein eigenes Passwort für Mailprogramme
  (App-Passwort), etwa Gmail, iCloud und Yahoo. Adressen von Outlook.com und Hotmail gehen nicht: Microsoft nimmt dort
  kein Passwort mehr an.
- **Absendername** steht beim Empfänger vor der Adresse.
- **Kopie in „Gesendet“ ablegen** legt jede Mail auch im Postfach ab. Mails abgerufen werden nie.
- **Testmail senden** schickt eine Mail an die eigene Adresse.
- **Absender je Zweck:** eigene Adressen für **Kontakt**, **Angebote und Aufträge**, **Rechnungen** und **Mahnungen**.
  Eine Adresse im Feld geht über dasselbe Postfach (der Anbieter muss sie erlauben), **…** daneben richtet ein eigenes
  Postfach ein. Leer gilt das Postfach oben.

Vor dem Senden zeigt ein Fenster **Von**, **An**, **Betreff**, Text und Anhänge. Alles lässt sich ändern, **Kopie**
fügt weitere Empfänger hinzu, **Datei anhängen …** weitere Dateien. Erst **Senden** verschickt die Mail; **Im
Mailprogramm öffnen** gibt sie stattdessen dorthin.

Das Passwort liegt im Schlüsselbund des Rechners. Ist eine Station Hauptgerät, sendet sie die Mails, und das Passwort
liegt verschlüsselt auf ihr.

### Briefbogen

![Briefbogen](bilder/33-briefbogen.png)

**Briefbogen gestalten …** zeigt die Seite so, wie sie gedruckt wird, mit Beispielpositionen und deinen Firmendaten.
Jede Änderung wird sofort gespeichert und gilt für neue Belege; ausgestellte Belege behalten ihr Aussehen.

- **Seite 1** und **Folgeseiten** wechseln die Seite. Das Menü daneben zeigt das Beispiel als andere Belegart oder in
  einer anderen **Sprache des Belegs**.
- **Einfügen:** **Text**, **Bild …** (PNG, JPG, WebP oder SVG), **Linie**, **Fläche**, **Fußzeile** und **Logo** (die
  letzten beiden, solange sie fehlen).
- Ziehen verschiebt, die Griffe am Rahmen ändern die Größe. Kanten und Mitten rasten an Rändern, Seitenmitte,
  Anschriftfeld und anderen Elementen ein; mit gedrückter ⌘-Taste (Windows: Strg) frei, mit ⇧ nur waagrecht oder
  senkrecht. Pfeiltasten schieben um 0,5 mm, mit ⇧ um 5 mm. **Raster** blendet ein 5-mm-Raster ein und rundet auf ganze
  Millimeter.
- Doppelklick auf einen Text oder Enter bearbeitet ihn direkt auf der Seite, Esc beendet.
- **Feld einfügen** setzt Angaben aus den Firmendaten ein, z.B. Telefon oder IBAN; sie folgen jeder Änderung dort. Ein
  Klick auf das Feld: **Mit Bezeichnung „Tel.“** oder **Entfernen**. Eine Zeile, deren Felder alle leer sind, entfällt.
- **Ebenen** (links): Was oben steht, liegt vorn; Ziehen ändert die Reihenfolge. Elemente unter **Beleginhalt** liegen
  hinter Text und Positionen. Das Auge blendet aus, das Schloss sperrt.
- **Anschriftfeld**, **Infoblock** und **Text und Positionen** stehen fest nach DIN 5008, damit der Fensterumschlag
  passt. Ein Element, das im Anschriftfeld liegt oder Infoblock oder Text verdeckt, ist rot umrandet.
- Rechts stehen die Einstellungen des gewählten Elements: Schrift, Größe, Farbe, Ausrichtung, Lage in Millimetern und
  **Erscheint auf**. Ohne Auswahl: **Anschriftfeld** (**Form A** oder **Form B**), **Falz- und Lochmarken**, Ränder,
  **Briefpapier**, Schrift und **Akzentfarbe** des Belegs, Aussehen der Positionen.
- **Vorlage:** **Klassisch**, **Modern**, **Kompakt** oder **Leer** als Ausgangspunkt; Akzentfarbe, Briefpapier und
  geladene Schriften bleiben.
- ⌘Z und ⇧⌘Z (Windows: Strg+Z, Strg+Y) nehmen zurück und wiederholen, ⌘D dupliziert, ⌫ bzw. Entf löscht; ⌘+, ⌘− und
  ⌘0 oder ⌘ mit dem Mausrad zoomen.

**Schriften:** Inter, Source Sans 3, Source Serif 4, IBM Plex Sans, IBM Plex Serif und Lora sind dabei. **Auf diesem
Rechner** listet die installierten Schriften, die sich einbetten lassen; die gewählte übernimmt FilMaNH, damit jedes
PDF gleich aussieht. **Schrift laden …** übernimmt TTF- oder OTF-Dateien, auch mehrere Schnitte auf einmal.

**Briefpapier:** Unter **Briefpapier** › **Seite 1** das PDF der Druckerei oder ein Bild in A4 wählen. Seite 2 des PDFs
gilt für die Folgeseiten, sonst **Wie Seite 1** oder ein eigenes. PDFs übernimmt FilMaNH als Bild mit 300 dpi, damit
die E-Rechnung gültig bleibt.

**Logo:** **Ersetzen …** beim Logo ändert es auch in den Firmendaten. Ein SVG bleibt Vektorgrafik. Ohne Logo steht der
Firmenname an seiner Stelle.

### Textvorlagen

![Textvorlagen](bilder/40-textvorlagen.png)

Einstellungen › **Firma** › **Textvorlagen** › **Bearbeiten …**: eigene Texte für **Einleitung** und **Schluss** der
Belege und für **Betreff** und **Text** der E-Mail. Links stehen die Zwecke: jede Belegart, bei Rechnungen auch
Anzahlungs-, Teil- und Schlussrechnung, die vier Mahnstufen von **Zahlungserinnerung** bis **Letzte Mahnung** sowie
**Offene Posten** und **Kontoauszug** (siehe [Kundenakte](#kundenakte)). Unter jedem Zweck stehen die eigenen Vorlagen
und **Eingebaut**, die Texte, die FilMaNH mitbringt. Das Menü oben wählt die Sprache.

- **+** (**Neue Vorlage**) und **Als eigene Vorlage anlegen** beginnen mit den eingebauten Texten des Zwecks;
  **Duplizieren** kopiert eine eigene.
- **Name**, **Gilt für** (der Zweck) und **Sprache**.
- **Vorgabe für neue Belege:** höchstens eine je Zweck und Sprache; eine neue Vorgabe löst die bisherige ab. Ohne
  eigene Vorgabe gilt **Eingebaut**.
- **Beleg:** **Einleitung** und **Schluss**.
- **E-Mail:** **Betreff** und **Text**. Leer bleiben die eingebauten, deren Text mit der Briefanrede des Kunden
  beginnt.
- **Sichern** (bei neuen **Anlegen**), **Verwerfen** und **Löschen …**.

Rechts die **Vorschau** mit den Werten des jüngsten passenden Belegs, dessen Nummer darüber steht; gibt es keinen, mit
Beispielwerten.

Neue Belege beginnen mit Einleitung und Schluss der Vorgabe ihres Zwecks in der Sprache des Belegs. Im Beleg und unter
**Mahnen …** wählt das Menü neben **Texte** eine andere Vorlage, sobald es für Zweck und Sprache eigene gibt;
**Vorgabe** holt die Vorgabe zurück. Die Texte lassen sich danach weiter ändern. **E-Mail** am Beleg nimmt Betreff und
Text der gewählten Vorlage, sonst der Vorgabe. Mahnungen per E-Mail nehmen die unter **Mahnen …** gewählte Vorlage,
sonst die Vorgabe ihrer Stufe; Kontoauszüge die Vorgabe ihrer Art.

**Platzhalter:** **{ }** (**Platzhalter einfügen**) setzt einen Platzhalter an die Schreibmarke des zuletzt benutzten
Felds, in den Textvorlagen ebenso wie im Beleg und unter **Mahnen …**; das Menü zeigt nur, was zum Zweck passt. In der
Vorschau und beim Ausstellen füllt FilMaNH die Platzhalter mit den Werten des Belegs, danach stehen die Werte fest.
Eine **Kopie als Entwurf** bekommt wieder die Platzhalter. Ein Platzhalter ohne Wert bleibt leer, ein unbekannter
steht unverändert da. Groß- und Kleinschreibung zählen nicht, die englischen Namen (`{customer}`, `{due}` …) gehen
ebenso.

- **Kunde:** `{Anrede}` (Briefanrede ohne Komma, z.B. „Sehr geehrte Frau Dr. Muster“), `{Kunde}`, `{Kundennummer}`,
  `{Ansprechpartner}` (nur bei Firmen).
- **Beleg:** `{Nummer}`, `{Datum}`, `{Fällig}` (Rechnungen mit Zahlungsziel; in Mahnungen die Fälligkeit der
  Rechnung), `{Gültig bis}` (Angebote), `{Betreff}`, `{Bestellnummer}` des Kunden, `{Auftrag}` und `{Projekt}` (aus
  **Unsere Auftragsnummer** und **Projekt** unter **Bezüge**), `{Leistungszeitraum}`, `{Monat}`, `{Quartal}` und
  `{Jahr}` der Leistung (ohne Leistungsdatum des Belegdatums), `{Liefertermin}` (Angebot, Auftragsbestätigung,
  Lieferschein).
- **Beträge:** `{Betrag}` (zu zahlen; in Mahnungen der offene Rechnungsbetrag), `{Netto}`, `{Offen}` (bei einer
  ausgestellten Rechnung der offene Rest, in Mahnungen mit Zinsen und Gebühren, im Kontoauszug die Summe),
  `{Skonto}` (Satz), `{Skontobetrag}` (Betrag nach Abzug), `{Skontodatum}`.
- **Druck:** `{Material}`, `{Gewicht}` und `{Druckzeit}` der fertigen Drucke ohne Fehldrucke aus dem Projekt des
  Belegs.
- **Mahnung:** `{Mahnstufe}`, `{Rechnungen}` (Nummern), `{Mahngebühr}` (mit Pauschale), `{Zinsen}`, `{Frist}` und
  `{Mehrere}` (nur bei einer Sammelmahnung gesetzt).
- **Kontoauszug:** `{Zeitraum}`.
- **Firma:** `{Firma}`, `{Absender}` (Inhaber oder Geschäftsführung, sonst der Firmenname).

Auf dem Beleg steht die Briefanrede ohnehin über der Einleitung; `{Anrede}` ist für den E-Mail-Text gedacht.

**Bedingter Text:** `{wenn Skonto}…{sonst}…{/wenn}` zeigt den ersten Teil, wenn der Platzhalter einen Wert hat, sonst
den Teil nach `{sonst}`; der darf fehlen. `{wenn nicht Bestellnummer}` kehrt die Bedingung um, Bedingungen lassen sich
verschachteln. Fällt ein Absatz weg, bleibt keine doppelte Leerzeile. Beispiel: `{wenn Skonto}Bei Zahlung bis
{Skontodatum} ziehen Sie {Skonto} ab.{sonst}Zahlbar bis {Fällig} ohne Abzug.{/wenn}`. Eine eigene Mahnvorlage gilt für
einzelne Mahnungen und Sammelmahnungen; `{wenn Mehrere}` unterscheidet sie.

### Kunden

![Kunden](bilder/34-kunden.png)

**Kunden** listet Firmen und Privatkunden mit Nummer, Ort, **Letzter Beleg**, **Umsatz** und offenem Betrag, rot bei
überfälligen Rechnungen; **Firmen**, **Privat** und **Archiv** grenzen ein, ebenso die Schlagworte daneben (ein
zweiter Klick hebt den Filter auf). Rechtsklick auf ein Schlagwort: **Bearbeiten …** ändert Name und Farbe,
**Löschen …** entfernt es – beides bei allen Kunden und Aufträgen. Ein Klick auf eine Spaltenüberschrift sortiert, ein zweiter kehrt die Reihenfolge
um. Das Suchfeld (⌘F bzw. Strg+F) findet Kunden über alle Angaben, auch Kundennummer, E-Mail, USt-IdNr.,
Ansprechpartner und Schlagworte; Pfeiltasten wählen, Enter öffnet zum Bearbeiten. Oben steht, wie viele Kunden offene
Rechnungen haben und wie viele Wiedervorlagen fällig sind.

**+** (⌘N bzw. Strg+N) legt einen Kunden an, ein Doppelklick bearbeitet ihn. Die Angaben sind auf Reiter verteilt:

![Kunde bearbeiten](bilder/41-kunde-bearbeiten.png)

- **Kunde:** **Firma oder Behörde** mit **Name** oder **Privat** mit **Anrede** (**Frau**, **Herr** oder **ohne**),
  **Titel**, **Vorname** und **Nachname**; dazu Anschrift, **E-Mail**, **Telefon**, **Mobil**, **Website**, bei Firmen
  die **USt-IdNr.** und für deutsche Behörden die **Leitweg-ID**. **Schlagworte:** Enter übernimmt eines, bekannte
  werden vorgeschlagen, die Farbe vergibt FilMaNH. Die **Kundennummer** vergibt FilMaNH, wenn sie leer bleibt.
- **Ansprechpartner** (nur Firmen): beliebig viele mit Anrede, Titel, Vor- und Nachname, **Funktion oder Abteilung**,
  E-Mail, Telefon und Mobil. Der **Hauptkontakt** steht in neuen Belegen unter dem Firmennamen, in der Briefanrede und
  in der E-Rechnung; im Beleg wählt das Feld **Ansprechpartner** einen anderen.
- **Lieferanschriften:** abweichende Anschriften mit **Bezeichnung** (z.B. Lager) und **Empfänger**. Die mit
  **Vorgabe für neue Belege** kommt von selbst in neue Belege (außer Rechnungskorrekturen) und steht dort als
  „Lieferanschrift“; im Beleg wählt **Lieferanschrift** eine andere.
- **Konditionen:** gelten für neue Belege an diesen Kunden (Liste unten).
- **Notiz:** nur für dich.

Unter **Konditionen**:

- **Sprache der Belege** und **Zahlungsziel:** **wie Firma** bzw. leer gilt die Vorgabe aus Einstellungen › **Firma**.
- **Skonto:** **wie Firma**, **kein Skonto** oder **eigenes** mit **Satz** und **Frist**. Nur für Rechnungen und nur,
  wenn die Frist ins Zahlungsziel passt.
- **Rabatt** in Prozent auf den ganzen Beleg, außer auf Lieferscheinen.
- **Preise:** **wie Firma**, **netto** oder **brutto**.
- **Steuerfall:** **automatisch** (nach Land und USt-IdNr.) oder immer derselbe, z.B. Steuerschuldnerschaft des
  Leistungsempfängers.
- **Zahlungsart:** **Überweisung** oder **Lastschrift**. Mit Lastschrift trägt eine neue Rechnung das aktive
  SEPA-Mandat des Kunden ein (siehe [Kundenakte](#kundenakte)), ohne Skonto. Dafür braucht es die **Gläubiger-ID** in
  den Firmendaten; fehlt sie, steht ein Hinweis darunter.
- **Versand:** **E-Mail mit XRechnung** legt beim Senden per E-Mail die XRechnung bei. Im ausgestellten, noch nicht
  versendeten Beleg ist der passende Knopf hervorgehoben: **E-Mail** bei **E-Mail** und **E-Mail mit XRechnung**, **PDF**
  bei **Post**; bei Post bietet FilMaNH nach dem Sichern des PDF **Als versendet markieren** an.
- **Rechnungs-E-Mail** und **Kopie an** (mehrere mit Komma): Rechnungen, Rechnungskorrekturen, Mahnungen und
  Kontoauszüge gehen an diese Adresse statt an die allgemeine, in Kopie an die weiteren. Andere Belege gehen an den
  Ansprechpartner des Belegs, wenn er eine E-Mail-Adresse hat.
- **Briefanrede:** Leer bildet FilMaNH sie in der Sprache des Belegs aus Anrede, Titel und Nachname des Privatkunden
  bzw. des Hauptkontakts, z.B. „Sehr geehrte Frau Dr. Muster,“; ohne Anrede „Guten Tag Erika Muster,“, bei Firmen ohne
  Ansprechpartner „Sehr geehrte Damen und Herren,“. Das Feld zeigt sie grau. Sie steht über der Einleitung jedes
  Belegs und am Anfang der eingebauten E-Mail-Texte.
- **Mahnsperre** mit **Grund** und auf Wunsch **Bis**: Solange sie gilt, lassen sich Rechnungen des Kunden nicht
  mahnen; unter **Zahlungen** › **Mahnlauf** sind sie mit **Mahnsperre** markiert und nicht wählbar.

E-Mail-Adressen, USt-IdNr., PLZ und Leitweg-ID prüft FilMaNH beim Verlassen des Felds; gibt es schon einen Kunden mit
gleichem Namen, gleicher E-Mail oder USt-IdNr., steht ein Hinweis darunter.

**Prüfen** neben der USt-IdNr. fragt die EU (VIES), ob die Nummer gültig ist – nur auf Klick, dabei gehen die Nummer
und, wenn eingetragen, die eigene USt-IdNr. an die EU. Das Ergebnis steht mit Datum beim Kunden; der Tooltip zeigt
Name und Anschrift laut Register und, mit eigener USt-IdNr., die **Bestätigungsnummer** als Nachweis. Ändert sich die
Nummer, gilt die Prüfung nicht mehr.

**Importieren und exportieren** (…) oben: **Importieren …** liest Kunden aus einer CSV-Datei (etwa aus Lexware Office,
sevdesk oder Excel) oder einer vCard aus dem Adressbuch. Trennzeichen und Zeichensatz erkennt FilMaNH, die Spalten
ordnet es nach ihren Überschriften zu, auch Anrede, Titel, Vor- und Nachname (bei Firmen als Hauptkontakt),
Rechnungs-E-Mail, Mobil, Website, Zahlungsziel und Schlagworte; unter **Spalten** lässt sich das ändern. Die
**Vorschau** zeigt, was übernommen wird, und markiert Kunden, die **schon vorhanden** sind (gleicher Name, gleiche
E-Mail oder USt-IdNr.) – sie bleiben weg, außer man nimmt sie ausdrücklich mit. **Als CSV exportieren …** und **Als
vCard exportieren …** sichern die gezeigten Kunden mit denselben Angaben; die vCard trägt Kundennummer, USt-IdNr.,
Leitweg-ID und Rechnungs-E-Mail als eigene Felder.

Rechts steht die [Kundenakte](#kundenakte) mit **Angebot** und **Rechnung** für diesen Kunden. **Mehr** (…) daneben
und der Rechtsklick auf einen Kunden bieten **Bearbeiten …**, **E-Mail schreiben**, **Kontoauszug …**, bei offenen
Rechnungen **Forderungsaufstellung …**, **Zusammenführen …**, **Archivieren** bzw. **Aus dem Archiv holen**,
**Datenauskunft exportieren …** und je nach Stand **Sperren (Datenschutz) …**, **Anonymisieren …** oder **Löschen …**;
der Rechtsklick außerdem **Neues Angebot** und **Neue Rechnung**. **Zusammenführen …** räumt doppelt angelegte Kunden
auf: Belege, Aufträge, Projekte, Aktivitäten, SEPA-Mandate und bekannte Konten wechseln zum gewählten Kunden, fehlende Angaben, Ansprechpartner,
Lieferanschriften und Schlagworte werden dort ergänzt, der doppelte wird gelöscht. Kunden mit Belegen lassen sich nur
archivieren oder zusammenführen, nicht löschen.

Im Projekt schlägt das Feld **Kunde** die Kunden vor. **Angebot** und **Rechnung** oben im Projekt legen einen Entwurf
mit dem Verkaufspreis des Projekts an; unter **Belege** stehen alle Belege des Projekts.

### Kundenakte

![Kundenakte](bilder/39-kundenakte.png)

Rechts neben der Kundenliste steht die Akte des gewählten Kunden. Oben die Schlagworte und, wenn gesetzt,
**Mahnsperre** (der Tooltip nennt den Grund) oder **Gesperrt bis …**. Darunter die Kennzahlen aus Belegen in der
Währung der Einstellungen:

- **Umsatz** im laufenden Jahr und **Umsatz gesamt:** netto aus Rechnungen abzüglich Rechnungskorrekturen.
- **Offen** und **Überfällig** (rot).
- **Ø Zahlungsdauer:** Tage vom Rechnungsdatum bis zur letzten Zahlung, im Schnitt über die bezahlten Rechnungen.
- **Letzte Zahlung** und, nach einer Überzahlung, **Guthaben**.

Es folgen die Angaben mit **Rechnungs-E-Mail**, dem Ergebnis der letzten Prüfung der USt-IdNr. und **Konditionen**;
E-Mail-Adressen und Telefonnummern lassen sich anklicken. Dann **Ansprechpartner** mit **Hauptkontakt**,
**Lieferanschriften** mit **Vorgabe**, **SEPA-Mandate**, **Bekannte Konten**, **Aktivitäten**, **Aufträge**,
**Belege** mit Entwürfen und Stand, **Zahlungen** (die letzten fünf, **Alle … anzeigen** zeigt alle) und das
**Änderungsprotokoll**. Ein Klick auf einen Auftrag, Beleg oder eine Zahlung öffnet sie.

- **SEPA-Mandate:** erscheinen mit Zahlungsart Lastschrift. **+** (**SEPA-Mandat hinzufügen**): **Mandatsreferenz**
  (vorgeschlagen aus Kundennummer und laufender Nummer, z.B. K-1001-01; bis 35 Zeichen ohne Leerzeichen, eindeutig),
  **Unterschrieben am**, **Kontoinhaber**, **IBAN**, **BIC**, **Basislastschrift** oder **Firmenlastschrift** und
  **Wiederkehrend** (aus: einmalig). Stand: **aktiv**, **verbraucht** (ein einmaliges nach seiner Lastschrift),
  **verfallen** (36 Monate ohne Lastschrift) oder **widerrufen**. Neue Rechnungen nehmen das neueste aktive Mandat;
  mit einem Mandat, das nicht mehr aktiv ist, lässt sich keine Rechnung ausstellen. Ein unbenutztes Mandat lässt sich
  mit **Bearbeiten …** ändern oder **Löschen**, ein benutztes nur **Widerrufen**; für neue Angaben legst du ein neues
  an.
- **Bekannte Konten:** IBANs, von denen der Kunde gezahlt hat. FilMaNH merkt sie sich beim Zuordnen eines
  Kontoauszugs und erkennt den Kunden daran wieder; **Vergessen** entfernt eine.
- **Aktivitäten:** **+** (**Aktivität erfassen**) hält eine **Notiz**, einen **Anruf**, eine **E-Mail**, ein
  **Treffen** oder eine **Wiedervorlage** mit Datum und Text fest. Eine Wiedervorlage hat dazu den Tag, an dem sie
  fällig ist, und ein Kästchen zum Abhaken; fällige stehen rot. Ein Klick auf den Text ändert einen Eintrag, ×
  löscht ihn. Fällige Wiedervorlagen aller
  Kunden stehen außerdem in der Übersicht unter **Zu erledigen** (die ersten drei; **Anzeigen** öffnet den Kunden),
  oben in **Kunden** und unter **Umsatz** › **Kennzahlen**.
- **Änderungsprotokoll:** klappt auf und zeigt, wann welches Feld von welchem auf welchen Wert geändert wurde, dazu
  Anlegen, Archivieren, Zusammenführen, Mandate und Sperren. Es lässt sich nicht ändern.

**Kontoauszug …** (unter **Mehr** oder im Rechtsklick) stellt die Rechnungen eines Kunden mit deinem Briefbogen und in
seiner Sprache zusammen, links die Auswahl, rechts das PDF:

- **Offene Posten:** alle offenen Rechnungen bis heute mit Fälligkeit, Betrag und offenem Rest, überfällige mit der
  Zahl der Tage; Guthaben aus Überzahlungen werden abgezogen. Darunter die Summe, bei Euro und eingetragener IBAN mit
  GiroCode.
- **Zeitraum** mit **Von** und **Bis** (vorgegeben 1. Januar bis heute): Rechnungen, Korrekturen, Zahlungen und
  Ausgleiche mit Soll, Haben und Saldo, beginnend mit dem Saldo am ersten Tag.

**Als PDF sichern …** oder **Per E-Mail senden**: eine neue Mail an die Rechnungs-E-Mail mit Kopie und dem PDF im
Anhang. Einleitung, Schluss und E-Mail kommen aus den [Textvorlagen](#textvorlagen) **Offene Posten** bzw.
**Kontoauszug**. Belege in anderer Währung als der aus den Einstellungen sind nicht dabei.

**Datenschutz:**

- **Datenauskunft exportieren …** (Art. 15 DSGVO): eine ZIP-Datei mit `Stammdaten.json` (Stammdaten mit
  Ansprechpartnern und Lieferanschriften, Mandate, Aktivitäten, Änderungsprotokoll), `Stammdaten.csv`, allen
  ausgestellten Belegen und Mahnungen als PDF und `Auskunft.txt` mit Verantwortlichem, Zwecken, Rechtsgrundlagen,
  Empfängern, Speicherdauer und Rechten. Für Kunden mit anderer Sprache als Deutsch ist der Text englisch.
- **Sperren (Datenschutz) …** (Art. 18 DSGVO, § 35 Abs. 3 BDSG): für Kunden, deren Belege noch aufzubewahren sind.
  Telefon, Mobil, E-Mail-Adressen, Website, Notiz, Briefanrede, Ansprechpartner, Lieferanschriften, Schlagworte,
  Mahnsperre und Aktivitäten werden sofort gelöscht. Name, Anschrift und Belege bleiben bis zum Ende der längsten
  Aufbewahrungsfrist; so lange steht der Kunde gesperrt im **Archiv**, nur lesbar und in keiner Auswahl. **Sperre
  aufheben** hebt das auf; Gelöschtes bleibt gelöscht.
- **Anonymisieren …:** erst, wenn alle Aufbewahrungsfristen abgelaufen sind. Löscht endgültig alle Belege des Kunden
  mit Zahlungen, Mahnungen und Dateien, seine Aktivitäten, Mandate und das Änderungsprotokoll; vom Kunden bleibt nur
  die Kundennummer.
- **Löschen …:** nur für Kunden ohne ausgestellte Belege; Entwürfe bleiben ohne Kunden erhalten.

Die Fristen sind dieselben wie bei **Aufbewahren bis** im Beleg: in Deutschland 8 Jahre für Rechnungen und
Korrekturen, 6 Jahre für Angebote, Auftragsbestätigungen und Proformarechnungen, in Österreich 7 Jahre, jeweils ab
Ende des Jahres.

### Artikel

![Artikel](bilder/42-artikel.png)

**Artikel** in der Seitenleiste führt Waren und Leistungen, die immer wieder auf Belegen stehen, mit **Nummer**,
**Kategorie**, **Preis** je Einheit, **Marge** und wie oft sie in Belegen stehen (**Verwendet**, der Tooltip nennt das
Datum der letzten Verwendung); Artikel mit Staffelpreisen tragen **Staffel**, solche aus einem Projekt **Projekt**.
**Aktiv** und **Archiv** wechseln die Liste, die Kategorien daneben grenzen ein; oben steht die Zahl der Artikel und
der Preis-Checks. Spalten sortieren wie bei den Kunden. Das Suchfeld (⌘F bzw. Strg+F)
findet Artikel auch über Beschreibung, EAN/GTIN, Warennummer, Lagerplatz und Notiz; Pfeiltasten wählen, Enter oder
Doppelklick öffnet die Seite des Artikels.

**+** (⌘N bzw. Strg+N) legt einen Artikel an:

- **Name**, **Artikelnummer**, **Kategorie** (schlägt vorhandene vor) und **Beschreibung**. Bleibt die Nummer leer,
  vergibt FilMaNH die nächste freie (höchste vorhandene plus eins, anfangs A-1001); jede Nummer gibt es nur einmal.
- **Preis** mit **netto** oder **brutto**, **Einheit** und **Umsatzsteuer**.
- **Staffelpreise:** **Staffel hinzufügen** legt fest, ab welcher Menge ein anderer Preis je Einheit gilt, in
  derselben Preisangabe wie **Preis**. Es gilt die größte erreichte Staffel.
- **Kosten je Einheit (netto):** daraus die **Marge** vom Nettopreis.
- **EAN/GTIN** (FilMaNH prüft die Prüfziffer), **Warennummer** (Zolltarifnummer, nur Ziffern, z.B. 3926 90 97) und
  **Ursprungsland** für E-Rechnung, Proformarechnung und Zoll.
- **Notiz:** nur für dich, nicht auf Belegen.

**Preis-Check:** Liegt der Preis oder ein Staffelpreis unter den Kosten, steht **unter Kosten** an der Marge, in der
Liste ist sie rot. Deckt er die Kosten plus den **Aufschlag** aus Einstellungen › Kosten nicht, steht **Preis-Check**
daneben, in der Liste ist die Marge orange.

Der Rechtsklick auf einen Artikel bietet **Bearbeiten …**, **Duplizieren …** (Kopie mit neuer Nummer), **Etikett …**,
**Projekt öffnen** (bei Artikeln aus einem Projekt), **Archivieren** bzw. **Aus dem Archiv holen** und **Löschen …**.
Löschen lassen sich nur Artikel, die in keinem Beleg stehen; die übrigen archiviert man. Archivierte Artikel schlägt
FilMaNH nicht mehr vor.

**Importieren und exportieren** (…) oben: **Importieren …** liest Artikel aus einer CSV-Datei (etwa aus Lexware
Office, sevdesk oder Excel).
Trennzeichen und Zeichensatz erkennt FilMaNH, die Spalten ordnet es nach ihren Überschriften zu; unter **Spalten**
lässt sich das ändern, eine Spalte muss **Name** sein. Einheiten dürfen als Wort dastehen („Stück“, „Std.“, „pcs“),
Steuersätze als „19“ oder „19 %“. Die **Vorschau** zeigt, was übernommen wird. Zeilen ohne Name oder mit unbekannter
Einheit, unbekanntem Steuersatz, ungültigem Preis oder unbekanntem Land bleiben weg, ebenso Artikel, die **schon
vorhanden** sind (gleiche Nummer oder gleicher Name) – außer man nimmt sie ausdrücklich mit, dann mit neuer Nummer.
Staffelpreise stehen in einer Spalte **Staffelpreise** als „Menge: Preis“, mehrere mit „|“ getrennt (z. B.
„10: 11,50 | 50: 10“). **Als CSV exportieren …** sichert die gezeigten Artikel samt Staffelpreisen.

**Aus einem Projekt:** Im Projekt unter **Verkaufspreis** legt **Als Artikel anlegen …** einen Artikel mit dem Namen
des Projekts an. Preis ist der Verkaufspreis netto je **Stück**, Kosten sind die Selbstkosten je Stück ohne Aufschlag
– sofern alle Drucke gebucht sind und alle Spulen einen Preis haben. Danach folgen die Kosten des Artikels dem
Projekt (neue Drucke, Preise, Arbeitszeit). Das Projekt listet seine Artikel mit Preis und
Preis-Check nach dem Aufschlag des Projekts; **Projekt öffnen** im Rechtsklick auf den Artikel führt zurück.

**In Belegen:** Beim Tippen der Bezeichnung einer Position stehen passende Artikel oben (gesucht in Name, Nummer,
EAN/GTIN, Kategorie und Beschreibung), darunter Positionen früherer Belege; ↓ und Enter oder ein Klick übernehmen.
Ein Artikel bringt Bezeichnung, Beschreibung (wenn noch leer), Einheit, Steuersatz, Preis, Artikelnummer, EAN/GTIN,
Warennummer und Ursprungsland mit. Den Preis rechnet FilMaNH auf die Preisangabe des Belegs (netto oder brutto) um;
bei Staffelpreisen folgt er der Menge, solange du ihn nicht von Hand änderst. Für eine Position ohne Artikel legt
**Mehr** (…) neben ihr oder der Rechtsklick mit **Als Artikel anlegen …** einen an, vorbelegt mit ihren Angaben;
danach gehört die Position zu ihm. Die Positionen eines Auftrags schlagen Artikel ebenso vor, dort mit Nettopreisen.

Die Befehlspalette (⌘K bzw. Strg+K) findet Artikel nach Name, Nummer, Kategorie und EAN/GTIN und bietet
**Neuer Artikel**.

#### Bestand und Lagerplatz

![Artikel mit Bestand](bilder/63-artikel-bestand.png)

Wer auf Vorrat druckt, schaltet auf der Seite eines Artikels mit **Bestand führen …** den Bestand ein und gibt an, wie
viele gerade da sind. Artikel ohne Bestand, etwa Leistungen, bleiben, wie sie sind.

- **Entnehmen …**, **Einlagern …** und **Zählen …** ändern den Bestand, auf Wunsch mit **Notiz**. **Zählen …** setzt ihn
  auf die gezählte Menge.
- **Lagerplatz** und **Mindestbestand** öffnen sich mit einem Klick darauf. Der Lagerplatz ist freier Text und schlägt
  vorhandene Plätze vor.
- Der **Verlauf** zeigt jede Bewegung mit dem Bestand danach. **Rückgängig** nimmt eine mit einer Gegenbuchung zurück.
- **Mehr** (…) › **Bestand nicht mehr führen …** beendet es, der Verlauf bleibt.

**Nachdrucken:** **Druckdatei verknüpfen …** wählt ein Modell aus dem [Katalog](#11-modelle) oder aus dem Verlauf, auf
Wunsch nur eine Platte, und die **Menge je Druck**. Ein Artikel kann mehrere Druckdateien haben. **Einplanen …** legt
den Druck in den [Druckplan](#8-druckplan), so oft, dass der Mindestbestand wieder erreicht ist. Liegt ein Artikel
unter dem Mindestbestand, steht er in der Liste unter **Nachdrucken**.

**Von selbst** ändert sich der Bestand so:

- Ein fertiger Druck einer verknüpften Druckdatei lagert die Menge je Druck ein (abschaltbar mit **Fertige Drucke von
  selbst einlagern**). Abgebrochene Drucke und Ausschuss zählen nicht; wird ein Druck später zum Ausschuss, geht seine
  Menge wieder ab.
- Ein ausgestellter Lieferschein nimmt die Artikel heraus, eine Rechnung nur, was noch kein Lieferschein herausgenommen
  hat. Entwürfe ändern nichts, ein Storno bucht zurück.
- Reicht der Bestand nicht, lässt sich der Beleg trotzdem ausstellen; der Bestand steht dann im Minus.

**Etikett …** druckt ein Etikett mit Name und Nummer, auf Wunsch mit **Preis**, **Lagerplatz**, **QR-Code**,
**Beschreibung** und **Strichcode (EAN)**. Drucker und Vorlagen sind dieselben wie bei den [Spulen](#etiketten). Wer den
QR-Code oder die EAN scannt, landet beim Artikel – am Rechner, an der Station und in den Handy-Apps.

![Etikett für einen Artikel](bilder/64-artikel-etikett.png)

### Aufträge

![Aufträge](bilder/43-auftraege.png)

Ein Auftrag hält zusammen, was zu einer Bestellung gehört: Angebote, Auftragsbestätigung, Lieferscheine, Rechnungen,
Projekte mit ihren Drucken, Zeiten und Dateien. **Aufträge** in der Seitenleiste zählt die offenen, rot, sobald einer
seinen Liefertermin überschritten hat.

Oben stehen **Auftragsbestand** (was beauftragte Aufträge noch zu berechnen haben), **In Aussicht** (Wert der
Anfragen und Angebote), **Offene Forderungen** (unbezahlte Rechnungen aller Aufträge) und **Termin überschritten**.
**Offen** zeigt alle laufenden Aufträge, daneben jeder vorkommende Status mit Anzahl, **Abgeschlossen** die
bezahlten, stornierten und verlorenen; die Schlagworte darunter grenzen ein.

Die Liste zeigt **Nummer**, **Auftrag** mit Priorität (! hoch, !! dringend), Schlagworten und einer Uhr, solange eine
Zeit läuft, **Kunde**, **Termin** (rot, wenn überschritten), **Wert** netto, **Zu berechnen** und **Status**, bei
Teillieferungen mit **teilgeliefert**. Vorgabe ist die Sortierung nach Termin; Spalten sortieren wie bei den Kunden.
Das Suchfeld (⌘F bzw. Strg+F) findet Aufträge auch über Bestellnummer, Notiz, Schlagworte und Positionen;
Pfeiltasten wählen, Enter oder Doppelklick öffnet. Der Rechtsklick bietet **Öffnen**, **Als storniert markieren**,
**Als verloren markieren** (bei Anfragen und Angeboten), **Status aus den Belegen** (nach einer Änderung von Hand)
und **Löschen …**. Löschen geht nur ohne ausgestellte Belege; Entwürfe und Projekte bleiben, nur ohne Auftrag.

**+** (⌘N bzw. Strg+N) legt einen Auftrag an: **Titel**, **Kunde** (ein neuer Name lässt sich gleich als Kunde
anlegen) und **Liefertermin**; **Anlegen** öffnet ihn. Die Nummer vergibt FilMaNH sofort aus einem eigenen
Nummernkreis, Vorgabe AU-2026-0001, einstellbar unter Einstellungen › **Firma** › **Nummern** (**Auftrag**).

Aus einem ausgestellten Angebot oder einer Auftragsbestätigung entsteht ein Auftrag mit **Auftrag anlegen** unter
**Mehr** (…) im Beleg oder im Rechtsklick in der Liste. Er übernimmt den Betreff als Titel, Kunde, Ansprechpartner,
Bestellnummer, Lieferanschrift, Projekt- und Vertragsnummer, das Leistungsdatum als Liefertermin und die Positionen
mit Nettopreisen, ohne Bedarfs- und Alternativpositionen; der Beleg gehört danach zum Auftrag. Gehört ein Beleg
schon zu einem Auftrag, steht dort **Auftrag öffnen**.

Aufträge stehen außerdem in der Kundenakte (mit Status), im Projekt rechts unter **Auftrag** und im Beleg unter
**Auftrag**. Die Befehlspalette (⌘K bzw. Strg+K) bietet **Neuer Auftrag** und findet Aufträge nach Nummer, Titel,
Kunde, Bestellnummer und Schlagwort. Die Übersicht meldet Aufträge, die in den nächsten 7 Tagen fällig oder schon
überfällig und noch nicht geliefert sind.

#### Im Auftrag

![Auftrag](bilder/44-auftrag.png)

Jede Änderung wird sofort gesichert.

- **Titel**, **Kunde**, **Ansprechpartner** (einer des Kunden oder **Vorgabe des Kunden**), **Bestellnummer des
  Kunden**, **Eingang**, **Liefertermin** und **Priorität** (**Normal**, **Hoch**, **Dringend**).
- **Schlagworte:** eintippen und Enter; Aufträge und Kunden teilen sich die Schlagworte, neue bekommen eine Farbe.
- **Notiz:** nur für dich.
- **Weitere Angaben:** **Lieferanschrift** (wenn der Kunde welche hat), **Stundensatz für Zeiten** (leer gilt der
  **Stundensatz für deine Arbeit** aus Einstellungen › Kosten), **Projektnummer (für E-Rechnungen)** und
  **Vertragsnummer**.

Darunter **Auftragswert** (die Positionen netto; ohne Positionen die Auftragsbestätigung, sonst das jüngste nicht
abgelehnte Angebot), **Berechnet** (Rechnungen samt Anzahlungen abzüglich Korrekturen, netto), **Bezahlt** mit dem
offenen Betrag und **Noch zu berechnen**.

**Status:** Er folgt den Belegen, Drucken und Zeiten des Auftrags:

- **Anfrage:** noch kein Beleg ausgestellt.
- **Angeboten:** ein Angebot ist ausgestellt.
- **Beauftragt:** Auftragsbestätigung ausgestellt, Angebot angenommen oder eine Rechnung ausgestellt, auch eine
  Anzahlungsrechnung.
- **In Arbeit:** ein Druck in einem Projekt des Auftrags, eine erfasste Zeit, eine Teillieferung oder eine Rechnung
  außer der Anzahlung.
- **Fertig:** Die Projekte haben Drucke, keiner läuft, und alle Projekte sind abgeschlossen.
- **Geliefert:** Alle Positionen sind geliefert.
- **Berechnet:** Alle Positionen sind berechnet.
- **Bezahlt:** Alles ist berechnet und keine Rechnung mehr offen.
- **Verloren:** Alle Angebote sind abgelehnt.

Ein Klick auf den Status oben setzt ihn von Hand, auch auf **Storniert** oder **Verloren**; ein Punkt hinter dem
Status zeigt das an. Er bleibt dann stehen, bis **Status aus den Belegen (…)** ihn wieder folgen lässt. Jeder Wechsel
steht im Verlauf.

**Positionen** mit **Bezeichnung**, Beschreibung, **Menge**, **Einheit**, **Einzelpreis netto**, **USt** und
**Gesamt**; die Bezeichnung schlägt Artikel und frühere Positionen vor wie im Beleg. **Position hinzufügen** fügt eine
an. Unter **Stand** zeigen zwei Balken, wie viel geliefert (ausgestellte Lieferscheine) und wie viel berechnet ist
(Rechnungen abzüglich Korrekturen). Gelieferte oder berechnete Positionen lassen sich nicht mehr entfernen. Den Stand
je Position führen die Belege, die im Auftrag über **Beleg** entstehen, und ihre Folgebelege. Bei Artikeln mit
[Bestand](#bestand-und-lagerplatz) steht darunter, wie viele auf Lager liegen, wo, und wie viele noch fehlen;
**Einplanen …** druckt die fehlenden nach.

**Mehr** (…) oben: **Projekt anlegen**, **Belege zuordnen …** und, solange kein Beleg ausgestellt ist,
**Auftrag löschen …**.

#### Belege aus dem Auftrag

**Beleg** (oben oder unter **Belege**) legt einen Entwurf an und öffnet ihn:

- **Angebot** und **Auftragsbestätigung:** alle Positionen, der Liefertermin als Leistungsdatum.
- **Lieferschein:** was noch nicht geliefert ist.
- **Rechnung über das Offene:** was noch nicht berechnet ist.
- **Anzahlungsrechnung …:** **Anteil** vom Auftragswert (Vorgabe 30 %) oder **Betrag netto**; **Entwurf anlegen**
  schreibt „Anzahlung zu Auftrag …“ als Position, aufgeteilt nach den Steuersätzen der Positionen.
- **Teilrechnung …:** Die offenen Positionen sind angehakt, mit **Summe netto**; **Entwurf anlegen** berechnet, was
  von den gewählten noch offen ist.
- **Schlussrechnung** (sobald eine Anzahlungsrechnung ausgestellt ist): was noch nicht berechnet ist, die
  ausgestellten Anzahlungsrechnungen des Auftrags abgesetzt (§ 14 Abs. 5 UStG, siehe [Angebote und
  Rechnungen](#angebote-und-rechnungen)).
- **Proformarechnung:** was noch nicht berechnet ist.

Jeder Beleg übernimmt Kunde, Ansprechpartner, Lieferanschrift, den Titel als Betreff, Bestellnummer, Auftragsnummer,
Projekt- und Vertragsnummer und das erste Projekt des Auftrags. Ist schon alles geliefert bzw. berechnet, meldet
FilMaNH das, statt einen leeren Beleg anzulegen. Folgebelege aus einem Beleg des Auftrags, etwa die Rechnung aus der
Auftragsbestätigung, gehören ebenfalls dazu.

**Belege** listet alle Belege des Auftrags mit Status und Betrag und nennt die Entwürfe; eine Sammelrechnung über
mehrere Aufträge trägt **Sammelrechnung**. Der Rechtsklick bietet **Öffnen**, bei einem Lieferschein im Entwurf
**Materialnachweis anhängen** und **Aus dem Auftrag nehmen**. **Belege zuordnen …** nimmt vorhandene Belege ohne
Auftrag auf, die zum selben Kunden gehören; sie zählen in den Summen, den Stand je Position ändern sie nicht.
**Eingangsrechnung erfassen** legt eine Ausgabe für diesen Auftrag an; Eingangsrechnungen stehen dann unter
**Eingangsrechnungen** und zählen in der Nachkalkulation.

#### Fertigung und Zeiten

**Fertigung** zeigt die Projekte des Auftrags mit dem Stand ihrer Drucke (etwa „2 von 3 fertig · 1 läuft“) und oben
die Zahl der Drucke. **Projekt anlegen** legt ein Projekt mit Titel und Kunde des Auftrags an und öffnet es;
**Projekt zuordnen …** nimmt ein offenes Projekt auf, das noch zu keinem Auftrag gehört. Ein Projekt gehört zu
höchstens einem Auftrag; **×** nimmt es heraus. Sind schon Drucke fertig, andere noch nicht, und ist noch nicht alles
geliefert, steht **Teillieferung möglich** daneben.

**Zeiten:** **Tätigkeit** eintippen und **Starten**. Die Stoppuhr zählt weiter, auch wenn du die Seite verlässt oder
FilMaNH beendest; **Stoppen** rundet auf volle Minuten auf. Je Auftrag läuft höchstens eine. **Zeit erfassen** trägt
nachträglich ein: Datum, **Tätigkeit**, **Dauer** (1:30, 1,5 h oder Minuten), **abrechenbar** und **Stundensatz**,
vorgegeben aus dem Auftrag bzw. den Einstellungen. Ein Doppelklick ändert einen Eintrag, **×** entfernt ihn.

**Abrechnen (…)** macht aus allen offenen abrechenbaren Zeiten eine Rechnung im Entwurf: je Tätigkeit und Stundensatz
eine Position in Stunden (ohne Tätigkeit „Arbeitszeit“), als Leistungszeitraum der erste bis letzte Tag. Abgerechnete
Zeiten zeigen ihre Rechnung und lassen sich nicht mehr ändern; wird der Entwurf gelöscht, sind sie wieder offen.

#### Nachkalkulation

![Nachkalkulation](bilder/45-nachkalkulation.png)

**Nachkalkulation** stellt **Plan** und **Tatsächlich** gegenüber:

- **Erlös netto:** geplant der Auftragswert, tatsächlich das Berechnete.
- Abzüglich **Material** (samt Fehldrucken) und **Strom und Maschine** aus den Drucken der Projekte, **Zukaufteile**
  der Projekte und **Eingangsrechnungen** zum Auftrag (netto, für Kleinunternehmer brutto): **Deckungsbeitrag I**.
- Abzüglich **Arbeit in Projekten** und **Zeiten am Auftrag**: **Deckungsbeitrag II**.
- **Kosten:** im Plan aus den Kosten der Artikel in den Positionen – nur, wenn jede Position einen Artikel mit Kosten
  hat.
- **Marge:** Deckungsbeitrag geteilt durch den Erlös.

Arbeit und Zeiten kosten den **Stundensatz für deine Arbeit** aus den Einstellungen, auch nicht abrechenbare Zeiten;
ohne Stundensatz zählt Arbeitszeit nicht als Kosten. **Kosten über Plan** erscheint, wenn die Kosten den Plan um mehr
als 10 % übersteigen, **Verlust**, wenn der tatsächliche Deckungsbeitrag unter null liegt. Sind nicht alle Drucke
gebucht oder haben nicht alle Spulen einen Preis, steht „Unvollständig“ darunter. Den Deckungsbeitrag aller Aufträge
zeigt [Umsatz](#umsatz).

#### Dateien und Verlauf

**Dateien:** **Datei hinzufügen …** hängt Zeichnungen, 3D-Dateien, Fotos oder die Bestellung des Kunden an, bis 25 MB
je Datei. Sie liegen in der Datenbank und damit in jeder Sicherung. **Sichern …** legt eine Kopie ab, **×** entfernt
die Datei.

**Verlauf:** wann der Auftrag angelegt wurde, jeder Statuswechsel (automatisch oder von Hand), Belege, Projekte und
Dateien, die dazukamen oder herausgenommen wurden, und abgerechnete Zeiten. Er lässt sich nicht ändern.

#### Sammelrechnung

Mehrere Lieferscheine eines Kunden, auch aus verschiedenen Aufträgen, lassen sich in einer Rechnung berechnen. In
**Angebote** bietet der Rechtsklick auf einen ausgestellten, noch nicht berechneten Lieferschein **Sammelrechnung …**:
Der Dialog zeigt alle noch nicht berechneten Lieferscheine dieses Kunden, der gewählte ist angehakt.
**Rechnung anlegen** macht daraus eine Rechnung im Entwurf: je Lieferschein eine Überschrift „Lieferschein … vom …“
mit seinen Positionen und, bei mehreren Positionen, einer Zwischensumme. Leistungszeitraum ist der Tag des ersten bis
zum Tag des letzten Lieferscheins; Bestellnummer und Lieferanschrift kommen vom ersten. Jeder beteiligte Auftrag
zählt seinen Anteil.

Berechnete Lieferscheine tragen in der Liste **berechnet**, auch nach **Rechnung erstellen** aus einem Lieferschein.
Wird die Rechnung gelöscht oder storniert, sind sie wieder offen.

#### Materialnachweis

Zu einem Lieferschein, der zu einem Auftrag oder Projekt gehört, zeigt der Materialnachweis, womit gedruckt wurde: je
fertigem Druck der Projekte (ohne Fehldrucke) Teil, Datum, Drucker, Hersteller, Material und Farbe, Spule, **Charge**
und Verbrauch in Gramm, am Ende die Summe je Material. Das PDF trägt den Briefbogen, die Nummer des Lieferscheins und
den Auftrag; die Charge kommt aus den Angaben der Spule.

Im Lieferschein-Entwurf unter **Materialnachweis**: **Anhängen** legt ihn als Anlage an den Lieferschein (ein älterer
Nachweis wird ersetzt), **Sichern …** speichert ihn als PDF. Bei einem ausgestellten Lieferschein:
**Mehr** (…) › **Materialnachweis sichern …**.

### Angebote und Rechnungen

![Rechnungen](bilder/35-rechnungen.png)

**Angebote** zeigt Angebote, Auftragsbestätigungen, Lieferscheine und Proformarechnungen, **Rechnungen** die
Rechnungen und Rechnungskorrekturen, jeweils mit Summen, Filter und Jahr. Filter in **Rechnungen**: **Alle**,
**Offen**, **Überfällig**, **Zu mahnen**, **Bezahlt**, **Entwürfe** und **Serien** (siehe
[Serienrechnungen](#serienrechnungen)); in **Angebote**: **Alle**, **Offen**, **Angenommen** und **Entwürfe**.
Spalten: **Nummer**, **Kunde**, **Datum**, **Fällig** bzw. **Gültig bis**, **Betrag** und **Status**. Neben dem Kunden
stehen die Belegart (etwa Lieferschein oder Schlussrechnung), der Betreff und bei Lieferscheinen, die schon in einer
Rechnung stehen, „berechnet“. Spalten sortieren wie bei den Kunden; die Suche findet auch Beträge und Kundennummern,
unter der Liste stehen Anzahl, Summe und offener Betrag der gezeigten Belege.

Der Rechtsklick auf einen Beleg bietet **Öffnen**, **PDF sichern …**, **Per E-Mail senden …**,
**Zahlung eintragen …**, **Mahnen …**, **Kopie als Entwurf**, **Auftrag öffnen** bzw. **Auftrag anlegen** (siehe
[Aufträge](#aufträge)), bei Entwürfen **Entwurf löschen** und bei ausgestellten Belegen **Stornieren**. Bei einem
Lieferschein fasst **Sammelrechnung …** ihn mit weiteren offenen Lieferscheinen desselben Kunden zu einer Rechnung
zusammen (**Rechnung anlegen**): je Lieferschein eine Überschrift, bei mehreren Positionen eine Zwischensumme, als
Leistungszeitraum der erste bis letzte Lieferschein. Die Lieferscheine gelten dann als berechnet, bis die Rechnung
gelöscht oder storniert ist.

Neben dem Status einer gemahnten Rechnung steht die letzte Mahnstufe, bei einer Überzahlung „Guthaben“; **Zu mahnen**
zeigt überfällige Rechnungen, deren letzte Mahnfrist verstrichen ist. **+** wählt die Belegart: in **Angebote**
**Neues Angebot**, **Neue Auftragsbestätigung**, **Neuer Lieferschein** oder **Neue Proformarechnung**, in
**Rechnungen** **Neue Rechnung** oder **Neue Serie …**. ⌘N bzw. Strg+N beginnt gleich ein Angebot bzw. eine Rechnung.
Rechnungskorrekturen entstehen aus einer Rechnung.

#### Entwurf

![Neue Rechnung](bilder/36-rechnung.png)

Ein neuer Beleg ist ein **Entwurf** und wird beim Tippen gespeichert; rechts steht die Vorschau des PDFs.

- **Kunde:** Tippen sucht nach Name, Nummer, Ort oder E-Mail, ohne Eingabe stehen die zuletzt genutzten Kunden oben;
  ein neuer Name lässt sich gleich als Kunde anlegen. **Ohne Kundendaten** trägt die Anschrift nur im Beleg ein, **Für
  diesen Beleg ändern** passt sie nur hier an. Der Beleg übernimmt Anschrift, Steuerfall, Sprache und Zahlungsziel des
  Kunden und seine Konditionen: Skonto, Rabatt, Netto- oder Bruttopreise, die Lieferanschrift mit **Vorgabe für neue
  Belege** und bei Zahlung per Lastschrift das gültige Mandat. Ein anderer Kunde setzt sie neu.
- **Ansprechpartner** (Firmen mit Ansprechpartnern): einer davon oder **ohne**. Er steht in der Anschrift und in der
  E-Rechnung; die E-Mail zu Angeboten, Auftragsbestätigungen, Lieferscheinen und Proformarechnungen geht an seine
  Adresse.
- **Datum:** Rechnungen und Korrekturen tragen das Datum des Ausstellens; ein älterer Entwurf rückt auf heute, das
  Zahlungsziel und der Tag der Lastschrift mit. Angebote, Auftragsbestätigungen, Lieferscheine und Proformarechnungen lassen sich frei datieren.
  **Leistungsdatum** als **Tag** oder **Zeitraum** (beim Lieferschein **Lieferdatum**), bei Angeboten **Gültig** in
  Tagen.
- **Art** (Rechnung): **Rechnung**, **Anzahlungsrechnung**, **Teilrechnung** oder **Schlussrechnung** (siehe
  [Anzahlung und Schlussrechnung](#anzahlung-und-schlussrechnung)).
- **Zahlung** (Rechnung): **Noch offen** mit **Zahlbar** in Tagen und bei Bedarf **Skonto** mit Satz und Frist; die
  Rechnung nennt Datum und Betrag mit Abzug. Schon bezahlt: **Bar erhalten, in der Kasse erfasst**, **Per Karte
  erhalten**, **Online erhalten, z. B. PayPal** oder **Per Überweisung erhalten** – die Rechnung bestätigt dann den
  Erhalt statt ein Zahlungsziel zu nennen und ist mit dem Ausstellen bezahlt. Bar steht die Zahlung danach mit dem
  Konto **Kasse** an der Rechnung. FilMaNH ist keine Kasse und führt kein Kassenbuch: Bareinnahmen erfasst du in
  deiner Kasse, die Rechnung hält nur fest, dass das Geld dort angekommen ist.
- **Verzugshinweis** (Rechnung an Privatkunden in Deutschland): der Hinweis nach § 286 Abs. 3 BGB, vorgegeben aus den
  Firmendaten, hier für diese Rechnung abschaltbar.
- **Betreff**, **Bestellnummer** des Kunden, **Steuer** (mit Umsatzsteuer, Kleinunternehmer, innergemeinschaftliche
  Lieferung, Steuerschuldnerschaft des Leistungsempfängers, Ausfuhr oder **Leistung außerhalb der EU, nicht
  steuerbar**, etwa eine Konstruktion für eine Firma in der Schweiz, oder **Fernverkauf EU, Steuer des
  Bestimmungslands** – der passende Hinweis kommt auf den Beleg), **Sprache** und **Projekt**.
- **Preise:** **Netto** oder **Brutto**. Mit Brutto gibt man Preise inklusive Umsatzsteuer ein; der Betrag bleibt auf
  den Cent stehen, der Beleg zeigt darunter Netto und enthaltene Umsatzsteuer. Beim Umschalten rechnet FilMaNH die
  Preise um.

**Fernverkauf in der EU (OSS):** Ist unter Einstellungen › **Firma** der Schalter **Fernverkauf in der EU** an (nur
mit Umsatzsteuer), gibt es den Steuerfall **Fernverkauf EU, Steuer des Bestimmungslands**; neue Belege an Kunden ohne
USt-IdNr. in einem anderen EU-Land beginnen damit. Die Positionen nehmen die Steuersätze des Bestimmungslands, ein
Satz, den es dort nicht gibt, wird zu dessen Regelsatz. Firmen mit USt-IdNr. bekommen stattdessen eine
innergemeinschaftliche Lieferung. Lieferschwelle und Meldung stehen unter **Steuer** › **OSS**.

#### Positionen

![Angebot mit Überschrift und Bedarfsposition](bilder/46-angebot-positionen.png)

- **Positionen** mit **Menge**, **Einheit**, **Einzelpreis netto** (bzw. **Einzelpreis brutto**) und bei Bedarf
  eigenem Steuersatz; **Rabatt** unter den Summen gilt für alles. Enter im Preis der letzten Position beginnt eine
  neue. **Mehr** (…) neben einer Position oder der Rechtsklick: **Nach oben**, **Nach unten**, **Duplizieren**,
  **Position darunter einfügen** und **Position entfernen**; eine entfernte Position holt **Widerrufen** zurück.
- **Vorschläge:** Beim Tippen der Bezeichnung schlägt FilMaNH zuerst Artikel vor (Name, Nummer oder EAN), dann
  Positionen früherer Belege mit Einheit und Preis; ↓ und Enter übernehmen. Ein Artikel bringt Preis, Einheit,
  Steuersatz, Artikelnummer, GTIN, Warennummer und Ursprung mit; bei Staffelpreisen folgt der Preis der Menge, solange
  er nicht von Hand geändert ist. **Als Artikel anlegen …** im Menü macht aus der Position einen Artikel (siehe
  [Artikel](#artikel)).
- **Weitere Zeilen** (⌄ neben **Position hinzufügen**) oder **Überschrift darunter einfügen**, **Text darunter
  einfügen**, **Zwischensumme darunter einfügen** und **Seitenumbruch darunter einfügen** im Menü: Eine
  **Überschrift** gliedert die Positionen, ein **Text** steht als Absatz ohne Preis, eine **Zwischensumme** addiert
  die Positionen seit der letzten Überschrift oder Zwischensumme, ein **Seitenumbruch** beginnt im PDF eine neue
  Seite. Nummern bekommen nur Positionen. **Zeile entfernen** löscht eine solche Zeile.
- **Rabatt, Artikelnummer …** im Menü einer Position öffnet **Rabatt** in Prozent nur für diese Position,
  **Artikelnummer**, **GTIN**, **Warennummer** (Zolltarifnummer) und **Ursprung** (Land). Rabatt, Artikelnummer,
  Warennummer und Ursprung stehen auf dem Beleg unter der Bezeichnung, alles zusammen in der E-Rechnung. **Weitere
  Angaben entfernen** löscht diese Angaben wieder.
- **Bedarfsposition** (auf Wunsch zusätzlich) und **Alternativposition** (statt einer anderen) gibt es nur im Angebot,
  im Menü einer Position; **Feste Position** nimmt das zurück. Sie zählen nicht zur Summe: Der Beleg zeigt sie mit
  „(optional)“ bzw. „(Alternative)“ und grauem Betrag, darunter den Hinweis, dass sie nicht in der Summe enthalten
  sind. Wird aus dem Angebot eine Auftragsbestätigung, ein Lieferschein, eine Rechnung oder eine Proformarechnung,
  fragt FilMaNH **Welche Bedarfs- und Alternativpositionen übernehmen?**: Die angehakten werden feste Positionen, die
  übrigen fallen weg. **Kopie als Entwurf** behält sie.
- **Texte:** **Einleitung** und **Schluss**. Gibt es unter Einstellungen › **Firma** › **Textvorlagen** eigene
  Vorlagen für diese Belegart und Sprache, wählt das Menü daneben eine davon oder die **Vorgabe**; sie gilt auch für
  die E-Mail. **{ }** fügt einen Platzhalter ein, etwa `{Anrede}` oder `{Fällig}`; gefüllt wird er beim Ausstellen.

#### Weitere Angaben

**Angabe hinzufügen** unter den Texten ergänzt den Entwurf; × entfernt eine Angabe wieder.

- **Lieferanschrift:** abweichende Anschrift, auf Wunsch über **Anschrift des Kunden wählen …** aus den
  Lieferanschriften des Kunden. Sie steht auf dem Beleg unter dem Titel und in der E-Rechnung.
- **Bezüge:** **Unsere Auftragsnummer**, **Projekt**, **Vertrag** und bei Rechnungen und Korrekturen **Lieferschein**;
  sie stehen im Infoblock und in der E-Rechnung.
- **Fremdwährung:** **Währung** (etwa CHF, USD oder GBP) und **Kurs** als „1 EUR = …“ mit **Quelle**. Rechnungen,
  Korrekturen und Proformarechnungen mit Umsatzsteuer brauchen den Kurs; der Beleg nennt ihn und die Umsatzsteuer
  zusätzlich in Euro (§ 16 Abs. 6 UStG). GiroCode, Lastschrift und Kleinbetragsrechnung gibt es nur in Euro.
- **SEPA-Lastschrift** (Rechnung mit **Noch offen**): **Mandatsreferenz**, **Mandat vom**, **Kontoinhaber**, IBAN,
  BIC, **Einzug am** (vorgeschlagen: Belegdatum plus **Vorlauf der Lastschrift** aus Einstellungen › **Firma**),
  **Firmenlastschrift** und **Gläubiger-ID** aus den Firmendaten. Die Rechnung kündigt den Einzug mit Betrag, Tag,
  gekürzter IBAN, Mandatsreferenz und Gläubiger-ID an, ohne GiroCode. Zahlt der Kunde per Lastschrift und hat ein
  gültiges Mandat, steht es in neuen Rechnungen für ihn schon drin (mit Gläubiger-ID in den Firmendaten). Die Datei
  für die Bank entsteht unter [Zahlungen](#zahlungen).
- **Versand und Zoll:** **Versandart**, **Sendungsnummer**, **Packstücke**, **Gewicht** netto und brutto in kg,
  **Incoterms** mit Ort, **Grund der Ausfuhr** und **EORI-Nummer** (aus den Firmendaten). Sie stehen in einer Zeile
  unter den Positionen. Ein Lieferschein übernimmt sie aus dem Beleg, aus dem er entsteht, und gibt sie an die
  Rechnung daraus weiter.
- **Anlagen:** **Datei anhängen …** nimmt PDF, PNG, JPEG, CSV, XLSX oder ODS, höchstens 20 Dateien, je Datei bis
  10 MB, zusammen bis 20 MB. Der Beleg nennt sie unter den Positionen; beim Ausstellen bettet FilMaNH sie ins PDF ein,
  bei Rechnungen und Korrekturen auch in die E-Rechnung.

#### Anzahlung und Schlussrechnung

**Art** im Entwurf einer Rechnung; Einleitung und Schluss wechseln mit, solange sie nicht geändert sind. Anzahlungs-,
Teil- und Schlussrechnungen teilen sich den Nummernkreis der Rechnungen. Aus einem Auftrag entstehen sie direkt (siehe
[Aufträge](#aufträge)).

- **Anzahlungsrechnung:** vor der Leistung; der Beleg vermerkt, dass mit der Schlussrechnung abgerechnet wird.
- **Teilrechnung:** für einen fertigen Teil der Leistung; sie wird in der Schlussrechnung nicht abgezogen.
- **Schlussrechnung:** **Anzahlung absetzen …** unter den Summen wählt ausgestellte Anzahlungsrechnungen desselben
  Kunden in derselben Währung. Der Beleg zieht jede mit Nummer, Datum, Netto und Umsatzsteuer ab und nennt
  **Noch zu zahlen**; Skonto, GiroCode, Lastschrift und E-Rechnung beziehen sich auf diesen Rest. Eine
  Schlussrechnung wird als **Noch offen** ausgestellt.

#### Proformarechnung und Lieferschein

- **Proformarechnung:** steht in **Angebote**, mit eigenem Nummernkreis (Vorgabe PF-2026-0001). Sie trägt den Hinweis
  „keine Rechnung im Sinne des Umsatzsteuergesetzes, nur für Zollzwecke, nicht zahlbar“, hat kein Zahlungsziel und
  keine E-Rechnung. Angaben für den Zoll: **Versand und Zoll** unter **Angabe hinzufügen** und je Position Warennummer
  und Ursprung. Aus einem Angebot oder einer Auftragsbestätigung **Proformarechnung erstellen**, aus ihr **Rechnung
  erstellen** oder **Lieferschein erstellen**.
- **Lieferschein:** Positionen und Mengen ohne Preise, Rabatte, Zwischensummen und Summen, dazu **Lieferdatum** und,
  wenn eingetragen, **Versand und Zoll**. Die Preise im Entwurf gehen in die Rechnung daraus über. Gehört der
  Lieferschein zu einem Auftrag oder Projekt, hängt **Anhängen** in der Zeile **Materialnachweis** den Nachweis an
  (Hersteller, Material, Farbe, Charge und Spule je gedrucktem Teil), **Sichern …** speichert ihn als PDF.

#### Ausstellen

**Vor dem Ausstellen** listet, was noch fehlt, z.B. die USt-IdNr. des Kunden bei einer Lieferung in die EU. Eine
Kleinbetragsrechnung bis 250 € brutto (Österreich 400 €) braucht keinen Empfänger; ohne Empfänger trägt sie keine
E-Rechnungsdaten. Das gilt nur in Euro und mit **Mit Umsatzsteuer** oder **Kleinunternehmer, ohne Umsatzsteuer**,
nicht für Schlussrechnungen, Lastschriften und Fernverkäufe (OSS, § 33 S. 3 UStDV).

**Ausstellen** zeigt zur Kontrolle Nummer, Empfänger, Datum, Betrag und Zahlung, vergibt dann die Nummer und schreibt
den Beleg fest: Danach lässt er sich weder ändern noch löschen. Dabei füllt FilMaNH die Platzhalter in Einleitung und
Schluss und legt das PDF im Briefbogen von heute ab, bei Rechnungen und Korrekturen mit E-Rechnung; Anlagen sind
eingebettet. Eine schon bezahlte Rechnung bekommt ihre Zahlung gleich dazu. Ein Lastschriftmandat aus der Kundenakte
muss noch gültig sein. Wird aus einem Angebot eine Auftragsbestätigung oder Rechnung ausgestellt, steht das Angebot
auf **Angenommen**. Eine falsche Rechnung korrigiert eine **Rechnungskorrektur**; deckt sie den ganzen Betrag, steht
die Rechnung auf **Storniert** (siehe [Stornieren](#stornieren)).

#### Ausgestellte Belege

- **PDF** sichert das PDF.
- **E-Mail** öffnet die fertige Mail mit Betreff und Text aus der Textvorlage in der Sprache des Belegs und dem PDF im
  Anhang; **Senden** verschickt sie über dein [Postfach](#e-mail) und markiert den Beleg als versendet. Rechnungen und
  Korrekturen gehen an die Rechnungs-E-Mail des Kunden mit ihren Kopie-Empfängern, andere Belege an den gewählten
  Ansprechpartner, sonst an die E-Mail des Kunden. Behörden und Kunden mit Versand **E-Mail mit XRechnung** bekommen
  zusätzlich die XRechnung. Ohne Postfach öffnet sich dein Mailprogramm, abschicken musst du dort selbst; kann es
  keinen Anhang übernehmen, öffnet sich eine leere Mail und der Ordner mit der Datei.
- **Bezahlt …** trägt eine Zahlung mit Datum, Betrag, **Zahlungsweg** und **Konto** ein, auch Teilzahlungen; in der
  Skontofrist schlägt **Mit Skonto: …** den Betrag mit Abzug vor. Geht er bis zur Frist ein, ist die Rechnung bezahlt.
  Ist nach dem Zahlungsziel noch etwas offen, steht die Rechnung auf **Überfällig**; ein Angebot nach seinem Ablauf
  auf **Abgelaufen**.
- **Mahnen …** erscheint, sobald eine Rechnung überfällig ist (siehe [Mahnungen](#mahnungen)).
- Unter **Mehr** (…): aus einem Angebot **Auftragsbestätigung erstellen**, **Lieferschein erstellen**, **Rechnung
  erstellen** oder **Proformarechnung erstellen** (aus einer Auftragsbestätigung die letzten drei), aus einem
  Lieferschein **Rechnung erstellen**, aus einer Rechnung **Rechnungskorrektur erstellen** oder **Lieferschein
  erstellen**; außerdem **Kopie als Entwurf**, bei Rechnungen der Art **Rechnung** **Als Serie anlegen …** (siehe
  [Serienrechnungen](#serienrechnungen)), bei Rechnungen und Korrekturen **XRechnung sichern …**, bei Lieferscheinen
  **Materialnachweis sichern …**, bei Angeboten und Auftragsbestätigungen **Auftrag anlegen**, bei Angeboten
  **Angenommen**, **Abgelehnt** und **Wieder offen**, **Als versendet markieren**, **Mahnen …**, **Ausgleich ohne
  Zahlung …**, bei einem Guthaben **Guthaben erstatten …** und **Mit anderer Rechnung verrechnen …** (siehe
  [Zahlungen](#zahlungen)) und zuletzt **Stornieren**.
- **Verlauf:** wann der Beleg ausgestellt, versendet, bezahlt, gemahnt oder storniert wurde und welche Folgebelege
  daraus entstanden sind, dazu Serie, Auftrag und eingereichte Lastschriften. Er lässt sich nicht ändern.
- **Notiz:** nur für dich, nicht auf dem Beleg.
- **Aufbewahren bis:** Ende der gesetzlichen Frist – in Deutschland 8 Jahre für Rechnungen und Korrekturen, 6 Jahre
  für Angebote, Auftragsbestätigungen und Proformarechnungen, in Österreich 7 Jahre, jeweils ab Ende des Jahres.
  Lieferscheine müssen in Deutschland nur bis zur Rechnung aufbewahrt werden und haben keine Angabe. Löschen lassen
  sich ausgestellte Belege ohnehin nicht.

### Stornieren

Ausgestellte Belege werden nie gelöscht, ihre Nummern bleiben lückenlos. **Stornieren** unter **Mehr** (…) oder im
Rechtsklick:

- **Rechnung:** **Stornieren …** zeigt Nummer der Korrektur, Kunde und Betrag; **Grund** ist freiwillig und steht auf
  der Korrektur. **Rechnung stornieren** stellt sofort eine Rechnungskorrektur über den ganzen Betrag mit Bezug auf die
  Rechnung aus; die Rechnung steht danach auf **Storniert**. Schon Gezahltes steht auf der Korrektur als Erstattung,
  **Erstattet …** trägt die Rückzahlung ein. Gibt es zur Rechnung schon eine Korrektur über einen Teil, wird der Rest
  ebenfalls als **Rechnungskorrektur** erfasst. Zusammen dürfen die Korrekturen den Rechnungsbetrag nicht übersteigen.
- **Angebot, Auftragsbestätigung, Lieferschein, Proformarechnung:** stehen danach auf **Storniert**. **Widerrufen** in
  der Meldung stellt den Stand davor wieder her, **Wieder offen** unter **Mehr** setzt den Beleg auf offen.

### Serienrechnungen

![Serie](bilder/47-serien.png)

Wiederkehrende Rechnungen, etwa für einen Wartungsvertrag, legt FilMaNH nach Plan an. **Rechnungen** › **Serien**
listet sie mit **Kunde**, **Rhythmus**, **Nächste** (Termin), **Betrag** je Rechnung und **Status** (**läuft**,
**pausiert**, **beendet**), darunter die laufenden Serien netto im Monat. Daneben stehen Entwürfe, die noch zu prüfen
sind, und **Problem**, wenn die letzte Rechnung nicht ausgestellt werden konnte.

Eine Serie entsteht aus einer ausgestellten Rechnung mit **Mehr** (…) › **Als Serie anlegen …** – eine Kopie der
Rechnung mit ihren Anlagen wird zur Vorlage – oder leer über **+** › **Neue Serie …** in **Rechnungen** (auch in der
Befehlspalette, ⌘K) mit **Kunde**; die Positionen kommen dann über **Vorlage bearbeiten** hinein:

- **Name**, vorgeschlagen aus Betreff oder Kunde.
- **Rhythmus:** **Wöchentlich**, **Alle 2 Wochen**, **Alle 4 Wochen**, **Monatlich**, **Alle 2 Monate**,
  **Vierteljährlich**, **Halbjährlich** oder **Jährlich**. Beginnt die Serie am Monatsletzten, bleibt jeder Termin am
  Monatsletzten.
- **Erster Termin:** vorgeschlagen der nächste Monatserste. Liegt er zurück, entsteht nur die Rechnung für den
  laufenden Zeitraum, nicht für alle vergangenen.
- **Ende:** **Offen**, **Am Datum** mit **Letzter Termin** oder **Nach Anzahl** mit der Zahl der **Rechnungen**.
- **Leistungszeitraum:** **Ab dem Termin (im Voraus)** – vom Termin bis vor den nächsten –, **Bis zum Termin
  (nachträglich)** – vom vorigen Termin bis vor diesen – oder **Am Rechnungsdatum**.
- **Fällige Rechnungen:** **Als Entwurf prüfen** oder **Gleich ausstellen**.
- **Notiz:** nur für dich.

Rechts stehen unter **Nächste Termine** die nächsten fünf Termine mit Leistungszeitraum; liegt der erste heute oder
davor, steht dort „Die erste Rechnung entsteht sofort.“ `{Leistungszeitraum}`, `{Monat}`, `{Quartal}` und `{Jahr}` in
Betreff und Positionen der Vorlage füllt FilMaNH mit dem Zeitraum der jeweiligen Rechnung: „Wartung {Monat}“ wird zu
„Wartung Dezember 2026“, `{Quartal}` zu „4. Quartal 2026“. Monat, Quartal und Jahr richten sich nach dem Beginn des
Leistungszeitraums. Platzhalter in Einleitung und Schluss füllt das Ausstellen.

Fällige Termine legt FilMaNH 90 Sekunden nach dem Start und dann stündlich an, je Termin eine Rechnung. Sie trägt das
Datum des Tages, an dem sie entsteht, und ein Zahlungsziel mit so vielen Tagen wie in der Vorlage. Anschrift und
Lastschriftmandat kommen jedes Mal frisch aus den Kundendaten, Ansprechpartner, Lieferanschrift und Anlagen aus der
Vorlage. War FilMaNH aus, holt es verpasste Termine nach, je Serie bis zu 24 auf einmal, den Rest eine Stunde später.
Scheitert mit **Gleich ausstellen** das Ausstellen, bleibt die Rechnung als Entwurf und die Serie zeigt **Zuletzt
nicht ausgestellt** mit dem Grund. Lässt sich aus der Vorlage keine Rechnung anlegen, etwa weil der Kunde gesperrt
ist, hält FilMaNH die Serie an (**Angehalten**).

Die Seite einer Serie zeigt **Nächste Rechnung**, Betrag je Rechnung, **Angelegt** und **Ausgestellt**, darunter die
**Rechnungen** der Serie, **Nächste Termine**, **Einstellungen** (**Ändern …**) und den **Verlauf**.

- **Vorlage bearbeiten** öffnet die Vorlage wie einen Entwurf, ohne Datum und Leistungsdatum; sie wird nie
  ausgestellt.
- **Jetzt anlegen** zieht den nächsten Termin vor; der übernächste rückt nach.
- **Pausieren** überspringt die Termine bis **Fortsetzen**; fortgesetzt wird ab heute.
- **Mehr** (…): **Einstellungen …**, **Beenden** und **Serie löschen …**. Löschen entfernt die Vorlage; angelegte
  Rechnungen bleiben, offene Entwürfe als gewöhnliche Entwürfe.
- Ändern sich **Erster Termin** (dann **Termine ab**) oder **Rhythmus** einer Serie mit Rechnungen, geht es ab heute
  im neuen Takt weiter. Ein späteres **Ende** setzt eine beendete Serie fort.

Entwürfe aus Serien zählen am Menüpunkt **Rechnungen** mit. Die Übersicht meldet Serienrechnungen zum Prüfen
(**Prüfen**) und angehaltene Serien (**Ansehen**); der Menüpunkt wird dann rot. Mit **Mitteilungen** (Einstellungen ›
**Allgemein**) kommt eine Mitteilung, wenn Rechnungen angelegt wurden oder eine Serie angehalten ist. Ist die Station
das Hauptgerät, legt sie die fälligen Rechnungen an und meldet sie an der Station und in den Handy-Apps; der Rechner
zeigt und bearbeitet die Serien wie gewohnt.

### Zahlungen

![Zahlungen](bilder/48-zahlungen.png)

**Zahlungen** in der Seitenleiste hat die Reiter **Kontoauszug**, **Offene Posten**, **Mahnlauf** (siehe
[Mahnungen](#mahnungen)) und **Lastschriften**. Die Zahl daneben nennt überfällige Rechnungen, für die keine Mahnfrist
mehr läuft.

#### Kontoauszug

**Kontoauszug einlesen …** übernimmt die Umsätze aus einer Datei des Onlinebankings (bis 60 MB):

- **camt.052, camt.053, camt.054:** als XML oder als ZIP mit mehreren Auszügen. Vorgemerkte Umsätze werden übergangen;
  Sammelbuchungen mit Einzelposten (z.B. eingezogene Lastschriften) zerlegt FilMaNH in die einzelnen Umsätze.
- **MT940** (.sta, .mt940, .txt).
- **CSV** jeder Bank und von PayPal: Trennzeichen, Zeichensatz, Kopfzeile und Spalten erkennt FilMaNH selbst. Im
  Dialog **Kontoauszug einlesen** lässt sich alles ändern: **Trennzeichen**, **Kopfzeile**, **Konto** (für PayPal
  **PayPal**), **Währung** und je Feld die Spalte, etwa **Buchungstag**, **Betrag** oder **Soll (Ausgang)** und
  **Haben (Eingang)**, **Name**, **IBAN** und **Verwendungszweck** (auch aus mehreren Spalten). Darunter stehen die
  ersten Umsätze so, wie sie eingelesen werden; **Einlesen** übernimmt sie.

Umsätze, die schon da sind, kommen kein zweites Mal hinein, auch wenn sich Auszüge überschneiden; zwei gleiche
Buchungen am selben Tag bleiben zwei. Die Meldung danach nennt, wie viele neu, schon vorhanden oder vorgemerkt waren.

Die Liste zeigt **Offen**, **Zugeordnet**, **Ausgeblendet** oder **Alle** Umsätze mit **Datum**, **Kontoumsatz** (Name
und Verwendungszweck), **Betrag** und **Zuordnung**. Zu jedem offenen Umsatz sucht FilMaNH Vorschläge und nennt, was
passt:

- **Rechnungsnummer:** steht im Verwendungszweck; mehrere Nummern ergeben eine **Sammelzahlung**.
- **Betrag** gleich dem offenen Betrag, oder **Betrag mit Skonto**, wenn der Buchungstag in der Skontofrist liegt.
- **Bekanntes Konto:** eine IBAN, von der der Kunde schon gezahlt hat, oder die seines SEPA-Mandats; sonst zählt der
  **Name**.
- **Sammelzahlung:** der Betrag deckt alles Offene eines Kunden.
- **Teilzahlung** oder **Überzahlung:** Rechnungsnummer genannt, Betrag anders; verteilt wird nach Fälligkeit.
- Bei Ausgängen: **Rücklastschrift** (Rückgabegrund der Bank oder „Rücklastschrift“ im Verwendungszweck),
  **Erstattung** eines Guthabens, Erstattung zu einer **Rechnungskorrektur**, offene Eingangsrechnungen und **Eigene
  Überweisung** aus einer Überweisungsdatei (siehe [Ausgaben](#ausgaben)).

Sicher (grüner Punkt) ist ein Vorschlag, wenn Rechnungsnummer und Betrag passen oder der Betrag von einem bekannten
Konto kommt und zu genau einer Rechnung bzw. zu allem Offenen des Kunden passt. Passen zwei Vorschläge gleich gut, ist
keiner sicher. **… sichere Vorschläge übernehmen** ordnet alle sicheren auf einmal zu.

- **Übernehmen** in der Zeile ordnet den besten Vorschlag zu.
- **Andere …** bzw. **Zuordnen …** (oder Doppelklick) öffnet **Umsatz zuordnen**: oben die **Vorschläge**, darunter
  **Von Hand** mit Suche nach Nummer, Name oder Betrag. Eingänge gehen an offene Rechnungen (die des Kunden zuerst)
  oder Gutschriften von Lieferanten, Ausgänge an Erstattungen, Rücklastschriften oder offene Eingangsrechnungen,
  jeweils in derselben Währung. Je Rechnung lässt sich der Betrag ändern; was dann fehlt: **Rest bleibt offen**,
  **Rest als Skonto** oder **Rest als Bankgebühr** (z.B. Gebühren einer Auslandsüberweisung; nicht bei
  Eingangsrechnungen). **Zuordnen** trägt die Zahlungen ein.
- **Ausblenden** für Umsätze ohne Rechnung (Kontoführung, Privates); **Wieder zeigen** holt sie zurück.
- Rechtsklick: zusätzlich **Zuordnung aufheben**, die die eingetragenen Zahlungen wieder entfernt, und **Löschen** für
  Umsätze ohne Zuordnung.

Jede Zuordnung ist eine Zahlung an der Rechnung mit dem Hinweis „Kontoauszug“. Als **Zahlungsweg** gilt
**Lastschrift**, wenn ein Mandat oder eine Rückgabe dabei ist, **PayPal** beim Konto PayPal, sonst **Überweisung**;
als **Konto** das passende aus den **Weiteren Konten** in [Firma](#firma), sonst **Bankkonto**. Die IBAN des Zahlers
merkt sich FilMaNH beim Kunden (Kundenakte › **Bekannte Konten**, dort **Vergessen**), die eines Lieferanten, wenn
bei ihm noch keine steht. Eine **Rücklastschrift** bucht die Zahlung auf die Rechnung zurück; die Rechnung ist wieder
offen. Ein zum Teil zugeordneter Umsatz zeigt, was von ihm noch offen ist.

#### Zahlungen an der Rechnung

**Bezahlt …** an der Rechnung oder **Zahlung eintragen …** im Rechtsklick öffnet **Zahlung eintragen**:

- **Art:** **Zahlung**, **Bankgebühr**, **Skonto**, **Nachlass**, **Forderungsausfall**; bei überzahlten Rechnungen
  auch **Erstattung**. Alles außer Zahlung und Erstattung ist ein Ausgleich ohne Geld, höchstens in Höhe des offenen
  Betrags.
- **Datum** (nicht in der Zukunft) und **Betrag**; **Mit Skonto: …** setzt vor der ersten Zahlung bis zur Skontofrist
  den Betrag mit Abzug.
- **Zahlungsweg** (**Überweisung**, **Lastschrift**, **PayPal**, **Karte**, **Bar**, **Sonstiges**) und **Konto**
  (**Bankkonto**, **PayPal**, **Kasse** und die **Weiteren Konten**): nur bei Zahlung und Erstattung.
- **Grund** bei Nachlass und Forderungsausfall (Pflicht), sonst **Notiz**.

**Mehr** (…) › **Ausgleich ohne Zahlung …** öffnet denselben Dialog als **Ausgleich eintragen**, mit Skonto
vorgewählt. Geht in der Skontofrist der Betrag mit Abzug ein, trägt FilMaNH den Rest selbst als Skonto ein; wird die
Zahlung zurückgebucht, fällt dieses Skonto mit weg. Skonto, Nachlass und Forderungsausfall mindern bei der
Soll-Versteuerung die Umsatzsteuer im Monat, in dem sie eingetragen sind (§ 17 UStG).

Unter **Zahlungen** im Beleg steht jede Zahlung mit Datum, Art, Zahlungsweg, Konto und Notiz. **×** entfernt sie
samt dem dazu gebuchten Skonto; ein zugeordneter Kontoumsatz ist dann wieder offen.

Hat der Kunde zu viel gezahlt, steht dort **Guthaben des Kunden**. Unter **Mehr** (…) trägt **Guthaben erstatten …**
die Rückzahlung ein (höchstens das Guthaben); **Mit anderer Rechnung verrechnen …** öffnet **Guthaben verrechnen**:
**Rechnung** (offene Rechnungen desselben Kunden in derselben Währung), **Datum**, **Betrag**, dann **Verrechnen**.
Beide Rechnungen führen die Verrechnung mit Verweis auf die andere. Hat eine Rechnungskorrektur etwas zu erstatten,
trägt **Erstattet …** die Rückzahlung ein.

#### Offene Posten

![Offene Posten](bilder/49-offene-posten.png)

**Offene Posten** zeigt alle Rechnungen, die zum **Stichtag** offen waren; Zahlungen und Korrekturen zählen bis zu
diesem Tag. Oben steht die Altersstruktur: **Nicht fällig**, **1–30 Tage**, **31–60 Tage**, **61–90 Tage** und
**Über 90 Tage** überfällig sowie **Offen insgesamt**; ein Klick auf eine Stufe filtert die Liste. Beträge in anderen
Währungen stehen nur in der Liste. Sie ist nach Kunden gruppiert, mit **Rechnung**, **Datum**, **Fällig**, **Tage**
überfällig, **Mahnstufe**, **Betrag** und **Offen**; Doppelklick öffnet die Rechnung.

- **PDF:** die Liste je Kunde mit Altersstruktur, z.B. für den Jahresabschluss.
- **CSV:** Kunde, Kundennummer, Rechnung, Datum, Fällig, Tage überfällig, Währung, Betrag und Offen.

#### Lastschriften

Rechnungen lassen sich per SEPA-Lastschrift einziehen. Dafür braucht es:

- in [Firma](#firma) die **Gläubiger-ID** und die IBAN der Firma; **Vorlauf der Lastschrift** (Vorgabe 14 Tage) legt
  fest, wie lange nach dem Rechnungsdatum eingezogen wird; beim Ausstellen rückt der Tag mit dem Rechnungsdatum mit.
- ein Mandat des Kunden (Kundenakte › **SEPA-Mandate**, siehe [Kunden](#kunden)). Neue Rechnungen an einen Kunden mit
  Mandat tragen die Lastschrift von selbst, ohne Skonto. Sonst kommt sie über **Angabe hinzufügen** ›
  **SEPA-Lastschrift** dazu: **Mandatsreferenz**, **Mandat vom**, **Kontoinhaber**, IBAN, BIC, **Einzug am**,
  **Firmenlastschrift** und bei Bedarf eine eigene **Gläubiger-ID**.

Die Rechnung nennt dann Betrag, Tag des Einzugs, IBAN, Mandatsreferenz und Gläubiger-ID; das ist die
Vorabankündigung.

**Lastschriften** listet die offenen Rechnungen mit Lastschrift: **Rechnung**, **Kunde**, **Einzug am**, **Mandat**
(Referenz, IBAN, B2B oder CORE, **einmalig** oder **wiederkehrend**) und **Betrag**. Fehlt etwas (Gläubiger-ID, IBAN,
Mandat; widerrufenes Mandat; andere Währung als Euro), steht der Grund in der Zeile und die Rechnung lässt sich nicht
wählen. Vorgewählt sind alle übrigen.

**Lastschriftdatei erstellen …** sichert eine Datei (pain.008) zum Hochladen ins Onlinebanking. Liegt ein Einzugstag
zu früh, nimmt FilMaNH den nächsten Bankarbeitstag (ohne Wochenende, Neujahr, Karfreitag, Ostermontag, 1. Mai und
25./26. Dezember). Mit **Zahlungen zum Einzugstag eintragen** gelten die Rechnungen
an diesem Tag als bezahlt (Lastschrift, Bankkonto); sonst kommt die Zahlung mit dem Kontoauszug. Darunter:

- **Eingereicht, noch offen:** Rechnungen in einer Datei, die noch nicht bezahlt sind.
- **Lastschriftdateien:** jede Datei mit **Sichern …** und **Verwerfen …**. Danach lassen sich ihre Rechnungen neu
  einziehen; schon eingetragene Zahlungen bleiben.

### Mahnungen

![Mahnen](bilder/37-mahnen.png)

**Mahnen …** öffnet links die Angaben und rechts das Schreiben, wie es gedruckt wird:

- **Stufe:** **Zahlungserinnerung**, **1. Mahnung**, **2. Mahnung** oder **Letzte Mahnung**; vorgeschlagen ist die
  nächste. Einleitung und Schluss wechseln mit, solange sie nicht geändert sind.
- **Zahlbar bis:** neue Frist, vorgeschlagen mit der **Mahnfrist** aus **Einstellungen › Firma**.
- **Mahngebühr:** ab der 2. Mahnung die Vorgabe aus den Firmendaten. Gebühr und Pauschale gibt es erst, wenn der
  Kunde im Verzug ist; die erste Mahnung, die den Verzug erst auslöst, darf nichts kosten.
- **Verzugszinsen** mit dem gesetzlichen Satz: in Deutschland 9 Prozentpunkte über dem Basiszinssatz zwischen
  Unternehmen, 5 bei Privatkunden (§ 288 BGB); in Österreich 9,2 Punkte über dem Basiszinssatz vom 1.1. bzw. 1.7.
  des Halbjahres zwischen Unternehmen (§ 456 UGB), 4 % bei Privatkunden. FilMaNH rechnet je Zeitraum, mit jeder
  Änderung des Basiszinssatzes und nach jeder Teilzahlung; Rechnungskorrekturen mindern den Betrag von Anfang an.
  Vorgeschlagen ab: in Deutschland 30 Tage nach der Fälligkeit (nur zwischen Unternehmen), in Österreich der Tag nach
  der Fälligkeit; nach einer Mahnung der Tag nach ihrer Frist, wenn das früher ist. Bei Privatkunden in Deutschland
  erst nach einer Mahnung, außer die Rechnung trägt den **Verzugshinweis für Privatkunden** aus **Einstellungen ›
  Firma** (§ 286 Abs. 3 BGB): dann ebenfalls 30 Tage nach der Fälligkeit. **ab** lässt sich ändern. Fehlt ein neuer
  Basiszinssatz, weist der Dialog darauf hin; ein Update von FilMaNH bringt ihn mit.
- **Pauschale 40,00 €:** nur zwischen Unternehmen; die Mahngebühr wird darauf angerechnet (§ 288 Abs. 5 BGB,
  § 458 UGB).

Hat der Kunde weitere überfällige Rechnungen, stehen sie unter **Weitere überfällige Rechnungen**. Angehakt kommen sie
ins selbe Schreiben (Sammelmahnung): jede mit eigenen Zinsen ab ihrem gesetzlichen Beginn und, zwischen Unternehmen,
eigener Pauschale; die Mahngebühr gibt es einmal. Jede Rechnung führt die Mahnung in ihrem Verlauf.

Unter **Texte** stehen **Einleitung** und **Schluss** des Schreibens. `{ }` (**Platzhalter einfügen**) setzt Werte wie
`{Rechnungen}`, `{Frist}`, `{Zinsen}` oder `{Mahngebühr}` ein, dazu bedingten Text; `{wenn Mehrere}…{/wenn}` erscheint
nur in einer Sammelmahnung. Eigene Texte je Stufe legst du unter **Einstellungen › Firma** › **Textvorlagen** an; die
Vorlage mit **Vorgabe für neue Belege** gilt dann für jede Mahnung dieser Stufe, auch im Mahnlauf. Gibt es eigene
Vorlagen, wählt **Textvorlage** zwischen ihnen und der **Vorgabe**; die gewählte gilt auch für die E-Mail.

Darunter stehen Rechnungsbetrag, schon Bezahltes, Zinsen, Gebühren und **Zu zahlen**; das Schreiben trägt dazu einen
GiroCode. **Erstellen** legt die Mahnung unveränderlich ab. Sie steht dann unter **Mahnungen** im Beleg, mit PDF und
E-Mail; gesendet oder mit dem Anhang im Mailprogramm gilt sie als versendet. Eine Mahnung ist ein Schreiben, keine
Rechnung: ohne Umsatzsteuer und ohne E-Rechnung.

**Mahnsperre:** In den Kundendaten unter **Konditionen** stoppt **Mahnsperre** das Mahnen für einen Kunden, mit
**Grund** (optional) und **Bis** (leer: unbefristet). Solange sie gilt, lässt sich keine Mahnung erstellen; die
Kundenakte zeigt **Mahnsperre bis …**, im Mahnlauf lassen sich die Rechnungen nicht wählen, und sie zählen nicht
unter **Zu mahnen**.

#### Mahnlauf

![Mahnlauf](bilder/50-mahnlauf.png)

**Zahlungen** › **Mahnlauf** sammelt alle überfälligen Rechnungen mit offenem Betrag, nach Kunden gruppiert:
**Rechnung**, **Fällig** mit den Tagen seither, **Bisher** (letzte Stufe, bei laufender Frist **Frist bis …**),
**Nächste Stufe** und **Offen**. Angehakt sind alle, deren letzte Mahnfrist verstrichen ist, außer nach einer **Letzten Mahnung** – dann
ist die [Forderungsaufstellung](#forderungsaufstellung) der nächste Schritt. Rechnungen mit **Mahnsperre** lassen
sich nicht wählen. Die Übersicht meldet „… Rechnungen zu mahnen“ und führt mit **Mahnlauf**
hierher.

- **Je Kunde ein Schreiben** (Vorgabe): die gewählten Rechnungen eines Kunden kommen in eine Sammelmahnung, in der
  höchsten anstehenden Stufe. Ohne Haken, und bei Rechnungen ohne Kunde aus der Kundenliste, bekommt jede Rechnung
  ihr eigenes Schreiben.
- **… Mahnschreiben erstellen** legt alle auf einmal an, mit den Vorgaben des Mahnen-Dialogs: Frist nach der
  **Mahnfrist**, ab der 2. Mahnung im Verzug Mahngebühr und Verzugszinsen, zwischen Unternehmen in Euro dazu die
  Pauschale.
- Danach: **Alle als PDF sichern …** legt alle Schreiben in ein PDF zum Drucken; **E-Mail** öffnet je Schreiben eine
  Mail mit dem PDF an den Kunden und markiert es als **versendet**. Was nicht erstellt werden konnte, steht mit Grund
  darunter. **Fertig** zeigt wieder die Liste.

#### Forderungsaufstellung

Zahlt ein Kunde trotz Mahnung nicht, bietet in **Kunden** der Rechtsklick auf ihn (oder **Mehr** (…) in seiner Akte)
**Forderungsaufstellung …**, sobald bei ihm etwas offen ist – für ein Inkassobüro, den Anwalt oder den
Online-Mahnantrag. Zum **Stand** (Datum) stehen seine überfälligen Rechnungen zur Wahl. Je Rechnung rechnet FilMaNH
die **Hauptforderung**, **Verzugszinsen** ab dem gesetzlichen Beginn wie beim Mahnen, **Mahnkosten** aus den Mahnungen
und, zwischen Unternehmen in Euro, die **Pauschale** (Mahnkosten werden darauf angerechnet); darunter **Gesamt**.

- **Als PDF sichern …** und **Per E-Mail senden:** die Aufstellung mit Anschrift des Kunden, in seiner Sprache.
- **Text für den Mahnantrag kopieren:** Hauptforderungen, Zinsen (Punkte über dem Basiszinssatz, mit Zeitraum), Kosten
  und Summe als Text zum Übertragen in den Online-Mahnantrag.

### Ausgaben

![Ausgaben](bilder/51-ausgaben.png)

**Ausgaben** in der Seitenleiste verwaltet Eingangsrechnungen, also Rechnungen deiner Lieferanten. Die Zahl daneben
nennt Rechnungen zum Überweisen, die überfällig sind, in den nächsten drei Tagen fällig werden oder deren Skonto dann
abläuft; rot, wenn eine überfällig ist. Die Übersicht meldet sie mit **Zahlen**. Reiter: **Eingangsrechnungen**,
**Zahlen**, **Lieferanten** und **Einnahmen-Überschuss**.

**Eingangsrechnungen** zeigt oben **Zu zahlen**, **Überfällig** und die Ausgaben des Jahres netto. **Überfällig** sind
nur Rechnungen, die du selbst überweist; Lastschrift, Karte und PayPal zahlen von selbst. Filter **Alle**, **Offen**,
**Überfällig**, **Bezahlt**, **Storniert**, dazu das Jahr und **Suchen**; Spalten **Nummer**, **Lieferant**,
**Datum**, **Fällig**, **Betrag** und **Status** lassen sich sortieren. Markiert sind **Gutschrift**, E-Rechnungen,
Rechnungen **ohne Beleg** und solche **in Überweisung**. **CSV** sichert die Liste mit allen Beträgen, auch in Euro.
Der Rechtsklick bietet **Öffnen**, **Zahlung eintragen …** und **Stornieren …**; stornieren lässt sich nur eine
Rechnung ohne Zahlungen, mit **Grund**. ⌘N bzw. Strg+N beginnt eine neue Eingangsrechnung.

#### Eingangsrechnung erfassen

![Eingangsrechnung](bilder/52-ausgabe.png)

Zieh die Rechnung als PDF, E-Rechnung (XML) oder Foto (PNG, JPG, WebP, HEIC) ins Fenster oder wähle **Beleg
einlesen …**:

- **E-Rechnungen** (XRechnung und ZUGFeRD bzw. Factur-X, als CII oder UBL, auch die XML in einem ZUGFeRD-PDF) liest
  FilMaNH ganz: Lieferant mit Anschrift, USt-IdNr. und Bankverbindung, Nummer, Daten, Beträge je Steuersatz,
  Steuerfall, Zahlungsweg und Skonto. Dabei prüft es Pflichtangaben, Summen und Steuer; Abweichungen stehen oben.
- **PDF ohne E-Rechnung und Fotos** werden angehängt; die Angaben trägst du ein.

Ist der Lieferant schon bekannt (gleiche USt-IdNr., IBAN oder gleicher Name), gelten seine Vorgaben; sonst steht
„Neuer Lieferant: wird beim Sichern angelegt.“ **Eingangsrechnung erfassen** beginnt ohne Datei; die kommt dann mit
**Beleg …** oder per Ziehen dazu.

- **Lieferant:** aus der Liste oder neu; **Bearbeiten …** bzw. **Anlegen …** öffnet seine Daten.
- **Land** und **USt-IdNr. des Lieferanten** (nötig bei Erwerb und § 13b).
- **Rechnungsnummer**, **Rechnungsdatum**, **Leistung von**, **Leistung bis**, **Fällig am**.
- **Gutschrift des Lieferanten:** Geld kommt zurück, statt dass du zahlst.
- **Betreff** und **Kategorie**, z.B. **Material und Waren**, **Ersatzteile, Werkzeug, Wartung**, **Strom und
  Energie**, **Software und Abos**, **Geringwertige Wirtschaftsgüter** oder **Anlagegüter**.
- **Steuerfall:** **Nach Land: …** (gleiches Land wie die Firma: Inland; EU: Erwerb; sonst § 13b) oder fest
  **Inland mit Vorsteuer**, **Innergemeinschaftlicher Erwerb**, **Steuerschuld des Empfängers (§ 13b UStG)** (in
  Österreich § 19 UStG), **Einfuhr (Einfuhrumsatzsteuer)** oder **Ohne Vorsteuer**.
- **Währung**, bei fremder Währung mit **Kurs: 1 EUR =**.
- **Beträge:** je Zeile **Beschreibung**, **Kategorie** (**wie oben**), **Satz**, **Netto**, **Steuer** und
  **Brutto**; aus einem Betrag rechnet FilMaNH die anderen. **Weiterer Satz oder Kategorie** fügt eine Zeile an.
  Darunter stehen **Netto**, **Vorsteuer** (bei Erwerb und § 13b die selbst geschuldete Steuer, zugleich Vorsteuer;
  bei Einfuhr die Einfuhrumsatzsteuer an den Zoll), **Zu zahlen** und **Offen**.
- **Zahlung:** **Zahlungsweg** (**Überweisung**, **Lastschrift**, **Karte**, **PayPal**, **Bar**, **Verrechnung**),
  **Verwendungszweck**, **IBAN**, **BIC**, **Skonto (%)** (höchstens 20) und **Skonto bis** mit dem Abzug.
- **Auftrag:** die Rechnung zählt in die Nachkalkulation des Auftrags (siehe [Aufträge](#aufträge)); dort legt
  **Eingangsrechnung erfassen** sie gleich mit Bezug an.
- **Notiz:** nur für dich.

Hinweise oben nennen, was auffällt: Steuer passt nicht zum Satz, keine Datei, USt-IdNr. fehlt, Geringwertige
Wirtschaftsgüter über der Grenze (800 € netto, Österreich 1.000 €) oder Anlagegüter darunter. Gibt es die
Rechnungsnummer beim selben Lieferanten schon, zeigt „Diese Rechnung ist schon erfasst:“ die vorhandene; dieselbe
Datei ein zweites Mal nimmt FilMaNH nicht an.

**Erfassen** bzw. **Sichern** (⌘S bzw. Strg+S) legt die Rechnung mit eigener Belegnummer ab (ER-2026-0001 …).
Rechts steht die Datei, eine E-Rechnung als lesbare Ansicht; **Lesbare Ansicht sichern …** sichert diese als PDF.
**Datei …** hängt weitere Dateien an (bis 25 MB). Alle Dateien bleiben unverändert gespeichert; die eingelesene
Rechnung lässt sich nicht entfernen.

**Zahlung eintragen …** (bei Gutschriften **Erstattung eintragen …**) bietet **Art** (**Zahlung**, **Skonto**,
**Nachlass**), **Mit Skonto: …**, **Zahlungsweg**, **Konto** und **Notiz**; zahlst du in der Frist den Betrag mit
Abzug, trägt FilMaNH das Skonto selbst ein. Zahlungen aus dem Kontoauszug sind so gekennzeichnet. Der **Verlauf** hält
fest, wann die Rechnung erfasst, geändert, bezahlt oder storniert wurde und welche Dateien dazukamen.

#### Lieferanten

**Lieferanten** listet **Aktiv** oder **Archiviert** mit **Nummer**, **Name**, **Rechnungen**, **Offen**, **Dieses
Jahr (netto)** und **Zuletzt**. Beim Einlesen einer E-Rechnung entsteht der Lieferant von selbst, beim Sichern einer
Eingangsrechnung mit neuem Namen ebenso. **Neuer Lieferant** bzw. ein Klick öffnet seine Daten:

- **Lieferant:** **Name**, **Lieferantennummer** (**automatisch**: L-1001 …), Anschrift, **USt-IdNr.**,
  **Steuernummer**, **Ansprechpartner**, **E-Mail**, **Telefon**, **Website**, **Unsere Kundennummer dort**.
- **Bank:** **IBAN**, **BIC**, **Kontoinhaber**.
- **Vorgaben** für neue Eingangsrechnungen: **Kategorie**, **Steuerfall**, **Zahlungsweg**, **Zahlungsziel (Tage)**,
  **Skonto (%)** und **Skontofrist (Tage)**.
- **Notiz**.

Rechtsklick: **Bearbeiten …**, **Archivieren** bzw. **Wieder aktivieren**, **Löschen** (nur ohne Rechnungen).

#### Zahlen

**Zahlen** listet offene Eingangsrechnungen mit **Lieferant** (Kontoinhaber, IBAN, Verwendungszweck), **Rechnung**,
**Fällig**, **Skonto** und **Betrag**, nach Skontofrist und Fälligkeit. Angehakt sind die, die in den nächsten 7 Tagen
fällig oder schon überfällig sind oder deren Skonto in 7 Tagen abläuft; Skonto ist angehakt, solange es angeboten ist.

- **Ausführen am:** Tag der Überweisung, frühestens der nächste Bankarbeitstag. Skonto gibt es nur, wenn er in der
  Frist liegt.
- **Zahlungen zum Ausführungstag eintragen:** die Rechnungen gelten dann als bezahlt, mit Skonto; sonst kommt die
  Zahlung mit dem Kontoauszug.
- **Überweisungsdatei erstellen …** sichert eine SEPA-Sammelüberweisung (pain.001) zum Hochladen ins Onlinebanking;
  dafür braucht es die eigene IBAN in den **Firmendaten**.

Rechnungen per Lastschrift, Karte oder PayPal stehen unter **Ohne Überweisung (Lastschrift, Karte, PayPal …)**; fehlt
die IBAN, ist sie ungültig oder die Rechnung nicht in Euro, steht der Grund in der Zeile. **In einer
Überweisungsdatei, noch nicht bezahlt** und **Überweisungsdateien** mit **Sichern …** und **Verwerfen …** arbeiten wie
bei den Lastschriften; verworfen werden auch die mit der Datei eingetragenen Zahlungen ohne Kontoumsatz. Im
Kontoauszug erkennt FilMaNH die Überweisungen der Datei wieder (**Eigene Überweisung**), einzeln oder als
Sammelbuchung.

#### Einnahmen-Überschuss

**Einnahmen-Überschuss** zeigt für das laufende Jahr und die zwei davor **Einnahmen**, **Ausgaben** und **Ergebnis**
nach Zahlungsdatum: je **Monat** **Einnahmen (netto)**, **Umsatzsteuer**, **Ausgaben (netto)**, **Vorsteuer** und
**Ergebnis**, darunter **Ausgaben nach Kategorie** und **Anlagegüter**, die über die Nutzungsdauer abgeschrieben
werden und im Ergebnis fehlen. Als Kleinunternehmer rechnet die Übersicht brutto. **PDF** sichert sie als vorläufig:
ohne Abschreibungen, Privatentnahmen und -einlagen, Zahlungen an das Finanzamt und Ausgaben ohne Eingangsrechnung. Sie
ersetzt keine Steuererklärung.

Eingangsrechnungen fließen weiter: Die Vorsteuer (bei Erwerb und § 13b auch die selbst geschuldete Steuer, bei
Einfuhr die Einfuhrumsatzsteuer) geht unter **Steuer** in die Umsatzsteuer-Voranmeldung; Skonto und Nachlass mindern
sie im Monat der Zahlung. Das Paket für das Steuerbüro enthält die Dateien unverändert im Ordner „Eingangsrechnungen“
mit einer Liste, der DATEV-Export bucht sie auf Kreditoren und Aufwandskonten je Kategorie (siehe
[Für das Steuerbüro](#für-das-steuerbüro)).

### Umsatz

![Umsatz](bilder/38-umsatz.png)

**Umsatz** in der Seitenleiste zeigt je **Jahr** den **Umsatz netto** aus ausgestellten Rechnungen abzüglich
Rechnungskorrekturen, die **Umsatzsteuer** (Kleinunternehmer: den Stand zur **Kleinunternehmergrenze**),
**Eingegangen** nach Zahlungsdatum und **Offen** mit dem überfälligen Teil. Darunter der Umsatz je Monat als Diagramm und
Tabelle sowie **Je Kunde** mit **Anteil** und offenem Betrag; ein Klick auf den Kunden öffnet ihn.

Daneben stehen die Reiter **Deckungsbeitrag** und **Kennzahlen**; das Jahr oben rechts gilt für alle drei. Gezählt
werden Belege in der Währung unter Einstellungen › **Kosten**; wie viele des Jahres in anderer Währung fehlen, steht
oben. **CSV** neben
einer Überschrift sichert die Tabelle darunter als CSV-Datei.

#### Deckungsbeitrag

![Deckungsbeitrag](bilder/53-deckungsbeitrag.png)

Oben **Erlös netto** aus den Positionen der Rechnungen des Jahres abzüglich Korrekturen, **Kosten**,
**Deckungsbeitrag** und **Marge**. Deckungsbeitrag und Marge rechnen nur mit dem Erlös, zu dem Kosten bekannt sind;
den Rest nennt **Kosten** als „ohne Kosten: … Erlös“.

**Kunden**, **Artikel** und **Aufträge** wechseln die Tabelle:

- **Kunden:** Rechnungen, Erlös, Kosten, Deckungsbeitrag und Marge je Kunde. Rechnungen eines Auftrags tragen dessen
  Ist-Kosten aus der Nachkalkulation anteilig nach Erlös, andere Positionen die Kosten ihres Artikels.
- **Artikel:** Menge, Erlös und Kosten aus dem Artikel (aktueller Stand). Positionen ohne Artikel stehen unter ihrer
  Bezeichnung mit „ohne Artikel“, Anzahlungsrechnungen in einer eigenen Zeile ohne Kosten.
- **Aufträge:** Aufträge mit Rechnungen im Jahr, Erlös und Kosten über den ganzen Auftrag wie in der Nachkalkulation
  ([Aufträge](#aufträge)). **Deckungsbeitrag I** zieht Material, Maschine, Zukaufteile und Eingangsrechnungen ab,
  **Deckungsbeitrag II** zusätzlich die Arbeit; die **Marge** bezieht sich auf II. Ohne erfasste Ist-Kosten gelten die
  Kosten der Artikel, markiert mit **Plan**. Ein Klick auf die Nummer öffnet den Auftrag.

Ein **!** bei den Kosten heißt unvollständig: mehr als 5 % des Erlöses ohne Kosten, eine Position ohne Kosten, ein
ungebuchter Druck oder eine Spule ohne Preis – der Tooltip sagt, was fehlt. Negative Werte stehen rot. Ein Klick auf
eine Spaltenüberschrift sortiert, ein zweiter kehrt die Reihenfolge um; vorgegeben ist der Deckungsbeitrag, der
höchste oben.

#### Kennzahlen

- **Stand heute:** **Offene Posten**, **Überfällig**, **Zu mahnen** (wie der Mahnlauf),
  **Aufträge fällig in 7 Tagen**, **Wiedervorlagen fällig**, **Steuermeldungen fällig** und
  **Serienrechnungen in 7 Tagen**, unabhängig vom Jahr. Ein Klick öffnet die passende Liste.
- **Angebote** des Jahres nach Stand (**Angenommen**, **Abgelehnt**, **Abgelaufen**, **Offen**, **Storniert**) mit
  Anzahl und Netto. Die **Angebotsquote** ist der Anteil der angenommenen an angenommenen, abgelehnten und
  abgelaufenen Angeboten, **nach Anzahl** und **nach Wert**.
- **Zahlungsdauer** der Rechnungen, die im Jahr vollständig bezahlt wurden: **Ø bis zur Zahlung** vom Rechnungsdatum
  bis zur letzten Zahlung, nach Betrag gewichtet, dazu **Ø Zahlungsziel** und **Pünktlich bezahlt**. Darunter die zehn
  Kunden, die am längsten brauchen, mit **Ø Tage** (rot, wenn länger als das Ø Zahlungsziel) und **Verspätet**.
- **Top-Kunden und -Artikel:** je die zehn mit dem meisten **Erlös netto** und ihrem **Anteil**.

### Steuer

![Steuer](bilder/54-steuer.png)

**Steuer** in der Seitenleiste bereitet die Meldungen ans Finanzamt vor, für Firmen in Deutschland und Österreich:
**Fristen**, **Voranmeldung** (Österreich: **UVA**), **ZM** (Zusammenfassende Meldung), **OSS** und [Archiv](#archiv).
FilMaNH übermittelt nichts selbst: Die Werte trägst du in Mein ELSTER bzw. FinanzOnline ein, Dateien lädst du dort
hoch. Die Zahl am Menüpunkt nennt fällige Meldungen, rot, sobald eine Frist verstrichen ist.

Grundlage sind die Angaben unter Einstellungen › **Firma** › **Steuer**:

- **Versteuerung:** **Soll** (nach vereinbarten Entgelten) oder **Ist** (nach vereinnahmten Entgelten).
- **Voranmeldung:** **monatlich**, **vierteljährlich** oder **keine, nur jährlich**.
- **Dauerfristverlängerung** (nur Deutschland): jede Voranmeldung einen Monat später. Bei monatlicher Voranmeldung
  dazu die **Sondervorauszahlung**; FilMaNH zieht sie in der Voranmeldung für Dezember ab (Kz 39).
- **Zusammenfassende Meldung:** **monatlich** oder **vierteljährlich**, sobald eine USt-IdNr. eingetragen ist. In
  Österreich folgt sie dem Zeitraum der UVA.
- **Fernverkauf in der EU:** Rechnungen an Privatkunden in anderen EU-Ländern mit der Steuer des Bestimmungslands
  (One-Stop-Shop).

Wann ein Betrag zählt:

- **Soll:** mit der Leistung (Leistungsdatum, bei einem Zeitraum dessen Ende, sonst Rechnungsdatum);
  Rechnungskorrekturen an ihrem Datum; Skonto, Nachlass und Forderungsausfall am Tag des Ausgleichs (§ 17 UStG).
  Anzahlungen zählen erst mit der Zahlung.
- **Ist:** mit dem Geld, auch bei Teilzahlungen; die Steuer rechnet FilMaNH aus der Zahlung heraus.
- Immer nach Rechnung bzw. Leistung: innergemeinschaftliche Lieferungen (Rechnungsdatum, spätestens Ende des Monats
  nach der Lieferung) und Leistungen an Unternehmen in anderen EU-Ländern.
- Belege in anderer Währung gehen mit ihrem Kurs in Euro ein.

#### Fristen

**Fristen** listet je Jahr alle Meldungen mit Zeitraum, Frist und Stand: **Läuft**, **Offen**, **Überfällig**,
**Nichts zu melden** (ZM und OSS ohne Umsätze), **Gemeldet am …** oder **Seit der Meldung geändert**. **Öffnen** oder
ein Doppelklick zeigt die Meldung. Die OSS-Meldung steht dort, sobald **Fernverkauf in der EU** an ist oder es im Jahr
Fernverkäufe gibt.

- **Voranmeldung Deutschland:** am 10. des Folgemonats, mit Dauerfristverlängerung einen Monat später; bei **keine,
  nur jährlich** am 31.07. des Folgejahres.
- **UVA Österreich:** am 15. des zweiten Monats nach dem Zeitraum.
- **Zusammenfassende Meldung:** in Deutschland am 25. des Folgemonats, in Österreich am Ende des Folgemonats.
- **OSS-Meldung:** am Ende des Monats nach dem Quartal.

Fällt eine Frist auf ein Wochenende oder einen bundesweiten Feiertag (Österreich: auch Karfreitag und 24.12.), gilt
der nächste Werktag – außer bei der OSS-Meldung.

Oben stehen Hinweise zu Grenzen, jeweils mit **Einstellungen**:

- **Kleinunternehmer:** Grenze überschritten – in Deutschland 25.000 € im Vorjahr oder 100.000 € im laufenden Jahr, in
  Österreich 55.000 € bzw. 60.500 € – oder im laufenden Jahr zu mehr als 80 % erreicht.
- **Ist-Versteuerung** bei mehr als 800.000 € Umsatz im Vorjahr (Österreich 110.000 €).
- **Voranmeldung monatlich:** in Deutschland bei mehr als 9.000 € Umsatzsteuer im Vorjahr, in Österreich bei mehr als
  100.000 € Umsatz. **Vierteljährlich** statt jährlich in Deutschland bei mehr als 2.000 €.
- **Zusammenfassende Meldung monatlich**, wenn die innergemeinschaftlichen Lieferungen im laufenden oder einem der
  vier vorigen Quartale 50.000 € übersteigen.
- **Fernverkäufe** über 10.000 €, solange **Fernverkauf in der EU** aus ist.

Kleinunternehmer sehen statt der Meldungen **Umsatz im Vorjahr** und **Umsatz in diesem Jahr** mit der jeweiligen
Grenze; Voranmeldung und Zusammenfassende Meldung entfallen.

In jeder Meldung steht oben die Frist. Ist der Zeitraum vorbei, hält **Als gemeldet vermerken …** mit **Übermittelt
am** und **Notiz** (z.B. Transferticket) fest, dass die Meldung abgegeben ist, und merkt sich ihre Werte. Ändern sie
sich danach, etwa durch eine Rechnung mit Leistungsdatum im Zeitraum oder eine Zahlung bei Ist-Versteuerung, steht
dort „Seit der Meldung geändert: bitte berichtigt melden“, in Deutschland mit „(Kz 10 = 1)“.
**Berichtigung vermerken …** hält die berichtigte Meldung fest, **Vermerk entfernen** (×) nimmt einen Vermerk zurück.

Nicht vermerkte Meldungen, deren Zeitraum vorbei ist, erscheinen in der Übersicht und am Menüpunkt, bis 45 Tage nach
der Frist; ebenso vermerkte, die sich seither geändert haben.

#### Voranmeldung

![Voranmeldung](bilder/55-voranmeldung.png)

Oben Jahr und Zeitraum; vorgegeben ist der zuletzt abgelaufene. Die Tabelle zeigt die Kennzahlen des Formulars mit
**Bemessungsgrundlage** und **Steuer**: Umsätze nach Steuersatz, steuerfreie und nicht steuerbare Umsätze, in
Deutschland zur Information **Darin: Minderung wegen Forderungsausfall** (Kz 50). Unter **Abziehbare Vorsteuer**
stehen Vorsteuer, innergemeinschaftliche Erwerbe und § 13b aus den Eingangsrechnungen ([Ausgaben](#ausgaben)). Unten
**Umsatzsteuer**, **Vorsteuer** und Kz 83 **Vorauszahlung** bzw. **Überschuss** (Österreich: KZ 095 **Zahllast**). In
Deutschland stehen die Bemessungsgrundlagen in vollen Euro, die Steuer zu Kz 81 und 86 rechnet FilMaNH wie das
Formular daraus; Österreich rechnet mit Cent.

Ein Klick auf eine Kennzahl zeigt die Buchungen dahinter: Datum, Beleg, Art (Rechnung, Zahlung, Skonto, Nachlass,
Forderungsausfall), Kunde, Betrag und Steuer; die Nummer öffnet den Beleg. Belege, die sich nicht auswerten lassen,
etwa in Fremdwährung ohne Kurs, stehen als Hinweis darunter.

- **Belegliste** sichert alle Buchungen des Zeitraums als CSV, mit Kennzahl, Steuerfall und Eingangsrechnungen.
- **PDF** sichert die Voranmeldung zum Übertragen und Ablegen: Kennzahlen, Ergebnis und darunter die Belege je
  Kennzahl, immer auf Deutsch.
- **Datei für FinanzOnline** (Österreich) sichert die UVA (U30) als XML zum Hochladen. Dafür braucht es unter
  Einstellungen › **Firma** die **Steuernummer** mit 9 Ziffern (Finanzamt und Steuernummer).

#### Zusammenfassende Meldung

**ZM** zeigt je USt-IdNr. und Art (**Innergemeinschaftliche Lieferung** oder **Sonstige Leistung**) die Summe in
vollen Euro, mit Kunde und Zahl der Belege. Bei monatlicher Meldung in Deutschland stehen sonstige Leistungen im
letzten Monat des Quartals, für das ganze Quartal. Unter einer Nummer steht, was fehlt: „USt-IdNr. fehlt.“, „USt-IdNr.
ungültig.“, „USt-IdNr. laut EU-Prüfung ungültig.“ oder „USt-IdNr. nicht geprüft.“ – geprüft wird beim Kunden mit
**Prüfen** ([Kunden](#kunden)).

**Datei für ELSTER** sichert die Meldung als CSV zum Hochladen in Mein ELSTER, in Österreich **Datei für
FinanzOnline** als XML (ohne österreichische UID-Nummern, mit Steuernummer wie oben).

#### OSS

Oben **Fernverkäufe im Vorjahr** und **Fernverkäufe in diesem Jahr** – netto, an Privatkunden in anderen EU-Ländern –
neben der **Lieferschwelle** von 10.000 €. Liegt ein Wert darüber und **Fernverkauf in der EU** ist aus, weist FilMaNH
darauf hin. Darunter die OSS-Meldung des Quartals je **Land** und **Steuersatz** mit **Bemessungsgrundlage** und
**Steuer**; **CSV** sichert sie zum Übertragen ins Portal (Deutschland: BZSt, Österreich: FinanzOnline). In der
Voranmeldung stehen diese Umsätze unter Kz 45.

### Archiv

![Archiv](bilder/56-archiv.png)

Steuer › **Archiv** sammelt, was Betriebsprüfung und Aufbewahrung brauchen.

**Datenträgerüberlassung** (§ 147 Abs. 6 AO): Zeitraum über die Knöpfe (Vorjahr, die drei Vorjahre, dieses Jahr,
**Alle**) oder mit **Von** und **Bis**, vorgegeben ist das Vorjahr. **Exportieren …** sichert ein ZIP nach dem
Beschreibungsstandard der Finanzverwaltung: `index.xml` mit DTD und 13 Tabellen als CSV – Belege, Positionen,
Umsatzsteuer, Verlauf, Zahlungen, Mahnungen, Kunden, Eingangsrechnungen mit Positionen und Zahlungen, Lieferanten,
Kontoumsätze und Nummernkreise. Belege zählen nach Belegdatum, Zahlungen und Mahnungen nach ihrem Datum. Prüfprogramme
wie IDEA lesen das ZIP ein. Danach steht da, wie viele Datensätze jede Tabelle hat.

**Verfahrensdokumentation:** ein vorbefüllter Entwurf aus Firmendaten, Nummernkreisen und Einstellungen – Abläufe,
Unveränderbarkeit, Protokolle, Datensicherung, Aufbewahrung und internes Kontrollsystem, immer auf Deutsch. **PDF …**
setzt ihn in deinen Briefbogen, **Text (Markdown) …** sichert ihn zum Weiterschreiben. Stellen in eckigen Klammern
ergänzt du selbst.

**Alle Verkaufsdaten:** **Exportieren …** sichert ein ZIP mit allen Daten des Verkaufs als JSON (Firma, Kunden,
Artikel, Belege, Aufträge, Zahlungen, Eingangsrechnungen, Kontoumsätze, Steuermeldungen und mehr) und allen Dateien:
ausgestellte Belege, Mahnungen, Eingangsrechnungen im Original und Dateien der Aufträge. `LIESMICH.txt` beschreibt den
Aufbau.

**Aufbewahrung** zeigt je Art **Aufbewahrungsfrist**, **Grundlage**, **Anzahl**, die älteste Unterlage, wie viele
abgelaufen sind (**Frist abgelaufen**) und das **Nächste Fristende**:

- **Deutschland:** 8 Jahre für Rechnungen, Rechnungskorrekturen, Eingangsrechnungen und Kontoauszüge, 6 Jahre für
  Angebote, Auftragsbestätigungen, Proformarechnungen und Mahnungen, 10 Jahre für die Verfahrensdokumentation;
  Lieferscheine ohne Frist.
- **Österreich:** alles 7 Jahre (§ 132 BAO).

Die Frist beginnt mit dem Ende des Kalenderjahres und endet nicht, solange die Festsetzungsfrist läuft. FilMaNH löscht
nichts von selbst.

**Kunden mit abgelaufenen Fristen** listet Kunden, deren Belege alle nicht mehr aufzubewahren sind, mit
**Aufzubewahren bis**; gesperrte sind markiert. Ihre personenbezogenen Daten sind dann zu löschen (Art. 17 DSGVO),
sofern nichts dagegen spricht: **Anonymisieren …** öffnet den Kunden ([Kunden](#kunden)).

### Für das Steuerbüro

**Für das Steuerbüro …** (Knopf oben in **Rechnungen**): **Letztes Quartal**, dieses oder letztes Jahr oder ein
Zeitraum mit **Von** und **Bis**. **Sichern …** schreibt eine ZIP-Datei mit allen ausgestellten Belegen des Zeitraums
als PDF, nach Belegart in Ordnern, den Mahnungen im Ordner `Mahnungen`, den Eingangsrechnungen des Zeitraums
unverändert im Ordner `Eingangsrechnungen` und diesen Listen:

- `Belege.csv`: Art, Nummer, Datum, Leistungszeitraum, Fälligkeit, Kunde mit Nummer, Land und USt-IdNr., Steuerfall,
  Bezug (z.B. die Rechnung einer Korrektur), Beträge, Bezahlt, Status, Datei und Prüfsumme. Mahnungen stehen dort mit
  der Rechnung als Bezug, ohne Beträge.
- `Umsatzsteuer.csv`: Netto und Umsatzsteuer je Steuersatz aus Rechnungen und Rechnungskorrekturen, Korrekturen
  negativ.
- `Eingangsrechnungen.csv` (wenn es welche gibt): eigene Nummer und Rechnungsnummer, Datum, Lieferant mit USt-IdNr.
  und Land, Kategorie, Steuerfall, Beträge in der Währung der Rechnung und in Euro, Bezahlt, Offen, Stand und
  Fälligkeit.

Firmen in Deutschland legen mit **DATEV-Buchungsstapel** den Ordner `DATEV` zum Einlesen in DATEV bei. Die Angaben
kommen vom Steuerbüro und bleiben gespeichert:

- **Beraternummer**, **Mandantennummer**, **Kontenrahmen** (SKR 03 oder SKR 04), **Wirtschaftsjahr beginnt**.
- **Debitoren**: **Ein Sammelkonto** für alle Kunden (Vorgabe 10000) oder **Ein Konto je Kunde**. Dann ist das Konto
  die Zahl unter **Konto + Kundennummer** plus die Ziffern am Ende der Kundennummer (K-1001 → 11001); Belege ohne
  Kundennummer gehen auf die Zahl selbst. Dazu kommt `EXTF_Debitoren.csv` mit Namen, Anschrift und USt-IdNr.
- Kreditoren für Eingangsrechnungen folgen derselben Wahl: **Kreditoren: Sammelkonto** (Vorgabe 70000) oder
  **Kreditoren: Konto + Lieferantennummer** plus die Ziffern am Ende der Lieferantennummer, dann mit
  `EXTF_Kreditoren.csv` (Namen, Anschrift, USt-IdNr. und Bankverbindung).
- **Konten**: **Sachkontenlänge** und abweichende Konten, darunter eigene für **Eingangsrechnungen**. Leer gilt das
  Konto des Kontenrahmens (grau im Feld); für 0 % Umsatzsteuer gibt es keine Vorgabe.

`EXTF_Buchungsstapel_….csv` enthält je Rechnung und Steuersatz eine Buchung, brutto auf das Erlöskonto (DATEV rechnet
die Umsatzsteuer heraus): Debitor im Soll, bei Korrekturen im Haben, bar Bezahltes auf **Kasse**.
Innergemeinschaftliche Lieferungen und Leistungen an Unternehmen in der EU tragen die USt-IdNr. des Kunden,
Fernverkäufe (OSS) Bestimmungsland und Steuersatz. Eine Schlussrechnung bucht nur den Rest; die Anzahlungen stehen mit
ihren eigenen Rechnungen im Stapel.

Nachlass und Forderungsausfall im Zeitraum bucht FilMaNH immer, auf Erlösschmälerungen bzw. Forderungsverluste.
Zahlungen, Skonto und Bankgebühren kommen nur mit **Zahlungen, Skonto und Bankgebühren mitbuchen** dazu, auch zu
Rechnungen aus früheren Zeiträumen, mit **Bank**, **Kasse** oder **PayPal** als Geldkonto; sonst bucht sie das
Steuerbüro aus den Kontoauszügen.

Eingangsrechnungen mit Datum im Zeitraum gehen brutto mit dem Kreditor im Haben auf das Konto ihrer Kategorie, die
Vorsteuer über den BU-Schlüssel (9 für 19 %, 8 für 7 %); Erwerb, § 13b und Einfuhrumsatzsteuer auf eigene Konten, für
Kleinunternehmer brutto ohne Vorsteuer. Stornierte bleiben weg. Ein Nachlass mindert den Aufwand immer; Zahlungen an
Lieferanten und Skonto kommen nur mit **Zahlungen, Skonto und Bankgebühren mitbuchen** dazu.

Der Stapel ist nicht festgeschrieben; das übernimmt die Kanzlei nach der Prüfung. Reicht der Zeitraum über zwei
Wirtschaftsjahre, gibt es je Jahr eine Datei. Belege in anderer Währung als Euro stehen mit Währung, Kurs und
Euro-Betrag im Stapel; fehlt einem der Kurs, bricht das Sichern mit einem Hinweis ab.

## 15. Einstellungen

**Einstellungen** steht in der Seitenleiste unter **Einkauf**, am Mac auch im Menü FilMaNH (⌘,).

**Allgemein:** **Darstellung** (System, Hell, Dunkel), **Farben** (**Bunt** oder **Neutral**: Symbole und Karten ohne eigene Farbe), **Sprache** (wie das System, Deutsch,
English, Español, Français, Italiano, Nederlands, Polski; spricht das System keine davon, Englisch), **Beim Schließen
weiterlaufen**, **Mit dem Rechner starten** (empfohlen), **Mitteilungen** (Druck fertig, Spule reicht nicht, neue
Spule erkannt), **Töne** (Druck fertig, Abbruch oder Fehler am Drucker) mit **Lautstärke**; für
**Fertig** und **Fehler** lässt sich per **Datei wählen …** ein eigener Ton nehmen (MP3, WAV, AIFF, M4A, FLAC oder OGG,
höchstens 15 Sekunden), **Standard** nimmt wieder den eingebauten, ▶ spielt zur Probe.

**Drucker:** verbundene Drucker mit Modell, Adresse und Zustand; **Entfernen** nimmt einen heraus. **Im Netzwerk
suchen** findet weitere Drucker, auf Wunsch auch in einem anderen Netz (**auch in Netz**); einen schon eingerichteten
Drucker unter neuer Adresse übernimmt **Neue Adresse übernehmen**. Oder per IP-Adresse mit Name, Zugangscode und auf
Wunsch gleich mit **Kaufpreis** hinzufügen. Ist der Drucker schon eingerichtet, heißt der Knopf **Aktualisieren**: Er
übernimmt neue Adresse und neuen Zugangscode, die Zuordnungen bleiben.
**Druckstunden bisher:** je Drucker der Wert vom Display. Die Druckstunden gesamt (Übersicht, Seite des
Druckers) sind dieser Wert plus die danach erfassten Drucke; ohne Wert nur die von FilMaNH erfassten.

**Innenlicht:** je Drucker **Nach dem Druck ausschalten** – nie, sofort oder nach 1, 5, 10 oder 30 Minuten. Das gilt
nur für einen fertigen Druck; nach einem Abbruch oder Fehler bleibt das Licht an. Beginnt in der Wartezeit ein neuer
Druck oder schaltet jemand das Licht, bleibt es, wie es ist. **Beim Druckstart an** schaltet das Licht zu Beginn jedes
Drucks ein. Beides nur, solange FilMaNH läuft und mit dem Drucker verbunden ist.

**Druckplan**: In der **Ruhezeit** beginnt kein geplanter Druck (ab Werk 22 bis 7 Uhr, abschaltbar). **Zeit zum
Wechseln** ist die Pause zwischen zwei Drucken, ab Werk 15 Minuten. Siehe [Druckplan](#8-druckplan).

![Drucker-Einstellungen](bilder/22-einst-drucker.png)

**Kosten:** Währung, Mehrwertsteuer und ob Preise **Brutto** oder **Netto** angezeigt werden. Alle Beträge auf dieser
Seite werden so angezeigt und eingegeben; intern rechnet FilMaNH netto. Die Mehrwertsteuer gilt für Strom,
Anschaffung, Verkaufspreis und neue Spulen; jede Spule behält ihren Satz. Gebuchte Drucke behalten für den Strom Satz und Währung vom Buchen. Bei einer neuen Installation sind Währung
und Mehrwertsteuer nach dem Land des Systems vorbelegt (USA und Kanada 0 %, weil die Umsatzsteuer dort je nach Staat
bzw. Provinz verschieden ist; für ein Land, das FilMaNH nicht kennt, Euro und 0 %; ganz ohne Land Euro und 19 %).

- **Strom:** **Strompreis** je kWh und die Leistung jedes Druckers. Ohne eigene Leistung nimmt FilMaNH Bambus
  gemessenen Durchschnitt für das Modell und das Material des Drucks (z.B. A1 mini mit PLA 80 W, P2S 200 W) – nicht
  die Höchstleistung, die der Drucker nur kurz beim Aufheizen braucht. Gibt es keinen Messwert (z.B. Snapmaker U1), steht **Leistung fehlt** beim Drucker und in den Kosten seiner Drucke. Strom zählt die ganze Dauer eines Drucks, auch Pausen.
- **Anschaffung der Drucker:** je Drucker **Kaufpreis** und **Nutzungsdauer** (Vorgabe 5.000 Druckstunden); daneben
  steht, was das **je Druckstunde** ausmacht (z.B. 799 € über 5.000 h = 0,16 €). Dieser Betrag mal der Druckzeit (ohne Pausen) kommt zu jedem gebuchten Druck, auch zu älteren, immer mit dem aktuellen Kaufpreis. Ist **In die Kosten einrechnen** aus, zählt die
  Anschaffung nirgends mit.
- **Verkaufspreis:** **Stundensatz für deine Arbeit**, Vorgabe für den **Aufschlag** (je Projekt änderbar) und
  **Zuschlag für Fehldrucke** – für den Preisrechner in Projekten, Drucken und Druckdatei prüfen. Der Stundensatz
  zählt nur für die **Arbeitszeit**, die du dort einträgst, nie für die Druckzeit.

![Kosten](bilder/23-einst-kosten.png)

**Firma:** Absender, Briefkopf, Nummern und Vorgaben für Angebote und Rechnungen, siehe [Verkauf](#14-verkauf).

**E-Mail:** Postfach und Absender für den Versand von Belegen und Mahnungen, siehe [E-Mail](#e-mail).

**Erfassung:** Grenze für „fast leer“, Korrektur aus Wiegungen lernen, Feuchte in der Auswertung, Bambu-Spulen mit RFID automatisch anlegen,
Druckdateien aufbewahren (Datei und Bild, oder nur Bild), Zeitraffer herunterladen und wie viel Platz Druckdateien
und Zeitraffer höchstens belegen.

![Erfassung](bilder/24-einst-erfassung.png)

- **Zeitraffer herunterladen:** einmal nach dem Druck, sobald der Drucker ihn fertig geschrieben hat. Foto,
  Abspielen und Speichern brauchen dann den Drucker nicht mehr.
- **Druckdateien aus dem Slicer übernehmen:** Druckst du aus Bambu Studio oder OrcaSlicer auf diesem Rechner, legt der
  Slicer die Druckdatei kurz ab, und FilMaNH übernimmt sie. So wird auch gebucht, wenn der Drucker die Datei nicht
  herausgibt. Einzurichten ist nichts.
- **Feuchte in der Auswertung:** zeigt in der Auswertung „Feuchte und Fehldrucke“. Die Feuchte beim Druckstart
  hält FilMaNH immer fest, auch wenn der Schalter aus ist.

**Handy:** Koppeln mit der FilMaNH-App für iPhone oder Android (die iPhone-App erscheint demnächst im App Store).
**QR-Code zeigen** öffnet das Koppeln: In der App **Mit Rechner koppeln** antippen und den Code scannen. Es lassen sich
beliebig viele Handys koppeln; jedes steht unter **Gekoppelte Geräte** und lässt sich dort wieder **Entfernen**. Die
Verbindung bleibt im Heimnetz und ist verschlüsselt. Beim ersten Koppeln fragen macOS bzw. Windows, ob FilMaNH
Verbindungen annehmen darf: **Erlauben** (unter Windows für private Netzwerke). Unter Windows zeigt die Zeile
**Windows-Firewall**, ob die Handy-App durchkommt; sonst richtet **Freigeben** das ein.

Solange kein Handy gekoppelt ist, steht unten in der Seitenleiste **Handy-App**: Ein Klick zeigt, was die Apps können,
mit QR-Code zum Laden der Android-App. **Ausblenden** entfernt den Hinweis.

![Handy](bilder/28-einst-iphone.png)

![Handy koppeln](bilder/29-iphone-koppeln.png)

Was die Apps können, steht in den Handbüchern für [iPhone](iphone.md) und [Android](android.md).

**Station:** Koppeln mit der FilMaNH Station, einem Touch-Display mit Waage und Etikettendrucker neben den Druckern
([Image und Gehäuse](https://github.com/NikolausH76/FilMaNH-Station)). **Station erlauben** einschalten, dann an der Station den Rechner wählen. Rechner und Station
zeigen denselben sechsstelligen Code; stimmt er, im Fenster **Station koppeln** auf **Erlauben** klicken. Gekoppelte
Stationen stehen unter **Gekoppelte Stationen** und lassen sich dort **Entfernen**. Die Station braucht kein Handy und
wird unabhängig davon erlaubt. Unter Windows zeigt die Zeile **Windows-Firewall**, ob die Station den Rechner findet;
sonst richtet **Freigeben** das ein. Was die Station kann, steht im [Handbuch für die Station](station.md).

![Station](bilder/30-einst-station.png)

![Station koppeln](bilder/31-station-koppeln.png)

**Hauptgerät:** Eine FilMaNH Station, die allein arbeitet, kann das Hauptgerät sein. Sie verbindet dann die Drucker
und führt den Bestand; dieser Rechner zeigt ihn nur an und bringt ihr die Druckdateien aus Bambu Studio und
OrcaSlicer. **Station suchen** findet sie im Heimnetz, **Koppeln** zeigt einen Code, den du an der Station erlaubst. Wird sie
nicht gefunden, etwa in einem anderen Netzbereich, ihre **IP-Adresse** eintragen (sie steht im Router) und auf
**Suchen** klicken.

Eine neue Station ohne Bildschirm steht dort als **neu, ohne Display**. **Einrichten** koppelt sie ohne Code und fragt
dann nach dem Übertragen der Daten, siehe [Station ohne Display](station.md#ohne-display).

Ist eine Station gekoppelt, stehen darunter ihr **Netzwerk** mit **WLAN wählen …**, **Sprache**, **Land und Zeitzone**,
ihre Version mit **Aktualisieren** und die Knöpfe **Neu starten** und **Ausschalten**, auch bei einer Station mit
Display (ab Station 0.9.5).

- **Übertragen …** schickt alle Daten dieses Rechners auf die Station: Bestand, Drucke mit ihren Druckordnern (ohne
  Zeitraffer-Videos), Fotos, Filament-Katalog und Zugangscodes. Erst wenn die Station die Übernahme bestätigt, startet
  FilMaNH neu, und die Station ist das Hauptgerät. Dieser Rechner kann danach alles wie vorher: Was du
  hier änderst, führt die Station aus. Handys koppelst du hier oder an der Station, sie verbinden sich mit der
  Station. Live-Bild und Mitteilungen kommen dann über die Station, Kosten und „fast leer“ gelten wie dort; ist die
  Station nicht erreichbar oder hat sie eine andere Version, steht das oben. Ist sie neuer, führt **Aktualisieren** daneben
  zum Update von FilMaNH auf diesem Rechner.
- Ist die Station aus, verbindet dieser Rechner die Drucker nach etwa 15 Sekunden selbst: Du siehst den laufenden Druck
  und das Live-Bild, mehr geht ohne Station nicht. Gespeichert und gebucht wird dabei nichts; ist die Station wieder da,
  kommt alles wieder von ihr. Die Zugangscodes dafür holt sich der Rechner, solange beide verbunden sind.
- **Zurückholen …** macht diesen Rechner wieder zum Hauptgerät: Alle Daten der Station kommen hierher, auch die
  Zeitraffer-Videos, FilMaNH startet neu, und die Station arbeitet wieder mit diesem Rechner, ohne neues Koppeln.
- **Zurückholen und entkoppeln …** macht dasselbe, die Station wird danach aber nicht mehr verwendet: Sie ist entkoppelt
  und erfasst nichts mehr.
- Ist die Station nicht mehr da, arbeitet **Ohne Station weiterarbeiten** mit ihrem letzten Stand weiter, den dieser
  Rechner alle 30 Sekunden mitgeschrieben hat. Fotos und Zeitraffer der Drucke seit der Übertragung bleiben auf der
  Station.

Einstellungen wie Sprache, Zeitraffer oder Autostart bleiben bei jedem Gerät; Preise und Kosten wandern mit.

**Daten:**

- **Sicherung:** täglich automatisch, die letzten 14 Stände; **Jetzt sichern** legt sofort eine an, **Ordner öffnen**
  zeigt sie. **Wiederherstellen …** holt einen Stand zurück, FilMaNH startet dann neu.
- **Export** aller Daten als JSON; **Import** ersetzt die aktuellen Daten, sie bleiben als Sicherung erhalten.
- Fehlen in einer Sicherung oder einem Import Belege, die schon ausgestellt sind (etwa weil die Sicherung älter ist),
  nennt FilMaNH sie unter **Ausgestellte Belege fehlen**. **Trotzdem zurückspielen** setzt den Stand zurück; die
  Nummern der fehlenden Belege werden danach nicht noch einmal vergeben, und die Nummernkreise vermerken die Lücke.
- **Druckverlauf** als CSV mit allen Kosten, netto und brutto; **Datenordner** › **Öffnen** zeigt den Ordner der App.
- Sicherung und Export enthalten die Datenbank: Spulen, Buchungen, Drucke und Einstellungen – nicht Fotos,
  Druckdateien, 3D-Ansichten, Zeitraffer und Quelldateien. Die liegen im Datenordner (`drucke`, `fotos`, `modelle`);
  wer umzieht, kopiert ihn mit.
- Die Sicherungen liegen ebenfalls im Datenordner, also auf derselben Platte. **Zweiter Ordner** › **Ordner wählen
  …** kopiert jede Sicherung zusätzlich an einen zweiten Ort – eine andere Platte, einen Stick oder einen
  Cloud-Ordner; auch dort bleiben die letzten 14 Stände. Ist der Ordner gerade nicht erreichbar, meldet FilMaNH das
  und holt die Kopien später nach. Stände, die es nur dort gibt, stehen mit in der Liste und lassen sich
  wiederherstellen – etwa nach einer Neuinstallation.
- Ist eine Station Hauptgerät, zeigt **Sicherung** ihre Sicherungen auf der SD-Karte und einem gesteckten USB-Stick.
  **Jetzt sichern** und **Wiederherstellen …** wirken dort, zum Wiederherstellen startet die Station neu; auch
  **Import** ersetzt ihre Daten. **Kopien an diesem Rechner** sind die täglichen Sicherungen ihres Stands auf diesem
  Rechner.
- **Spoolman** verbindet FilMaNH dauerhaft mit einem Spoolman-Server: Adresse eingeben, **Prüfen** zeigt, was in
  welche Richtung dazukommt, **Verbinden** sichert und gleicht ab. Danach gleicht das Hauptgerät jede Minute ab, auf
  Klick mit **Jetzt abgleichen** sofort:
  - Neue Spulen kommen auf die andere Seite, mit Filament und Hersteller. In Spoolman steht die Nummer aus FilMaNH im
    Feld **FilMaNH**.
  - Verbrauch geht in beide Richtungen: Drucke aus FilMaNH nach Spoolman, was andere Drucker oder Programme in Spoolman
    abbuchen, nach FilMaNH (im Verlauf der Spule **Aus Spoolman**).
  - Lagerort, Charge, Notiz, aufgebraucht und NFC-Aufkleber gleichen sich ebenso ab. Ändern sich beide Seiten
    zugleich, gilt FilMaNH.
  - Löschst du in FilMaNH eine Spule, verschwindet sie auch in Spoolman, wenn FilMaNH sie dort angelegt hat und dort
    seitdem nichts davon verbraucht wurde. Sonst bleibt sie dort stehen. In Spoolman gelöschte Spulen bleiben in
    FilMaNH.
  - Spulen mit anderem Durchmesser als 1,75 mm bleiben in Spoolman.
  - **Trennen** beendet den Abgleich; was bis zum erneuten Verbinden geschieht, kommt dann nach.
- **Aus Spoolman übernehmen** liest Spulen aus einem Spoolman-Server (Adresse eingeben, **Prüfen**) oder einer
  Spoolman-Exportdatei (**Datei …**). Erst steht da, was gefunden wurde, dann übernimmt ein zweiter Klick die neuen
  Spulen. Archivierte und Spulen mit anderem Durchmesser als 1,75 mm bleiben außen vor; ein erneuter Import legt
  nichts doppelt an.

![Daten](bilder/25-einst-daten.png)

**Über FilMaNH:** Version, Filament-Katalog mit Stand (**Aktualisieren** lädt den neuesten), Updates, **Diagnose ›
Kopieren** (für die Hilfe, ohne Seriennummern, Adressen und Codes), Lizenzen.
**GitHub › Öffnen** führt zur Projektseite, **Weiterempfehlen › Link kopieren** legt ihren Link in die Zwischenablage – zum Teilen, wo du willst. **Unterstützen › Öffnen** führt zur Ko-fi-Seite: FilMaNH bleibt kostenlos, wer mag, spendiert einen Kaffee.

![Über FilMaNH](bilder/26-einst-ueber.png)

**Updates:** Mit **Automatisch nach Updates suchen** (ab Werk an) sucht FilMaNH stündlich nach einer neuen Version;
**Nach Updates suchen** sucht sofort. Gibt es eine, steht **Update …** in der Seitenleiste und unter **Neu in …**,
was sich ändert. **Updates im Hintergrund laden** (ab Werk an) lädt sie schon vorher: Dann wird sie beim nächsten Start
von FilMaNH installiert oder sofort mit **Version … installieren**. Ist der Schalter aus, wird nur auf diesen Klick
geladen und installiert. Jedes Update wird vorher auf seine Echtheit geprüft.
Der Filament-Katalog frischt sich dabei von selbst auf, sobald er eine Woche alt ist.

**Hilfe:** dieses Handbuch in der Sprache der App, dazu die Handbücher der Handy-Apps, mit Suche über alle Kapitel.
**F1** öffnet es von überall. Unter **Tour** startet **Ganze Tour** die Tour von vorn, ein Kapitel daneben mitten
darin; ebenso **Tour starten** in der Befehlspalette.

## 16. Im Hintergrund

Das Fenster zu schließen beendet FilMaNH nicht – Drucke werden weiter verfolgt (Einstellungen › Allgemein ›
**Beim Schließen weiterlaufen**, ab Werk an).

- **macOS:** Symbol oben rechts in der Menüleiste. Während eines Drucks zeigt es eine Spule in der Farbe des
  Filaments, das gerade gedruckt wird, daneben den Fortschritt; drucken mehrere Drucker, steht je Drucker eine Spule
  da, die Prozente in derselben Reihenfolge. Ganz beenden mit ⌘Q oder **Beenden** im Menü des Symbols.
- **Windows:** Symbol unten rechts im Infobereich, während eines Drucks in der Farbe des Filaments (je Drucker eine
  Spule); der Tooltip nennt alle Drucker mit Fortschritt. Windows 11 legt neue Symbole zunächst unter den Pfeil **^**; von
  dort lässt es sich auf die Taskleiste ziehen. Ganz beenden mit **Beenden** im Menü des Symbols (Rechtsklick).

Mit **Mit dem Rechner starten** (Einstellungen › Allgemein) läuft FilMaNH nach dem Hochfahren gleich im Hintergrund.

## 17. Tastatur und Scanner

![Befehle](bilder/27-befehle.png)

- **⌘K** (Mac) bzw. **Strg+K** (Windows): Suche nach Spulen, Druckern, Drucken, Modellen, Kunden, Artikeln,
  Aufträgen, Serienrechnungen, Belegen und Befehlen, etwa **Neuer Auftrag**, **Mahnlauf** oder **Steuer**.
- In **Kunden**, **Artikel**, **Aufträge**, **Angebote** und **Rechnungen**: **⌘F** bzw. **Strg+F** sucht, **⌘N** bzw.
  **Strg+N** legt neu an, Pfeiltasten wählen, Enter öffnet, der Rechtsklick zeigt das Kontextmenü. In **Ausgaben** legt
  **⌘N** bzw. **Strg+N** eine Eingangsrechnung an.
- **F1**: [Hilfe](#15-einstellungen).
- **⌘[** oder **⌘←** (Mac) bzw. **Alt+←** (Windows), die Zurück-Taste der Maus oder der Pfeil vor dem Titel: einen
  Schritt zurück auf dem Weg, den man gekommen ist; **⌘]** bzw. **Alt+→** oder die Vor-Taste der Maus wieder vor.
- Eine `.gcode.3mf` auf das Fenster ziehen: Druckdatei prüfen. Bilder auf einen Druck oder ein Projekt ziehen: als
  Fotos hinzufügen. Dateien auf ein Modell ziehen: als Quelldateien anhängen.
- Ein Barcodescanner, der den QR-Code eines FilMaNH-Etiketts liest, öffnet direkt die Spule.
- Der QR-Code vom Etikett eines Artikels und seine EAN öffnen den [Artikel](#bestand-und-lagerplatz).
- Scannt er die EAN einer Spule oder ihres Kartons, öffnet sich **Neue Spule** – bei einer bekannten EAN mit dem
  Filament schon gewählt.

## 18. Daten und Datenschutz

- Alle Daten liegen auf deinem Rechner, auch Druckdateien, Fotos und Zeitraffer, im Datenordner der App
  (Einstellungen › Daten › **Datenordner** › **Öffnen**).
- Mit **Druckdateien aus dem Slicer übernehmen** liest FilMaNH die Druckdateien, die Bambu Studio und OrcaSlicer beim
  Drucken auf diesem Rechner ablegen – nichts sonst.
- Kein Konto, keine Cloud. FilMaNH liest die Drucker aus. Es schaltet nur das Innenlicht, auf Klick oder nach deiner
  Einstellung, und bei manchen Druckern die Kamera für **Live**. Auf dem Speicher eines Druckers löscht es nur Dateien, die du
  unter **Speicher** auswählst und bestätigst. Zugangscodes und Mail-Passwörter liegen im
  Schlüsselbund des Systems.
- Das Kamerabild (**Live**) kommt nur auf Klick direkt vom Drucker ins Fenster und wird nicht gespeichert.
- Solange ein Handy gekoppelt ist oder der QR-Code zum Koppeln offen ist, nimmt FilMaNH im lokalen Netzwerk
  verschlüsselte Verbindungen an (Port 47474, ist er belegt, einer der nächsten neun); Daten bekommen nur gekoppelte
  Handys. Ist kein Handy mehr gekoppelt, geht der Dienst nach wenigen Minuten aus. Ins Internet geht dabei nichts.
- Ist **Station erlauben** an, läuft dieser Dienst auch für Stationen, und FilMaNH antwortet im lokalen Netzwerk auf
  die Suche einer Station (UDP, Port 47474). Daten bekommen nur gekoppelte Stationen.
- Ist eine Station Hauptgerät, gehen die Daten samt Zugangscodes über die gekoppelte, verschlüsselte Verbindung auf
  sie, und dieser Rechner holt alle 30 Sekunden ihren Bestand. Die Zugangscodes holt er ebenfalls; sie liegen in seinem
  Schlüsselbund.
- Ins Internet geht FilMaNH nur für die Update-Suche, die Katalog-Aktualisierung, einen
  Spoolman-Import, wenn du einen startest, die Spoolman-Verbindung, wenn du eine einrichtest (nur zur eingegebenen
  Adresse), für E-Mails, wenn du ein Postfach einrichtest (nur zu deinem Mailanbieter), für die USt-IdNr. eines Kunden, wenn du auf **Prüfen** klickst (sie und deine eigene gehen an den
  EU-Dienst VIES), und für einen Shop-Link, wenn du einen einfügst oder mit dem Handy scannst (dann ruft FilMaNH genau
  diese Seite ab – nie eine Adresse im eigenen Netzwerk).

Die vollständige Datenschutzerklärung für Programm und Apps: [DATENSCHUTZ.md](../DATENSCHUTZ.md).

## 19. Häufige Fragen

**Der Drucker wird nicht gefunden.** Drucker eingeschaltet und im selben Netzwerk? Liegt er in einem anderen Netz,
unter Einstellungen › Drucker das Netz („auch in Netz“) oder die IP-Adresse eingeben. Ist schon ein Drucker aus
diesem Netz eingerichtet, sucht FilMaNH dort von selbst mit.

**Bei einem Drucker steht „verbinde …“, obwohl er an ist.** Drucker nehmen nur wenige direkte Verbindungen aus dem
Netzwerk gleichzeitig an. Dazu zählen auch Bambu Studio oder OrcaSlicer (wenn sie direkt mit dem Drucker verbunden
sind), Home Assistant und ähnliche Programme – die Bambu-Handy-App nicht, sie läuft über Bambus Cloud. FilMaNH
versucht es selbst weiter und holt den Druck nach, sobald es wieder verbunden ist; der Druck wird dadurch nicht
gestört. Bleibt es dabei, ein anderes verbundenes Programm schließen oder die Firmware des Druckers aktualisieren.

**„macOS verweigert FilMaNH den Zugriff aufs lokale Netzwerk“.** Systemeinstellungen › Datenschutz & Sicherheit ›
**Lokales Netzwerk**: FilMaNH einschalten (der Knopf **Systemeinstellungen öffnen** in der Übersicht und beim
Hinzufügen eines Druckers führt hin), dann FilMaNH neu starten. Ist es schon an, einmal aus- und wieder einschalten.

**Der Drucker hat eine neue IP-Adresse bekommen.** Ist ein Drucker einige Minuten nicht erreichbar, sucht FilMaNH ihn
selbst im Netz und verbindet sich unter der neuen Adresse. Klappt das nicht: unter Einstellungen › Drucker **Im
Netzwerk suchen** und **Neue Adresse übernehmen** oder die neue IP-Adresse eingeben und **Aktualisieren** – Name,
Zuordnungen und Verlauf bleiben erhalten.

**„Zugangscode falsch“.** Der Code am Drucker hat sich geändert (z.B. nach einem Zurücksetzen). Unter Einstellungen ›
Drucker die IP-Adresse und den neuen Code eingeben und **Aktualisieren** – Zuordnungen und Verlauf bleiben.

**Muss ich am Drucker den LAN-Modus oder Entwicklermodus einschalten?** Nein. Nur für das Video unter **Live** muss
**LAN Mode Liveview** an sein (siehe [Drucker](#6-drucker)). Anycubic, Flashforge und der Elegoo Centauri Carbon 2
brauchen den LAN-Modus (siehe [Weitere Drucker](#weitere-drucker-experimentell)).

**Live zeigt kein Bild.** „Video über LAN ist am Drucker aus“: am Drucker **LAN Mode Liveview** einschalten.
„Kamera belegt“: andere Live-Ansichten schließen, etwa in Bambu Studio. Liegt eine Firewall zwischen Rechner und
Drucker, müssen die Ports 322 bzw. 6000 offen sein.

**Der Bestand stimmt nicht.** Spule wiegen. Mit der Zeit lernt FilMaNH aus den Wiegungen und rechnet genauer.

**Bei den Kosten steht „Preis fehlt“.** Eine Spule des Drucks hat keinen Preis. Unter Spule › Bearbeiten eintragen;
die Kosten schon gebuchter Drucke rechnet FilMaNH dann nach.

**Der Rechner war während eines Drucks aus oder hat geschlafen.** FilMaNH holt den Druck beim Aufwachen bzw. nächsten
Start nach und bucht ihn – auch wenn der Drucker inzwischen aus ist.

**Wie bekomme ich ein Foto vom fertigen Teil?** Beim Senden des Drucks in Bambu Studio den Zeitraffer einschalten –
das gilt für jeden Druck einzeln (**Druckplatte drucken › Zeitraffer**).
Zeichnet der Drucker mit der Kamera auf, kommt das Foto auch ohne Zeitraffer. Sonst eigene Fotos im Druck
hinzufügen.

**Etwas funktioniert nicht.** Auf GitHub unter [Issues](https://github.com/NikolausH76/FilMaNH/issues/new/choose) das
Formular **Fehler melden / Report a bug** ausfüllen. Hilfreich ist die Diagnose: in der App unter Einstellungen ›
Über FilMaNH › **Diagnose** › **Kopieren**, dann in das Formular einfügen – ohne Seriennummern, Adressen und Codes.
Am besten gleich, nachdem es passiert ist: Die Diagnose zeigt, was die Drucker zuletzt gemeldet haben und was FilMaNH
daraus gemacht hat (Druck angelegt, beendet, gebucht), dazu das Ende des Fehlerprotokolls. Auch darin stehen keine
Seriennummern, Adressen und Namen von Drucken. Ist die Station das Hauptgerät, kommt ihr Teil von dort. Die Protokolle
selbst liegen als `ablauf.log` und `fehlerprotokoll.log` im Datenordner.

---

© 2026 N. Hass. FilMaNH ist ein unabhängiges Projekt und mit keinem Druckerhersteller verbunden.
