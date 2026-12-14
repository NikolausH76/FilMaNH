# FilMaNH – Handbuch

*Deutsch · [English](../handbook/README.md) · [iPhone-App](iphone.md) · [Android-App](android.md) · [Station](station.md)*

FilMaNH verwaltet deine Filamentspulen und bucht den Verbrauch jedes Drucks automatisch ab. Das Programm läuft
lokal auf deinem Rechner und liest die Drucker im Netzwerk aus (Bambu Lab, Snapmaker U1, experimentell auch Klipper, Creality und Prusa); auf einem Drucker löscht es nur Dateien,
wenn du es bestätigst.

1. [Installation](#1-installation)
2. [Ersteinrichtung](#2-ersteinrichtung)
3. [So arbeitet FilMaNH](#3-so-arbeitet-filmanh)
4. [Übersicht](#4-übersicht)
5. [Spulen](#5-spulen)
6. [Drucker](#6-drucker)
7. [Druckdatei prüfen](#7-druckdatei-prüfen)
8. [Verlauf](#8-verlauf)
9. [Projekte](#9-projekte)
10. [Modelle](#10-modelle)
11. [Auswertung](#11-auswertung)
12. [Einkauf](#12-einkauf)
13. [Verkauf](#13-verkauf)
14. [Einstellungen](#14-einstellungen)
15. [Im Hintergrund](#15-im-hintergrund)
16. [Tastatur und Scanner](#16-tastatur-und-scanner)
17. [Daten und Datenschutz](#17-daten-und-datenschutz)
18. [Häufige Fragen](#18-häufige-fragen)

---

## 1. Installation

Download unter [Releases](https://github.com/NikolausH76/FilMaNH/releases/latest).

**macOS** (Apple Silicon und Intel): `FilMaNH_…_universal.dmg` öffnen und FilMaNH in den Ordner „Programme“
ziehen. Die App ist von Apple geprüft (notarisiert); beim ersten Öffnen nur bestätigen, dass die aus dem Internet
geladene App geöffnet werden soll. Nicht direkt aus dem DMG starten – dort lassen sich keine Updates einspielen.
Läuft FilMaNH doch einmal aus dem DMG, bietet die Übersicht **In Programme verschieben** an.

**Windows 10/11** (64 Bit): `FilMaNH_…_x64-setup.exe` starten. Bei „Der Computer wurde durch Windows geschützt“:
**Weitere Informationen › Trotzdem ausführen**. Administratorrechte sind nicht nötig.

Rechner und Drucker müssen im selben Netzwerk erreichbar sein. Am Drucker muss nichts umgestellt werden. FilMaNH
verbindet sich mit den Ports 8883 (Zustand) und 990 (Druckdateien) des Druckers, für das Kamerabild mit 322 (Video)
bzw. 6000 (Einzelbilder) – liegt eine Firewall dazwischen, müssen sie offen sein.

## 2. Ersteinrichtung

Beim ersten Start begrüßt dich FilMaNH und bietet eine **Tour** an. Sie begleitet die Einrichtung und zeigt danach
Schritt für Schritt, was du wo einträgst – Drucker, Kosten und Mehrwertsteuer, Firma, die ersten Spulen – und alle
Bereiche der App. Die gezeigte Stelle bekommt einen Rahmen, dazu gibt es eine Ansage auf Deutsch und Englisch (der
Lautsprecher schaltet sie ab). **Weiter** bzw. → geht zum nächsten Schritt, **Zurück** bzw. ← zum vorigen, Esc beendet
die Tour. Wer FilMaNH schon nutzt, bekommt sie nach dem Update einmal angeboten.

Dann sucht FilMaNH die Drucker im Netzwerk und fragt für jeden einzeln, ob er hinzugefügt werden soll.

![Drucker gefunden](bilder/02-setup-suche.png)

- **Zugangscode:** Ist Bambu Studio auf dem Rechner eingerichtet, übernimmt FilMaNH den Code von dort. Sonst steht
  er am Drucker unter **Einstellungen › WLAN**.
- **Passwort** (Prusa): steht am Drucker unter **Einstellungen › Netzwerk › PrusaLink**, siehe [Weitere
  Drucker](#weitere-drucker-experimentell).
- **Kaufpreis** (optional): für die Maschinenkosten, siehe [Einstellungen](#14-einstellungen).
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
  - Fast leere Spulen; **Anzeigen** öffnet sie in der Spulenliste.

## 5. Spulen

![Spulen](bilder/05-spulen.png)

Filter nach Zustand (Voll, Angebrochen, Fast leer, Leer, Archiv), Material, Hersteller und Lagerort; Suche, Ansicht
als **Raster** oder **Liste**. Voll heißt: Von der Spule wurde noch nichts gedruckt. **Etiketten drucken** (Symbol oben)
druckt Etiketten für alle angezeigten Spulen. **Fehlende Etiketten** steht da, sobald neue Spulen noch kein Etikett haben (auch am
Handy angelegte), und druckt genau diese.

Die **Sortierung** (Nummer, Füllstand in beide Richtungen, Name, Hersteller, Material, zuletzt benutzt, neueste
zuerst) bleibt gespeichert. Ein Klick auf eine Spule zeigt sie rechts neben der Liste; Filter, Suche und Bildlauf
bleiben dabei stehen.

### Neue Spule

![Neue Spule](bilder/04-neue-spule.png)

Hersteller, Material oder Farbe ins Suchfeld tippen, z.B. „sunlu petg weiß“. Filamente, die du schon hast, stehen
oben unter **Vorhanden**, darunter der **Katalog** mit über 7.000 Filamenten; die Auswahl füllt Farbe, Füllmenge und
Leergewicht aus. Dazu optional Preis (brutto oder netto), Lagerort und **Anzahl**: Bei 3 entstehen drei Spulen mit
eigener Nummer. Steht ein Filament nicht im Katalog: **Ohne Katalog** und selbst eintragen.
Auch deine eigenen Filamentprofile aus Bambu Studio stehen im Katalog.

**Nummer:** Leer bleibt sie automatisch, die Spule bekommt die nächste nie benutzte Nummer. Für ein eigenes
Lagersystem trägst du sie selbst ein – auch die Nummer einer leeren (archivierten) Spule, deren altes Etikett mit ihr
weggeht. Die Nummer einer Spule im Bestand ist vergeben. Bei mehreren Spulen bekommt die erste die eingetragene
Nummer, die weiteren die nächsten freien.

Unter **Weitere Angaben**: Füllung, **Rest jetzt** (für eine schon angebrochene Spule; leer heißt voll), leere Spule,
MwSt, Kaufdatum, Händler, Charge und EAN.

Mit angeschlossener Waage übernimmt der Waagen-Knopf neben **Rest jetzt** und **Leere Spule** das Gewicht; bei **Rest
jetzt** zieht FilMaNH das Leergewicht ab.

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
Bearbeiten, Rest korrigieren, Ort ändern, Weitere Spule wie diese, Foto hinzufügen (bzw. ändern und entfernen), Archivieren (bzw. **Zurückholen**) und Löschen. Ein **Foto**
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
Etikett** kommen auf Wunsch **Drucktemperatur**
(laut Filamentkatalog, wo bekannt), **Lagerort**, **Kaufdatum**, **Preis** und **Füllmenge** in eine Zusatzzeile; das
Etikett rückt dafür etwas zusammen, eine zu lange Zeile wird gekürzt. FilMaNH merkt sich die Auswahl.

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

### Feuchte

PETG, PCTG und PET zeigen nach 30 Tagen offen einen Hinweis, TPU und TPE nach 14 Tagen, PA, PPA, PC, PVA und BVOH
nach 7 Tagen. Gezählt wird ab dem Öffnen bzw. der letzten Trocknung. Steckt die Spule in einem AMS mit unter 20 %
Feuchte, gibt es keinen Hinweis. **Getrocknet** (am Hinweis oder in der Spule) setzt die Zeit zurück.

## 6. Drucker

![Drucker](bilder/10-drucker.png)

In der Seitenleiste stehen alle Drucker, beim Drucken mit Fortschritt; ein Klick öffnet die Seite des Druckers.

Der laufende Druck in 3D in den Farben der zugeordneten Spulen – der schon gedruckte Teil voll, der Rest
durchscheinend –, dazu Fortschritt, Schicht, Restzeit und Uhrzeit des Endes. Darunter die Filamente des Drucks mit der
Spule im Slot (Nummer wie auf dem Etikett); ein Klick darauf ordnet neu zu, das Modell färbt sich sofort um. **angepasst** heißt: Dieser Drucker braucht erfahrungsgemäß länger oder kürzer, als er anzeigt, und FilMaNH
rechnet das ein. Das geschieht erst ab drei Drucken und nur, wenn es nachweislich genauer ist.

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

![Live](bilder/10c-live.png)

**Live** oben rechts zeigt das Kamerabild, solange die Seite offen ist; hängt es, steht links oben, wie alt es ist. In
der Übersicht öffnet **Live** an der Druckerkarte die Seite gleich mit Bild. X1, H2D, H2S, H2C und P2S
liefern Video, A1, A1 mini, P1P und P1S Einzelbilder. Für Video muss am Drucker **LAN Mode Liveview** eingeschaltet
sein (Einstellungen am Drucker, oft ab Werk aus). Ist es aus, steht das auf der Druckerseite, und die Übersicht zeigt
kein **Live**. Bricht das Bild ab, verbindet **Erneut versuchen** neu. FilMaNH sieht nur zu und ändert am Drucker
nichts.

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
das Lampensymbol an der Druckerkarte. Es erscheint nur, wenn der Drucker verbunden ist und ein Innenlicht meldet. Das
Innenlicht ist das Einzige, was FilMaNH am Drucker schaltet.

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

FilMaNH liest auch Klipper-Drucker, Creality und Prusa. Diese Anbindungen sind nach den Quellen offener Projekte gebaut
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

Bei allen dreien zeigt **Speicher** die Druckdateien und löscht sie auf Wunsch, nie während eines Drucks. Was lief,
während FilMaNH aus war, holt es bei Klipper und Creality aus dem Druckverlauf des Druckers nach; PrusaLink führt
keinen.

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

Vor dem Druck klären, ob das Filament reicht: In Bambu Studio die geslicte Platte als `.gcode.3mf` exportieren und
auf das FilMaNH-Fenster ziehen oder über **Druckdatei prüfen** auswählen. FilMaNH zeigt je Filament, welche
Spulen reichen, und schätzt die Kosten (Material, Strom, Maschine). Reicht keine Spule allein, aber zwei gleiche
zusammen, steht **reicht zusammen** mit beiden Nummern. Ist das Filament abrasiv und die Düse aus Edelstahl oder
Messing, steht eine Warnung dabei. **Verkaufspreis** (aufklappen) rechnet aus den Kosten einen Preis wie bei den
[Projekten](#9-projekte). Hat die Datei mehrere Platten, lässt sich oben die Platte wählen.

## 8. Verlauf

![Verlauf](bilder/14-verlauf.png)

Jeder Druck mit Bild, Drucker, Uhrzeit, Dauer, Verbrauch und Kosten; gibt es ein Foto vom fertigen Teil, steht es
statt der Vorschau. Ein Klick auf das Bild zeigt den Druck in 3D. Filter nach Zeitraum, Ergebnis (Fertig,
Abgebrochen, Läuft oder offen, Nicht gebucht), Drucker und Material, Suche, Brutto oder Netto. **CSV** exportiert die
Liste. Unten blättern, wahlweise **10**, **25** oder **50 je Seite**.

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
- **In Bambu Studio öffnen** öffnet die aufbewahrte Druckdatei. Stammt das Modell von MakerWorld, führt
  **MakerWorld** dorthin.
- **Projekt:** den Druck einem [Projekt](#9-projekte) zuordnen oder mit **Neues Projekt …** eines anlegen;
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

## 9. Projekte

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
  **Aufschlag** (ohne z.B. für den Versand).
- **Fotos:** eigene Fotos des Projekts und die seiner Drucke, mit Link zum Druck. **Foto hinzufügen …** oder Bilder
  ins Fenster ziehen; ein Klick öffnet die große Ansicht.
- **CSV** exportiert die Drucke, **Drucken …** eine Übersicht als A4-Seite mit Zukaufteilen, Summe und Verkaufspreis (im Druckdialog
  auch als PDF).
- **Abschließen** markiert das Projekt als abgeschlossen, **Wieder öffnen** hebt das auf. **Projekt löschen** löscht
  nur das Projekt und seine Fotos; die Drucke bleiben.

## 10. Modelle

![Modelle](bilder/17-modelle.png)

Alle Drucke nach Modell zusammengefasst, mit Anzahl, Kosten und Abbrüchen; Suche nach dem Namen.

![Modell](bilder/18-modell.png)

Kosten, Material, Erfolgsquote und alle Drucke des Modells.

- **Quelldateien:** **Datei anhängen …** (oder Dateien ins Fenster ziehen) nimmt Projekt-3MF, STL, STEP und OBJ auf;
  FilMaNH legt eine Kopie im Datenordner ab und schlägt die zuletzt in Bambu Studio geöffneten Dateien zum
  **Anhängen** vor. **3D** zeigt bei STL und 3MF das echte Modell, **Öffnen** öffnet die Datei mit dem Programm, das
  das System dafür nimmt.
- Menü **…**: **Umbenennen** und **Mit anderem Modell zusammenführen** (z.B. für zwei Versionen desselben Modells).
  **Abtrennen** an einem Druck löst ihn aus diesem Modell.

## 11. Auswertung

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

## 12. Einkauf

![Einkauf](bilder/20-einkauf.png)

Für ein Filament einen **Mindestbestand** in Spulen festlegen (unter Spule › Bearbeiten oder hier unter **Fast leer,
ohne Mindestbestand**). Fällt der Bestand darunter, steht es unter **Nachkaufen**, mit Händler und letztem Preis;
fast leere Spulen zählen dabei nicht mit. **Gekauft** legt die neue Spule mit den Daten des letzten Kaufs an.
**Liste kopieren** kopiert die Einkaufsliste. Sterne zeigen deine Bewertung des Filaments.

**Bald leer** zeigt Filamente, die nach dem Verbrauch der letzten 90 Tage in weniger als 4 Wochen aufgebraucht sind,
auch ohne Mindestbestand. Bei jedem Filament steht, wie lange der Bestand noch ungefähr reicht.

**Fast leer, ohne Mindestbestand** listet fast leere Spulen, deren Filament keinen Mindestbestand hat; dort lässt er
sich gleich eintragen.

## 13. Verkauf

Angebote, Auftragsbestätigungen, Lieferscheine, Rechnungen und Rechnungskorrekturen mit eigenem Briefkopf, für
Firmen in Deutschland und Österreich. Jede Rechnung ist zugleich eine E-Rechnung (ZUGFeRD, Profil EN 16931): ein
PDF/A mit eingebetteten Rechnungsdaten, das Menschen lesen und Buchhaltungsprogramme einlesen. FilMaNH erstellt die
Belege; Buchführung und Steuererklärung bleiben bei dir.

**Verkauf** erscheint in der Seitenleiste, sobald unter Einstellungen › **Firma** ein Name eingetragen ist. Ist die
Station das Hauptgerät, liegen Kunden und Belege dort; der Rechner zeigt und bearbeitet sie wie gewohnt.
Rechnungen ansehen und Zahlungen eintragen geht auch in den Handy-Apps und an der Station.

### Firma

![Firma](bilder/32-einst-firma.png)

Einstellungen › **Firma:** Name, **Inhaber oder Geschäftsführung**, Anschrift (Deutschland oder Österreich),
**Handelsregister** und **Kontakt**. Unter **Steuer** **Kleinunternehmer** oder **Mit Umsatzsteuer**, dazu
**Steuernummer** und **USt-IdNr.** (Österreich: **UID-Nummer**). **Bank** mit IBAN und BIC steht auf jeder Rechnung,
daneben ein GiroCode, den Banking-Apps einlesen. **PayPal** (E-Mail-Adresse oder paypal.me-Link) nennen Rechnungen und
Mahnungen als weiteren Zahlungsweg, ohne Konto als einzigen.

- **Briefkopf:** **Logo** (PNG, JPG oder SVG) und **Farbe** für Name, Titel und Linien; **Schwarz** setzt sie zurück.
- **Gestaltung:** **Briefbogen gestalten …** öffnet den Editor ([Briefbogen](#briefbogen)).
- **Nummern:** je Belegart die nächste Nummer; **Ändern …** legt den Aufbau fest: eine Vorlage wie RE-2026-0001 oder
  RE-2612-001 oder eigener Text mit **Jahr**, **Jahr, zweistellig**, **Monat** und **Laufende Nummer**, dazu
  **Stellen**, **Beginnt neu** (**Jedes Jahr**, **Jeden Monat** oder **Nie**) und **Nächste Nummer**. Wer vorher mit
  einem anderen Programm geschrieben hat, trägt dort die nächste freie Nummer ein. Unter **Änderungen** steht, wann
  Aufbau oder nächste Nummer geändert wurden – der Nachweis für einen Sprung in den Nummern.
- **Vorgaben:** **Sprache der Belege**, **Zahlungsziel**, **Skonto** für neue Rechnungen (Satz und Frist in Tagen),
  wie lange **Angebote gültig** sind, **Mahnfrist** und **Mahngebühr** (ab der 2. Mahnung).
- **Bruttopreise für Privatkunden:** Neue Belege an Privatkunden beginnen mit Preisen inklusive Umsatzsteuer.
- **Verzugshinweis für Privatkunden** (nur Deutschland): Rechnungen an Privatkunden tragen den Hinweis nach § 286
  Abs. 3 BGB. Damit sind auch Privatkunden 30 Tage nach Fälligkeit ohne Mahnung im Verzug.

Rechts steht eine Beispielrechnung mit den aktuellen Angaben.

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

### Kunden

![Kunden](bilder/34-kunden.png)

**Kunden** listet Firmen und Privatkunden mit Nummer, Ort, **Letzter Beleg**, **Umsatz** und offenem Betrag, rot bei
überfälligen Rechnungen; **Firmen**, **Privat** und **Archiv** grenzen ein. Ein Klick auf eine Spaltenüberschrift
sortiert, ein zweiter kehrt die Reihenfolge um. Das Suchfeld (⌘F bzw. Strg+F) findet Kunden über alle Angaben, auch
Kundennummer, E-Mail und USt-IdNr.; Pfeiltasten wählen, Enter öffnet zum Bearbeiten.

**+** (⌘N bzw. Strg+N) legt einen Kunden an: **Firma oder Behörde** oder **Privat**, Name, **Ansprechpartner**,
Anschrift, E-Mail, **USt-IdNr.**, für deutsche Behörden die **Leitweg-ID**, **Sprache der Belege** und
**Zahlungsziel**. Die **Kundennummer** vergibt FilMaNH, wenn sie leer bleibt. E-Mail, USt-IdNr., PLZ und Leitweg-ID
prüft FilMaNH beim Verlassen des Felds; gibt es schon einen Kunden mit gleichem Namen, gleicher E-Mail oder USt-IdNr.,
steht ein Hinweis darunter.

**Prüfen** neben der USt-IdNr. fragt die EU (VIES), ob die Nummer gültig ist – nur auf Klick, dabei gehen die Nummer
und, wenn eingetragen, die eigene USt-IdNr. an die EU. Das Ergebnis steht mit Datum beim Kunden; der Tooltip zeigt
Name und Anschrift laut Register und, mit eigener USt-IdNr., die **Bestätigungsnummer** als Nachweis. Ändert sich die
Nummer, gilt die Prüfung nicht mehr.

**Mehr** (…) oben: **Importieren …** liest Kunden aus einer CSV-Datei (etwa aus Lexware Office, sevdesk oder Excel)
oder einer vCard aus dem Adressbuch. Trennzeichen und Zeichensatz erkennt FilMaNH, die Spalten ordnet es nach ihren
Überschriften zu; unter **Spalten** lässt sich das ändern. Die **Vorschau** zeigt, was übernommen wird, und markiert
Kunden, die **schon vorhanden** sind (gleicher Name, gleiche E-Mail oder USt-IdNr.) – sie bleiben weg, außer man nimmt
sie ausdrücklich mit. **Als CSV exportieren …** und **Als vCard exportieren …** sichern die gezeigten Kunden.

Rechts stehen die Angaben, **Angebot** und **Rechnung** für diesen Kunden und alle seine Belege. Der Rechtsklick auf
einen Kunden bietet **Neues Angebot**, **Neue Rechnung**, **Bearbeiten …**, **E-Mail schreiben**,
**Zusammenführen …**, **Archivieren** und **Löschen …**. **Zusammenführen …** räumt doppelt angelegte Kunden auf:
Belege und Projekte wechseln zum gewählten Kunden, fehlende Angaben werden dort ergänzt, der doppelte wird gelöscht.
Kunden mit Belegen lassen sich nur archivieren oder zusammenführen, nicht löschen.

Im Projekt schlägt das Feld **Kunde** die Kunden vor. **Angebot** und **Rechnung** oben im Projekt legen einen Entwurf
mit dem Verkaufspreis des Projekts an; unter **Belege** stehen alle Belege des Projekts.

### Angebote und Rechnungen

![Rechnungen](bilder/35-rechnungen.png)

**Angebote** zeigt Angebote, Auftragsbestätigungen und Lieferscheine, **Rechnungen** die Rechnungen und
Rechnungskorrekturen, jeweils mit Summen, Filter und Jahr. Spalten sortieren wie bei den Kunden; die Suche findet auch
Beträge und Kundennummern, unter der Liste stehen Anzahl, Summe und offener Betrag der gezeigten Belege. Der
Rechtsklick auf einen Beleg bietet **Öffnen**, **PDF sichern …**, **Per E-Mail senden …**, **Zahlung eintragen …**,
**Mahnen …**, **Kopie als Entwurf**, bei Entwürfen **Entwurf löschen** und bei ausgestellten Belegen **Stornieren**.
Neben dem Status einer gemahnten Rechnung steht die letzte Mahnstufe; **Zu mahnen** zeigt überfällige Rechnungen,
deren letzte Mahnfrist verstrichen ist. **+** (⌘N bzw. Strg+N) beginnt einen neuen Beleg.

Ein neuer Beleg ist ein **Entwurf** und wird beim Tippen gespeichert; rechts steht die Vorschau des PDFs.

![Neue Rechnung](bilder/36-rechnung.png)

- **Kunde:** Tippen sucht nach Name, Nummer, Ort oder E-Mail, ohne Eingabe stehen die zuletzt genutzten Kunden oben;
  ein neuer Name lässt sich gleich als Kunde anlegen. **Ohne Kundendaten** trägt die Anschrift nur im Beleg ein, **Für
  diesen Beleg ändern** passt sie nur hier an.
- **Datum:** Rechnungen und Korrekturen tragen das Datum des Ausstellens; ein älterer Entwurf rückt auf heute, das
  Zahlungsziel mit. Angebote, Auftragsbestätigungen und Lieferscheine lassen sich frei datieren. **Leistungsdatum**
  als **Tag** oder **Zeitraum**, bei Angeboten **Gültig** in Tagen.
- **Zahlung** (Rechnung): **Noch offen** mit **Zahlbar** in Tagen und bei Bedarf **Skonto** mit Satz und Frist; die
  Rechnung nennt Datum und Betrag mit Abzug. Schon bezahlt, etwa beim Verkauf vor Ort: **Bar erhalten**, **Per Karte
  erhalten**, **Online erhalten, z. B. PayPal** oder **Per Überweisung erhalten** – die Rechnung bestätigt dann den
  Erhalt statt ein Zahlungsziel zu nennen und ist mit dem Ausstellen bezahlt.
- **Verzugshinweis** (Rechnung an Privatkunden in Deutschland): der Hinweis nach § 286 Abs. 3 BGB, vorgegeben aus den
  Firmendaten, hier für diese Rechnung abschaltbar.
- **Betreff**, **Bestellnummer** des Kunden, **Steuer** (mit Umsatzsteuer, Kleinunternehmer, innergemeinschaftliche
  Lieferung, Steuerschuldnerschaft des Leistungsempfängers, Ausfuhr oder **Leistung außerhalb der EU, nicht steuerbar**,
  etwa eine Konstruktion für eine Firma in der Schweiz – der passende Hinweis kommt auf den Beleg), **Sprache** und
  **Projekt**.
- **Preise:** **Netto** oder **Brutto**. Mit Brutto gibt man Preise inklusive Umsatzsteuer ein; der Betrag bleibt auf
  den Cent stehen, der Beleg zeigt darunter Netto und enthaltene Umsatzsteuer. Beim Umschalten rechnet FilMaNH die
  Preise um.
- **Positionen** mit **Menge**, **Einheit**, **Einzelpreis netto** (bzw. **Einzelpreis brutto**) und bei Bedarf eigenem Steuersatz; **Rabatt** auf
  alles; unter **Texte** **Einleitung** und **Schluss**. Beim Tippen der Bezeichnung schlägt FilMaNH Positionen
  früherer Belege mit Einheit und Preis vor; ↓ und Enter übernehmen. Enter im Preis der letzten Position beginnt eine
  neue. **Mehr** (…) neben einer Position oder der Rechtsklick: **Nach oben**, **Nach unten**, **Duplizieren**,
  **Position darunter einfügen** und **Position entfernen**; eine entfernte Position holt **Widerrufen** zurück.

**Vor dem Ausstellen** listet, was noch fehlt, z.B. die USt-IdNr. des Kunden bei einer Lieferung in die EU. Eine
Kleinbetragsrechnung bis 250 € brutto (Österreich 400 €) braucht keinen Empfänger; ohne Empfänger trägt sie keine
E-Rechnungsdaten. **Ausstellen** zeigt zur Kontrolle Nummer, Empfänger, Datum, Betrag und Zahlung, vergibt dann die
Nummer und schreibt den Beleg fest: Danach lässt er sich weder ändern noch löschen. Eine falsche Rechnung korrigiert
eine **Rechnungskorrektur**; deckt sie den ganzen Betrag, steht die Rechnung auf **Storniert** (siehe
[Stornieren](#stornieren)).

Ein ausgestellter Beleg:

- **PDF** sichert das PDF.
- **E-Mail** öffnet im Mailprogramm eine neue Mail an den Kunden mit Text in der Sprache des Belegs und dem PDF im
  Anhang, bei Behörden zusätzlich mit der XRechnung, und markiert den Beleg als versendet. Abschicken musst du sie
  selbst. Kann das Mailprogramm keinen Anhang übernehmen, öffnet sich eine leere Mail und der Ordner mit der Datei.
- **Bezahlt …** trägt eine Zahlung mit Datum und Betrag ein, auch Teilzahlungen; in der Skontofrist schlägt **Mit
  Skonto: …** den Betrag mit Abzug vor. Geht er bis zur Frist ein, ist die Rechnung bezahlt. Ist nach dem Zahlungsziel
  noch etwas offen, steht die Rechnung auf **Überfällig**; ein Angebot nach seinem Ablauf auf **Abgelaufen**.
- **Mahnen …** erscheint, sobald eine Rechnung überfällig ist (siehe [Mahnungen](#mahnungen)).
- Unter **Mehr** (…): aus einem Angebot **Auftragsbestätigung erstellen**, **Lieferschein erstellen** oder **Rechnung
  erstellen**, aus einer Rechnung **Rechnungskorrektur erstellen**; außerdem **Kopie als Entwurf**, **XRechnung
  sichern …**, bei Angeboten **Angenommen**, **Abgelehnt** und **Wieder offen**, **Als versendet markieren**,
  **Mahnen …** und zuletzt **Stornieren**.
- **Verlauf:** wann der Beleg ausgestellt, versendet, bezahlt, gemahnt oder storniert wurde und welche Folgebelege
  daraus entstanden sind. Er lässt sich nicht ändern.
- **Notiz:** nur für dich, nicht auf dem Beleg.
- **Aufbewahren bis:** Ende der gesetzlichen Frist – in Deutschland 8 Jahre für Rechnungen und Korrekturen, 6 Jahre
  für Angebote und Auftragsbestätigungen, in Österreich 7 Jahre, jeweils ab Ende des Jahres. Löschen lassen sich
  ausgestellte Belege ohnehin nicht.

### Stornieren

Ausgestellte Belege werden nie gelöscht, ihre Nummern bleiben lückenlos. **Stornieren** unter **Mehr** (…) oder im
Rechtsklick:

- **Rechnung:** **Stornieren …** zeigt Nummer der Korrektur, Kunde und Betrag; **Grund** ist freiwillig und steht auf
  der Korrektur. **Rechnung stornieren** stellt sofort eine Rechnungskorrektur über den ganzen Betrag mit Bezug auf die
  Rechnung aus; die Rechnung steht danach auf **Storniert**. Schon Gezahltes steht auf der Korrektur als Erstattung,
  **Erstattet …** trägt die Rückzahlung ein. Gibt es zur Rechnung schon eine Korrektur über einen Teil, wird der Rest
  ebenfalls als **Rechnungskorrektur** erfasst. Zusammen dürfen die Korrekturen den Rechnungsbetrag nicht übersteigen.
- **Angebot, Auftragsbestätigung, Lieferschein:** stehen danach auf **Storniert**. **Widerrufen** in der Meldung stellt
  den Stand davor wieder her, **Wieder offen** unter **Mehr** setzt den Beleg auf offen.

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
  erst nach einer Mahnung. **ab** lässt sich ändern. Fehlt ein neuer Basiszinssatz, weist der Dialog darauf hin; ein Update von FilMaNH bringt ihn mit.
- **Pauschale 40,00 €:** nur zwischen Unternehmen; die Mahngebühr wird darauf angerechnet (§ 288 Abs. 5 BGB,
  § 458 UGB).

Hat der Kunde weitere überfällige Rechnungen, stehen sie unter **Weitere überfällige Rechnungen**. Angehakt kommen sie
ins selbe Schreiben (Sammelmahnung): jede mit eigenen Zinsen ab ihrem gesetzlichen Beginn und, zwischen Unternehmen,
eigener Pauschale; die Mahngebühr gibt es einmal. Jede Rechnung führt die Mahnung in ihrem Verlauf.

Darunter stehen Rechnungsbetrag, schon Bezahltes, Zinsen, Gebühren und **Zu zahlen**; das Schreiben trägt dazu einen
GiroCode. **Erstellen** legt die Mahnung unveränderlich ab. Sie steht dann unter **Mahnungen** im Beleg, mit PDF und
E-Mail; mit dem Anhang im Mailprogramm gilt sie als versendet. Eine Mahnung ist ein Schreiben, keine Rechnung: ohne
Umsatzsteuer und ohne E-Rechnung.

### Umsatz

![Umsatz](bilder/38-umsatz.png)

**Umsatz** in der Seitenleiste zeigt je **Jahr** den **Umsatz netto** aus ausgestellten Rechnungen abzüglich
Rechnungskorrekturen, die **Umsatzsteuer** (Kleinunternehmer: den Stand zur **Kleinunternehmergrenze**),
**Eingegangen** nach Zahlungsdatum und **Offen** mit dem überfälligen Teil. Darunter der Umsatz je Monat als Diagramm und
Tabelle sowie **Je Kunde** mit **Anteil** und offenem Betrag; ein Klick auf den Kunden öffnet ihn.

### Für das Steuerbüro

**Für das Steuerbüro …** (Knopf oben in **Rechnungen**): **Letztes Quartal**, dieses oder letztes Jahr oder ein
Zeitraum mit **Von** und **Bis**. **Sichern …** schreibt eine ZIP-Datei mit allen ausgestellten Belegen des Zeitraums
als PDF, nach Belegart in Ordnern, den Mahnungen im Ordner `Mahnungen` und zwei Listen:

- `Belege.csv`: Art, Nummer, Datum, Leistungszeitraum, Fälligkeit, Kunde mit Nummer, Land und USt-IdNr., Steuerfall,
  Bezug (z.B. die Rechnung einer Korrektur), Beträge, Bezahlt, Status, Datei und Prüfsumme. Mahnungen stehen dort mit
  der Rechnung als Bezug, ohne Beträge.
- `Umsatzsteuer.csv`: Netto und Umsatzsteuer je Steuersatz aus Rechnungen und Rechnungskorrekturen, Korrekturen
  negativ.

Firmen in Deutschland legen mit **DATEV-Buchungsstapel** den Ordner `DATEV` zum Einlesen in DATEV bei. Die Angaben
kommen vom Steuerbüro und bleiben gespeichert:

- **Beraternummer**, **Mandantennummer**, **Kontenrahmen** (SKR 03 oder SKR 04), **Wirtschaftsjahr beginnt**.
- **Debitoren**: **Ein Sammelkonto** für alle Kunden (Vorgabe 10000) oder **Ein Konto je Kunde**. Dann ist das Konto
  die Zahl unter **Konto + Kundennummer** plus die Ziffern am Ende der Kundennummer (K-1001 → 11001); Belege ohne
  Kundennummer gehen auf die Zahl selbst. Dazu kommt `EXTF_Debitoren.csv` mit Namen, Anschrift und USt-IdNr.
- **Konten**: **Sachkontenlänge** und abweichende Konten. Leer gilt das Konto des Kontenrahmens (grau im Feld); für
  0 % Umsatzsteuer gibt es keine Vorgabe.

`EXTF_Buchungsstapel_….csv` enthält je Rechnung und Steuersatz eine Buchung, brutto auf das Erlöskonto (DATEV rechnet
die Umsatzsteuer heraus): Debitor im Soll, bei Korrekturen im Haben, bar Bezahltes auf **Kasse**. Innergemeinschaftliche
Lieferungen und Leistungen an Unternehmen in der EU tragen die USt-IdNr. des Kunden. Zahlungen sind nicht dabei, die
bucht das Steuerbüro aus den Kontoauszügen. Der Stapel ist nicht festgeschrieben; das übernimmt die Kanzlei nach der
Prüfung. Reicht der Zeitraum über zwei Wirtschaftsjahre, gibt es je Jahr eine Datei. Belege in anderer Währung als Euro
lassen sich nicht übergeben.

## 14. Einstellungen

**Einstellungen** steht in der Seitenleiste unter **Einkauf**, am Mac auch im Menü FilMaNH (⌘,).

**Allgemein:** **Darstellung** (System, Hell, Dunkel), **Sprache** (wie das System, Deutsch,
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

**Firma:** Absender, Briefkopf, Nummern und Vorgaben für Angebote und Rechnungen, siehe [Verkauf](#13-verkauf).

**Erfassung:** Grenze für „fast leer“, Korrektur aus Wiegungen lernen, Feuchte in der Auswertung, Bambu-Spulen mit RFID automatisch anlegen,
Druckdateien aufbewahren (Datei und Bild, oder nur Bild), Zeitraffer herunterladen und wie viel Platz Druckdateien
und Zeitraffer höchstens belegen.

![Erfassung](bilder/24-einst-erfassung.png)

- **Zeitraffer herunterladen:** einmal nach dem Druck, sobald der Drucker ihn fertig geschrieben hat. Foto,
  Abspielen und Speichern brauchen dann den Drucker nicht mehr.
- **Druckdateien aus Bambu Studio übernehmen:** Druckst du aus Bambu Studio auf diesem Rechner, legt Bambu Studio
  die Druckdatei kurz ab, und FilMaNH übernimmt sie. So wird auch gebucht, wenn der Drucker die Datei nicht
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
und führt den Bestand; dieser Rechner zeigt ihn nur an und bringt ihr die Druckdateien aus Bambu Studio. **Station
suchen** findet sie im Heimnetz, **Koppeln** zeigt einen Code, den du an der Station erlaubst.

- **Übertragen …** schickt alle Daten dieses Rechners auf die Station: Bestand, Drucke mit ihren Druckordnern (ohne
  Zeitraffer-Videos), Fotos, Filament-Katalog und Zugangscodes. Erst wenn die Station die Übernahme bestätigt, startet
  FilMaNH neu und zeigt oben **Hauptgerät ist FilMaNH Station.** Dieser Rechner kann danach alles wie vorher: Was du
  hier änderst, führt die Station aus. Handys koppelst du hier oder an der Station, sie verbinden sich mit der
  Station. Live-Bild und Mitteilungen kommen dann über die Station, Kosten und „fast leer“ gelten wie dort; ist die
  Station nicht erreichbar oder hat sie eine andere Version, steht das oben.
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
  - Gelöschte Spulen bleiben auf der anderen Seite. Spulen mit anderem Durchmesser als 1,75 mm bleiben in Spoolman.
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
was sich ändert; ein Klick auf **Version … installieren** lädt, prüft, installiert und startet neu. Ohne Klick wird
nichts installiert.

**Hilfe:** dieses Handbuch in der Sprache der App, dazu die Handbücher der Handy-Apps, mit Suche über alle Kapitel.
**F1** öffnet es von überall. Unter **Tour** startet **Ganze Tour** die Tour von vorn, ein Kapitel daneben mitten
darin; ebenso **Tour starten** in der Befehlspalette.

## 15. Im Hintergrund

Das Fenster zu schließen beendet FilMaNH nicht – Drucke werden weiter verfolgt (Einstellungen › Allgemein ›
**Beim Schließen weiterlaufen**, ab Werk an).

- **macOS:** Symbol oben rechts in der Menüleiste. Während eines Drucks zeigt es eine Spule in der Farbe des
  Filaments, das gerade gedruckt wird, daneben den Fortschritt; drucken mehrere Drucker, steht je Drucker eine Spule
  da, die Prozente in derselben Reihenfolge. Ganz beenden mit ⌘Q oder **Beenden** im Menü des Symbols.
- **Windows:** Symbol unten rechts im Infobereich, während eines Drucks in der Farbe des Filaments (je Drucker eine
  Spule); der Tooltip nennt alle Drucker mit Fortschritt. Windows 11 legt neue Symbole zunächst unter den Pfeil **^**; von
  dort lässt es sich auf die Taskleiste ziehen. Ganz beenden mit **Beenden** im Menü des Symbols (Rechtsklick).

Mit **Mit dem Rechner starten** (Einstellungen › Allgemein) läuft FilMaNH nach dem Hochfahren gleich im Hintergrund.

## 16. Tastatur und Scanner

![Befehle](bilder/27-befehle.png)

- **⌘K** (Mac) bzw. **Strg+K** (Windows): Suche nach Spulen, Druckern, Drucken, Modellen, Kunden, Belegen und
  Befehlen.
- In **Kunden**, **Angebote** und **Rechnungen**: **⌘F** bzw. **Strg+F** sucht, **⌘N** bzw. **Strg+N** legt neu an,
  Pfeiltasten wählen, Enter öffnet, der Rechtsklick zeigt das Kontextmenü.
- **F1**: [Hilfe](#14-einstellungen).
- **⌘[** oder **⌘←** (Mac) bzw. **Alt+←** (Windows), die Zurück-Taste der Maus oder der Pfeil vor dem Titel: einen
  Schritt zurück auf dem Weg, den man gekommen ist; **⌘]** bzw. **Alt+→** oder die Vor-Taste der Maus wieder vor.
- Eine `.gcode.3mf` auf das Fenster ziehen: Druckdatei prüfen. Bilder auf einen Druck oder ein Projekt ziehen: als
  Fotos hinzufügen. Dateien auf ein Modell ziehen: als Quelldateien anhängen.
- Ein Barcodescanner, der den QR-Code eines FilMaNH-Etiketts liest, öffnet direkt die Spule.
- Scannt er die EAN einer Spule oder ihres Kartons, öffnet sich **Neue Spule** – bei einer bekannten EAN mit dem
  Filament schon gewählt.

## 17. Daten und Datenschutz

- Alle Daten liegen auf deinem Rechner, auch Druckdateien, Fotos und Zeitraffer, im Datenordner der App
  (Einstellungen › Daten › **Datenordner** › **Öffnen**).
- Mit **Druckdateien aus Bambu Studio übernehmen** liest FilMaNH die Druckdateien, die Bambu Studio beim Drucken
  auf diesem Rechner ablegt – nichts sonst.
- Kein Konto, keine Cloud. FilMaNH liest die Drucker aus und steuert sie nicht – bis auf das Innenlicht, das es nur
  auf Klick oder nach deiner Einstellung schaltet. Auf dem Speicher eines Druckers löscht es nur Dateien, die du
  unter **Speicher** auswählst und bestätigst. Zugangscodes liegen im Schlüsselbund des Systems.
- Das Kamerabild (**Live**) kommt nur auf Klick direkt vom Drucker ins Fenster und wird nicht gespeichert.
- Solange ein Handy gekoppelt ist oder der QR-Code zum Koppeln offen ist, nimmt FilMaNH im lokalen Netzwerk
  verschlüsselte Verbindungen an (Port 47474, ist er belegt, einer der nächsten neun); Daten bekommen nur gekoppelte
  Handys. Ist kein Handy mehr gekoppelt, geht der Dienst nach wenigen Minuten aus. Ins Internet geht dabei nichts.
- Ist **Station erlauben** an, läuft dieser Dienst auch für Stationen, und FilMaNH antwortet im lokalen Netzwerk auf
  die Suche einer Station (UDP, Port 47474). Daten bekommen nur gekoppelte Stationen.
- Ist eine Station Hauptgerät, gehen die Daten samt Zugangscodes über die gekoppelte, verschlüsselte Verbindung auf
  sie, und dieser Rechner holt alle 30 Sekunden ihren Bestand.
- Ins Internet geht FilMaNH nur für die Update-Suche, die Katalog-Aktualisierung (auf Klick), einen
  Spoolman-Import, wenn du einen startest, die Spoolman-Verbindung, wenn du eine einrichtest (nur zur eingegebenen
  Adresse), und für einen Shop-Link, wenn du einen einfügst oder mit dem Handy
  scannst (dann ruft FilMaNH genau diese Seite ab – nie eine Adresse im eigenen Netzwerk).

Die vollständige Datenschutzerklärung für Programm und Apps: [DATENSCHUTZ.md](../DATENSCHUTZ.md).

## 18. Häufige Fragen

**Der Drucker wird nicht gefunden.** Drucker eingeschaltet und im selben Netzwerk? Liegt er in einem anderen Netz,
unter Einstellungen › Drucker das Netz („auch in Netz“) oder die IP-Adresse eingeben. Ist schon ein Drucker aus
diesem Netz eingerichtet, sucht FilMaNH dort von selbst mit.

**Bei einem Drucker steht „verbinde …“, obwohl er an ist.** Drucker nehmen nur wenige direkte Verbindungen aus dem
Netzwerk gleichzeitig an. Dazu zählen auch Bambu Studio oder Orca Slicer (wenn sie direkt mit dem Drucker verbunden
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
**LAN Mode Liveview** an sein (siehe [Drucker](#6-drucker)).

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
Die Diagnose enthält auch das Ende des Fehlerprotokolls (Verbindungsfehler, nicht gebuchte Drucke, Abstürze), ebenfalls
ohne Seriennummern, Adressen und Namen von Drucken. Das Protokoll selbst liegt als `fehlerprotokoll.log` im Datenordner.

---

© 2026 N. Hass. FilMaNH ist ein unabhängiges Projekt und mit keinem Druckerhersteller verbunden.
