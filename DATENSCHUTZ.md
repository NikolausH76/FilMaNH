# FilMaNH – Datenschutz

*Stand: 29. Dezember 2026 · English below*

FilMaNH besteht aus einem Programm für Mac und Windows, Apps für iPhone und Android und der FilMaNH Station. Sie erheben keine Daten für
den Entwickler oder für Dritte. Es gibt kein Konto, keine Werbung, keine Analyse und kein Tracking.

## Apps für iPhone und Android

- Die App verbindet sich ausschließlich mit FilMaNH auf deinem eigenen Rechner oder mit deiner FilMaNH Station in deinem
  Heimnetz. Die Verbindung ist verschlüsselt und wird einmalig per QR-Code gekoppelt. „Rechner“ meint in diesem
  Abschnitt beide.
- Spulen, Drucke, Fotos, Kunden und Rechnungen liegen auf deinem Rechner. Das Handy speichert die Kopplung, deine Einstellungen
  (z.B. Darstellung) und eine Kopie des letzten Stands samt Spulenfotos, damit die App auch ohne Verbindung etwas zeigt. Eine
  geöffnete Rechnung legt die App als PDF auf dem Handy ab, damit du sie teilen kannst. **Trennen** löscht Kopplung und
  Kopie, ab App-Version 1.8.1 auch diese PDF; bei älteren Versionen entfernt sie erst das
  System oder das Löschen der App.
- **Anrufen**, **E-Mail**, **Karte** und **Webseite** bei einem Kunden übergeben die Angabe an die App, die sich dafür
  öffnet; dort gilt deren Datenschutzerklärung.
- **Kamera:** zum Scannen von QR-Codes und Strichcodes und für Fotos deiner Spulen. Fotos gehen nur an deinen
  Rechner. Unter Android erkennt ML Kit von Google die Codes direkt auf dem Handy; die App sendet dabei nichts an
  Google (ab Android-App 1.0.1).
- **Lokales Netzwerk:** nur, um den gekoppelten Rechner zu erreichen.
- **Handbuch** und **Fehler melden** öffnen GitHub im Browser; dort gilt die Datenschutzerklärung von GitHub.

## Programm auf dem Rechner

- Es liest deine 3D-Drucker im Heimnetz aus und speichert alle Daten lokal auf deinem Rechner.
- Auf Klick zeigt es das Live-Bild der Druckerkamera und eigener Netzwerkkameras, die du einträgst (ab Version 2.9.0). Das
  Bild geht von der Kamera an deinen Rechner und, wenn du es dort öffnest, an dein gekoppeltes Handy oder deine Station. Es
  wird nicht gespeichert. Das Passwort einer eigenen Kamera liegt im Schlüsselbund des Rechners.
- Solange ein Handy gekoppelt ist, nimmt es im Heimnetz verschlüsselte Verbindungen an; Daten bekommen nur gekoppelte
  Handys.
- Ist unter Einstellungen › Station **Station erlauben** an, nimmt es außerdem Verbindungen einer FilMaNH Station an
  und antwortet im Heimnetz auf deren Suche; Daten bekommen nur gekoppelte Stationen.
- Es liest auf deinem Rechner Zugangscodes, Druckdateien und Filamentprofile aus Bambu Studio und OrcaSlicer. Sie bleiben auf dem Rechner.
- Ist deine FilMaNH Station das Hauptgerät, holt es sich von ihr den Bestand und die Zugangscodes der Drucker. Auch sie
  bleiben auf dem Rechner.
- Ins Internet verbindet es sich nur
  - zur Suche nach Updates und für den Filament-Katalog (beides auf GitHub),
  - wenn du einen Shop-Link einfügst oder mit dem Handy scannst: zur Seite dieses Shops (nie zu einer Adresse im
    eigenen Netzwerk),
  - wenn du Spulen aus einem Spoolman-Server übernimmst oder FilMaNH mit Spoolman verbindest: zu diesem Server. Bei der
    Verbindung gehen deine Spulen und ihr Verbrauch dorthin,
  - wenn du bei einem Kunden die USt-IdNr. prüfst: zum Dienst VIES der Europäischen Kommission. Übertragen werden die
    Nummer des Kunden und, wenn eingetragen, deine eigene,
  - wenn du Mitteilungen **Auch bei geschlossener Handy-App** einschaltest (ab Version 2.8.0, ab Werk aus): zum Dienst ntfy.sh
    oder zu deinem eigenen ntfy-Server. Übertragen werden der Name des Druckers, der Anlass (z.B. fertig, Grund einer Störung,
    Wartung fällig), bei Spulen auch Nummer und Filament, und ein zufälliges Thema, nie der Name des Drucks. Bis Version 2.8.0
    gehen nur Störungen hinaus, danach alle Anlässe, die du fürs Handy eingeschaltet hast. Wer das Thema kennt, kann mitlesen.
    Auf dem Handy empfängt sie die App ntfy, dort gilt deren [Datenschutzerklärung](https://docs.ntfy.sh/privacy/).
- E-Mails an Kunden sendet es nur, wenn du unter Einstellungen › E-Mail ein eigenes Postfach einrichtest (ab Version
  2.1.3), und nur auf **Senden**: direkt an deinen Mailanbieter, verschlüsselt. Beim Einrichten fragt es bei der Domain
  deiner Adresse nach dem Mailserver. Mails abgerufen werden nicht; das Passwort liegt im Schlüsselbund des Rechners, mit
  einer Station als Hauptgerät verschlüsselt auf ihr, dann sendet sie. Ohne Postfach öffnet es dein Mailprogramm. Ans
  Finanzamt übermittelt es nichts.
- Der Installer für Windows lädt bei Bedarf Microsoft WebView2 nach (die Anzeige-Komponente von Windows), wenn sie auf
  dem Rechner fehlt.

## FilMaNH Station

- Sie läuft auf deinem eigenen Raspberry Pi und speichert Spulen, Drucke, Zugangscodes und Kamera-Passwörter dort oder zeigt den Bestand
  deines Rechners. Mit Rechner und Handys verbindet sie sich nur im Heimnetz, gekoppelt und verschlüsselt.
- Ins Internet verbindet sie sich nur
  - zur Suche nach Updates und für den Filament-Katalog (beides auf GitHub), für Sicherheitsupdates von Raspberry Pi OS
    und für die Uhrzeit,
  - wenn du für die Ruhe-Anzeige einen Ort wählst: zum Wetterdienst Open-Meteo. Übertragen werden beim Suchen der
    eingegebene Ort und das Land, danach die auf etwa einen Kilometer gerundete Lage,
  - für einen Shop-Link, für Spoolman, für Mitteilungen über ntfy und für E-Mails über dein Postfach wie das Programm auf dem
    Rechner.

## Vorführung im Browser

Die [Vorführung im Browser](https://nikolaush76.github.io/FilMaNH-Demo/?lang=de) läuft vollständig auf deinem Gerät. Was du dort eingibst, wird nicht
übertragen und ist nach dem Neuladen weg. Dein Browser merkt sich nur Kleinigkeiten wie die gewählte Sprache. Ausgeliefert wird
die Seite über GitHub Pages. Dabei verarbeitet GitHub, wie bei jeder Webseite, technische Daten wie deine IP-Adresse; es gilt die
[Datenschutzerklärung von GitHub](https://docs.github.com/de/site-policy/privacy-policies/github-general-privacy-statement).

## Kontakt

Fragen zum Datenschutz über [Fehler melden](https://github.com/NikolausH76/FilMaNH/issues/new/choose).

---

# FilMaNH – Privacy

*As of 29 December 2026*

FilMaNH consists of a program for Mac and Windows, apps for iPhone and Android and the FilMaNH Station. None of them collects any data for the developer
or for third parties. There is no account, no advertising, no analytics and no tracking.

## Apps for iPhone and Android

- The app connects only to FilMaNH on your own computer or to your FilMaNH Station on your home network. The connection
  is encrypted and paired once by QR code. In this section, “computer” means either of them.
- Spools, prints, photos, customers and invoices are stored on your computer. The phone keeps the pairing, your settings (e.g.
  appearance) and a copy of the last state including spool photos, so the app can show something without a connection. When you open
  an invoice, the app stores it as a PDF on the phone so you can share it. **Unpair** deletes the pairing and the copy,
  from app version 1.8.1 also these PDFs; with older versions they are only removed by the system or when
  you delete the app.
- **Call**, **Email**, **Map** and **Website** on a customer hand that detail to the app that opens; its privacy statement
  applies there.
- **Camera:** to scan QR codes and barcodes and to take photos of your spools. Photos go only to your computer. On
  Android, Google's ML Kit reads the codes on the phone itself; the app sends nothing to Google (Android app 1.0.1 or
  later).
- **Local network:** only to reach the paired computer.
- **Manual** and **Report a problem** open GitHub in the browser; GitHub's privacy statement applies there.

## Program on the computer

- It reads your 3D printers on your home network and stores all data locally on your computer.
- On click it shows the live image of the printer camera and of your own network cameras, if you add any (from version
  2.9.0). The image goes from the camera to your computer and, if you open it there, to your paired phone or station. It is
  not stored. The password of your own camera is kept in the computer's keychain.
- While a phone is paired, it accepts encrypted connections on your home network; only paired phones get data.
- While **Allow station** (Settings › Station) is on, it also accepts connections from a FilMaNH Station and answers
  its search on your home network; only paired stations get data.
- It reads access codes, print files and filament profiles from Bambu Studio and OrcaSlicer on your computer. They stay on your computer.
- If your FilMaNH Station is the main device, it fetches the inventory and the printers' access codes from it. They also
  stay on your computer.
- It only connects to the internet
  - to check for updates and for the filament catalog (both on GitHub),
  - when you paste a shop link or scan one with your phone: to that shop's page (never to an address on your own
    network),
  - when you import spools from a Spoolman server or connect FilMaNH to Spoolman: to that server. With the connection,
    your spools and their usage are sent there,
  - when you check a customer's VAT ID: to the VIES service of the European Commission. The customer's number and, if
    entered, your own are sent,
  - when you turn on notifications **Even when the phone app is closed** (from version 2.8.0, off by default): to the service
    ntfy.sh or to your own ntfy server. The printer's name, the occasion (e.g. finished, the reason for a problem, maintenance
    due), for spools also the number and filament, and a random topic are sent, never the name of the print. Up to version
    2.8.0 only problems are sent, after that everything you have turned on for the phone. Anyone who knows the topic can read
    along. On the phone, the ntfy app receives them; its [privacy policy](https://docs.ntfy.sh/privacy/) applies there.
- It only sends email to customers if you set up your own mailbox under Settings › Email (from version 2.1.3), and only
  when you click **Send**: straight to your mail provider, encrypted. During setup it asks the domain of your address for
  the mail server. It never fetches mail; the password is kept in the computer's keychain, or encrypted on the station if
  that is the main device, which then does the sending. Without a mailbox it opens your mail program. It doesn't submit
  anything to the tax office.
- The Windows installer downloads Microsoft WebView2 (the Windows display component) if it is missing on the computer.

## FilMaNH Station

- It runs on your own Raspberry Pi and stores spools, prints, access codes and camera passwords there, or shows the inventory of your
  computer. It connects to computers and phones only on your home network, paired and encrypted.
- It only connects to the internet
  - to check for updates and for the filament catalog (both on GitHub), for Raspberry Pi OS security updates and for the
    time,
  - when you choose a place for the idle screen: to the weather service Open-Meteo. The place you enter and the country
    are sent when searching, after that the location rounded to about one kilometre,
  - for a shop link, for Spoolman, for notifications via ntfy and for email through your mailbox, like the program on the
    computer.

## Demo in the browser

The [demo in the browser](https://nikolaush76.github.io/FilMaNH-Demo/?lang=en) runs entirely on your device. What you enter there is not sent anywhere and is
gone after reloading. Your browser only remembers small things such as the chosen language. The page is served by GitHub Pages. As
with any website, GitHub processes technical data such as your IP address;
[GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) applies.

## Contact

Questions about privacy via [Report a problem](https://github.com/NikolausH76/FilMaNH/issues/new/choose).
