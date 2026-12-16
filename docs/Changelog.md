# Changelog

Die öffentlichen Releases liegen unter [Releases](https://github.com/Anigx/LED-Badge-ArdyMoon/releases). Ältere Versionen vor 1.5.6 waren interne Entwicklungsstände ohne öffentliches Release.

## 1.8.2 – 2026-12-16

Firmware **1.8.2**, App **1.6.2+40** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.8.2)). Assets: `LED-Badge-ArdyMoon-1.8.2-full.bin`, `LED-Badge-1.6.2+40.apk`.

**Firmware**

- **LED-Anzahl je Platine:** Neue Einstellung `mainLedCount` (1–75, Standard 51; BLE `0x1B`, `/values` `ledCount`, WebUI-Feld, lesend im Web-Flasher) für Platinen mit 51 oder 70–75 LEDs. Strombudget, Effekte, Boot-/Update-Kreis und App-Vorschau rechnen mit der echten Anzahl; `0x37` ist dynamisch (116 Byte bei 51, 164 bei 75). Eine alte App zeigt bei mehr als 51 LEDs das statische Bild.
- **Debug-Aktionen:** Neue BLE-Characteristic `0x3B` (`debug_action`) für E-Paper-Testseite, Panel leeren, Neuinitialisieren mit Vollrefresh, E-Paper-Werkszustand und Zurücksetzen aller Einstellungen (jeweils mit Rückfrage; Kopplung bleibt). Display-Aktionen laufen ausschließlich über die Display-Queue.
- **Diagnose erweitert:** `0x34` liefert zusätzlich CPU-Last je Kern und Heap-Gesamtgrößen (162 Byte, Version 1; alte 152-Byte-Pakete bleiben lesbar).
- **WebUI:** Einheitliche Anrede und „Tempo“-Beschriftung; die LED-Anzahl ist auf der Hauptseite einstellbar.

**App**

- **App-Update-Hinweis:** Die App liest `releases/latest` von GitHub und vergleicht die Version aus `LED-Badge-<Version>.apk` mit der installierten Version. Ist eine neuere verfügbar, klappt auf der Info-Seite unter „App-Version“ die Zeile „Update X verfügbar“ auf; ein Tipp öffnet die APK im Browser (ohne Browser wird der Link kopiert). Das Info-Symbol im LEDs-Reiter trägt dann oben rechts eine kleine rote 1. Geprüft wird beim Start, beim Öffnen der Info-Seite und bei Rückkehr in den Vordergrund; Offline-/GitHub-Fehler bleiben still.
- **Info-Seite aufgeräumt:** Nur noch „App-Version“, Hilfe-Links und Lizenzen. Die Zeilen Firmware, Verbindung und Badge, der Zusatztext unter „Hilfe und Support“ sowie „Diagnose kopieren“ mit Text sind entfernt.
- **Debug-Tab:** Abschnitt „Einstellungen“ mit dem Schrittregler „LED-Anzahl“ (früher im LEDs-Reiter); BLE-Latenz mit Einheit („0 Ereignisse“); Knöpfe für E-Paper- und System-Aktionen mit Rückfragen; Prozentanzeige für CPU/RAM/DMA/SPIFFS mit Absolutwert-Fallback; Werkzeuge (Log leeren, Diagnose neu laden, Bericht ohne SSID/IP/MAC kopieren).
- **E-Paper-Vorschau:** Der Name wird gleichmäßig skaliert statt gestreckt. Eine Warnzeile erscheint, wenn der WLAN-Dienst am Badge ausgefallen ist.

**Hinweise**

- Ab 1.8.0 geht das Firmware-Update über die App; von 1.7.7 oder älter einmal per Kabel auf 1.8.2 flashen.
- Der App-Update-Hinweis erscheint erst mit einer App ab 1.6.2+40 (eine ältere App kennt die Prüfung noch nicht).
- Nicht am Gerät abgenommen: die neuen Debug-Aktionsknöpfe (T-174), die Sichtprüfung der aufgeräumten Info-Seite und des Update-Hinweises (T-175), 75 LEDs auf einer passenden Platine und der Akkubetrieb (T-167).

## 1.8.1 – 2026-12-15

Firmware **1.8.1**, App **1.6.1+39** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.8.1)). Assets: `LED-Badge-ArdyMoon-1.8.1-full.bin`, `LED-Badge-1.6.1+39.apk`.

**Firmware**

- **Update-Anzeige:** Beim App-Update blinken alle LEDs zweimal grün, der Ring füllt sich einmal grün als Fortschritt, am Ende blinkt er zweimal grün (Fehler oder Abbruch: zweimal rot). Das Display zeigt „Firmware-Update – Bitte nicht ausschalten“ und danach wieder den normalen Inhalt. Beim Einschalten läuft ein grüner Kreis einmal um den Ring. Alle diese Animationen laufen mit fester Helligkeit 15 und nur bei eingeschalteten LEDs.
- **Name über die ganze Breite:** Der Name auf dem Display darf die volle Breite von 296 Pixeln nutzen (vorher 276).
- **Aufblitzen beim Einschalten behoben:** Beim Einschalten der LEDs leuchtete kurz die Helligkeit vom Start; außerdem gingen Daten an die LEDs, bevor deren Spannungsversorgung stabil war. Jetzt gilt die eingestellte Helligkeit, und die LEDs bekommen erst nach 100 ms Daten.
- **Strombudget:** Die Firmware schätzt den LED-Strom aus dem Bild und deckelt ihn auf 1,5 A bei 5 V, damit die Spannung bei hellen Effekten und hoher Helligkeit nicht einbricht. Sehr helle Bilder werden dafür etwas gedämpft.
- **Debug-Seite:** MODE und SAO zusammen 6 Sekunden halten zeigt vier Zeilen (Firmware, Laufzeit, Reset-Grund, Speicher, Bluetooth, Akku) für 60 Sekunden; das öffnet kein Koppelfenster.

**App**

- **Helligkeit 1 bis 100 %:** Der Regler beginnt bei 1 % (vorher 0 %, bei dem das Badge noch an war).
- **Name:** Das Namensfeld nimmt nur an, was auf das Display passt, und die Vorschau kürzt wie das Display.
- **Debug-Reiter:** Der Abschnitt „Animationen testen“ spielt Boot-Kreis, Update-Abfolge und Update-Fehler am Badge ab (Bluetooth-Characteristic `0x3A`).

**Hinweise**

- Die Update-Anzeige gehört zur Firmware, die das Update empfängt. Beim Update von 1.8.0 auf 1.8.1 ist sie noch nicht zu sehen.
- Ab 1.8.0 geht das Update über die App; von 1.7.7 oder älter einmal per Kabel flashen.
- Nicht geprüft: das Update 1.8.0 → 1.8.1 über die App (der Upload über den Rechner wurde geprüft), der E-Paper-Hinweis beim Update, ein echter Update-Abbruch, das 30-Minuten-Speicher-Gate und der Akkubetrieb mit dem Strombudget.
- Bekannt: Es gibt zwei Platinen-Versionen mit unterschiedlich vielen LEDs; Strombudget und LED-Vorschau der App rechnen noch mit 51 Pixeln.

## 1.8.0 – 2026-12-15

Firmware **1.8.0**, App **1.6.0+38** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.8.0)). Assets: `LED-Badge-ArdyMoon-1.8.0-full.bin`, `LED-Badge-1.6.0+38.apk`.

**Firmware**

- **Update aus der App:** Das Badge nimmt eine von der App gelieferte Firmware über das Badge-WLAN an und aktiviert sie nur, wenn die selbst berechnete SHA-256 stimmt ([Firmware-Update](Firmware-Update.md)).
- **Kein Heim-WLAN mehr:** Der WLAN-Client, der OTA-Check-in, der OTA-Server und die Upload-Seite `/update` sind entfallen. Es gibt nur noch das eigene Netz `LED-Badge`.
- **WebUI neu gestaltet:** Alle Seiten im Look der App; die Netzwerkseite ändert nur noch Name und Passwort des Access Points.
- ElegantOTA ist nicht mehr im Image enthalten.

**App**

- **Info-Seite:** Das „i“ oben rechts zeigt Versionen, Links zu Support, Anleitung und Releases, Lizenzen und „Diagnose kopieren“.
- **LEDs-Reiter aufgeräumt:** Akku auf der Zeile „Beleuchtung“, Farbkarten nur mit Reglern, LED-Modus als Aufklapper mit Suche und Filter (der Reiter „Modi“ entfällt). Regler ohne Wirkung im aktuellen Modus sind ausgeblendet.
- **Netzwerk im Reiter „Gerät“:** Name und Passwort des Access Points; Firmware-Update als Zeile unter „Version“.

**Hinweise**

- Von 1.7.7 oder älter wird 1.8.0 einmal per Kabel geflasht; danach geht das Update über die App.
- Nach dem Flashen muss das Badge unter Umständen einmal neu in der App gekoppelt werden (MODE 6 s). Das wurde am Gerät einmal beobachtet.
- Nicht geprüft: das Update 1.7.7 → 1.8.0 über die App.

## 1.7.7 – 2026-12-13

Firmware **1.7.7**, App **1.5.2+37** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.7.7)). Assets: `LED-Badge-ArdyMoon-1.7.7-full.bin`, `LED-Badge-1.5.2+37.apk`.

**Firmware**

- **Chip-Revision:** Die Debug-Ansicht zeigt jetzt die echte Revision (zum Beispiel v0.2) statt immer v0.0.

**App**

- **Regler live:** Helligkeit, Tempo, Dichte, Farbton und Sättigung wirken am Badge schon während du ziehst, nicht erst beim Loslassen.
- **QR-Karte aufgeräumt:** Ohne Statuszeile und Erklärtexte, das Symbol ist weiß.
- **Ruhigere Anzeige:** Der „Live“-Chip in Gerät und Debug entfällt. Sind die LEDs aus, werden auch USB-Kabel und E-Paper in der Vorschau abgedunkelt.

## 1.7.6 – 2026-12-13

Firmware **1.7.6**, App **1.5.1+36** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.7.6)). Assets: `LED-Badge-ArdyMoon-1.7.6-full.bin`, `LED-Badge-1.5.1+36.apk`.

**Firmware**

- Unverändert gegenüber 1.7.5 (nur neue Versionsnummer).

**App**

- **QR-Code-Karte einklappbar:** Sie sitzt jetzt unten im Display-Reiter und klappt weich auf und zu.
- **QR live in der Badge-Ansicht:** Sobald du in der QR-Karte etwas eingibst, siehst du den Code sofort oben in der Vorschau.
- **Ein Knopf statt zwei:** „Auf Badge anwenden“ schickt den QR-Code mit, wenn die Karte offen und der Link gültig ist.
- **Neu sortiert:** Badge-Ansicht, Inhalt, Bildoptionen, QR-Code. Bild, Massiv/Foto, Farben invertieren und Name in Rot stehen zusammen unter „Bildoptionen“.

## 1.7.5 – 2026-12-13

Firmware **1.7.5**, App **1.5.0+35** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.7.5)). Assets: `LED-Badge-ArdyMoon-1.7.5-full.bin`, `LED-Badge-1.5.0+35.apk`.

**Firmware**

- **Kaltstart ohne Akku:** Das Badge startet am USB zuverlässig. Die LEDs bleiben beim Einschalten kurz dunkel und fahren dann sanft auf eine niedrige Helligkeit.
- **Werksseite:** Nach einem ersten oder kompletten Flash zeigt das Display links „Connecting with the app“ und rechts einen QR-Code zur Release-Seite.
- **Bluetooth vor WLAN:** Der Access Point startet erst nach Bluetooth, damit das Badge für die App sichtbar bleibt.

**App**

- Unverändert 1.5.0+35 (Live-Vorschau, Massiv/Foto, QR-Code-Generator, Bild entfernen).

**Bekannt**

- Ohne gültige Akkumessung bleibt die Helligkeit niedrig; mit Akku gilt der eingestellte Wert.

## 1.7.4 – 2026-12-12

Firmware **1.7.4**, App **1.5.0+35** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.7.4)). Assets: `LED-Badge-ArdyMoon-1.7.4-full.bin`, `LED-Badge-1.5.0+35.apk`.

**Firmware**

- **Werksanzeige:** Nach dem ersten oder einem kompletten Flash zeigt das E-Paper „LED Badge“ rot mit je einem Stern links und rechts, darunter „Thank you“ und „for buying.“.
- **LED-Ausgabe:** Farbwechsel und LED-Bild hängen nicht mehr; beide LED-Stränge werden in einem Durchlauf ausgegeben.
- **Koppeln:** Wiederholte Pairing-Versuche im Koppelfenster führen nicht mehr zu einem Neustart.

**App**

- Unverändert 1.5.0+35 (Live-Vorschau, Massiv/Foto, Bild entfernen).

**Bekannt**

- Die Werksanzeige erscheint nur, wenn noch keine Anzeige gespeichert ist (Erstflash oder Komplettflash mit gelöschtem Speicher).

## 1.7.0 – 2026-12-11

Firmware **1.7.0**, App **1.5.0+35** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.7.0)). Assets: `LED-Badge-ArdyMoon-1.7.0-full.bin`, `LED-Badge-1.5.0+35.apk`.

**Firmware**

- **Live-Bild der LEDs:** Eine neue Bluetooth-Characteristic (`0x37`) sendet den aktuellen LED-Zustand mit rund 10 Bildern pro Sekunde, nur solange die App zusieht.
- **Bild entfernen:** `0x36` löscht das gespeicherte Display-Bild; die WebUI-Route `/delete-image` nutzt denselben Weg.
- **Textumbruch:** Lange Beschreibungen umbrechen in höchstens drei Zeilen und laufen nicht mehr unter das Bild; die vierte Zeile bleibt dem Telegram-Handle.

**App**

- **Live-Vorschau** auf der LEDs-Seite mit USB-Stecker bei angeschlossenem Kabel und leuchtender Lade-LED.
- **Bild entfernen** und **Display leeren** wirken mit „Auf Badge anwenden“ am Badge.
- **Massiv/Foto** als Umschalter für die Bildumrechnung; Massiv ist Standard und eignet sich für Logos.
- **Aufgeräumte Seiten:** Größenzeile unter dem Bild, Badge-/Transport-Zeilen im Bluetooth-Betrieb und die Kanal-Zeile der Firmware entfallen.

**Bekannt**

- Das Badge startet weiterhin nur mit angeschlossenem Akku zuverlässig.
- Ein zweites Badge, das OTA-Update von 1.6.4 und das Komplett-Image als Ganzes sind nicht geprüft.

## 1.6.4 – 2026-12-11

Firmware **1.6.4**, App **1.4.14+34** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.6.4)).

- **WLAN-Start nach der Bluetooth-Initialisierung:** behebt die Unsichtbarkeit des Badges auf einer Platine.
- **Passende Flash-Bibliotheken:** `dio_qspi` statt `qio_qspi`, damit das Dateisystem auf dem DIO-Flash wieder mountet.
- **Bildumrechnung Massiv/Foto** in der App; Massiv ist Standard.
- Releases enthalten seitdem nur Firmware und App, kein Quelltext- und kein Doku-Archiv.

## 1.6.3 – 2026-12-09

Firmware **1.6.3**, App **1.4.12+32** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.6.3)).

- **MIT-Lizenz** für den eigenen Code, Drittkomponenten in `LICENSES.md`.
- **DIO als Build-Default** für Bootloader und App.
- Erster Release im öffentlichen Doku-Repo; der Quelltext bleibt privat.

## 1.6.0 – 2026-12-08

Firmware **1.6.0**, App **1.4.9+29** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.6.0)).

**Firmware**

- **Effektdichte** für sieben Funkel-Modi: ein Regler (5–100 %) bestimmt, wie viele LEDs gleichzeitig leuchten. Wirkt in Funkeln, Glitzern, Feuerwerk, Konfetti, Regen, Matrix und Meteorschauer; die übrigen Modi ignorieren den Wert. Bleibt nach Neustart erhalten, über BLE (`0x1A`), WebUI und `/values` erreichbar.
- **Koppelmodus vergisst die alte Bindung:** MODE 6 s entwertet den bisherigen Besitzer, löscht alle Bluetooth-Bindungen und trennt Verbindungen, bevor das 60-s-Fenster öffnet. Damit lässt sich ein Badge auch mit veraltetem Telefon-Bond neu koppeln.
- Das Komplett-Image trägt den **DIO**-Header. QIO hatte auf einem Board einen Dauerreset ausgelöst.

**App**

- **Badge-Foto mit echtem Display-Inhalt:** Statt der Zeichnung zeigt die LEDs-Seite ein Foto des Badges; Name, Beschreibung, Telegram-Handle und Bild erscheinen an der Display-Position.
- **Bestätigungsdialoge mit Vollbild-Blur:** Entkoppeln und Neustart blurren den gesamten Hintergrund und dunkeln ihn zu etwa 50 % ab; der Dialog bleibt scharf, Abbrechen hat den Fokus.
- **Tempo bis 200 ms** (vorher 50 ms), schlankere Regler für Helligkeit, Tempo und Dichte.
- **Dichte nur in den passenden Modi:** Der Regler erscheint in 1.4.6–1.4.9 nur in den sieben Modi, die ihn auswerten.
- Die App heißt jetzt **LED Badge**; Paket-ID und Daten bleiben, ein Update installiert sich darüber.
- Ladelimit über BLE (0,5 / 1,0 / 1,5 / 2,0 A), Debug-Tab mit Live-Diagnose und Log-Konsole.

**Bekannt**

- Das Badge startet weiterhin nur mit angeschlossenem Akku zuverlässig.
- Die Wirkung der Effektdichte in allen sieben Modi und die Persistenz nach Neustart sind nicht am Gerät abgenommen.

## 1.5.8 – 2026-12-07

Firmware **1.5.8**, App **1.4.1+21** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.5.8)).

- **Bild-Upload über Bluetooth:** Jedes gängige Bild wird in der App auf 64 × 64 zugeschnitten, gedithert und als 574-Byte-BMP übertragen; Blöcke werden bei Ablehnung bis zu dreimal wiederholt.
- **Bild-Umrechnung im Browser:** Die WebUI rechnet Bilder im Browser um; die Firmware bleibt bei BMP und lehnt andere Formate mit `415` ab.
- **Bild-Renderer korrigiert:** Die gespiegelte Ausgabe im 1-Bit- und 8-Bit-Pfad ist behoben.
- Seitdem zeigen App und WebUI das Bild direkt als Vorschau.

## 1.5.6 – 2026-12-06

Firmware **1.5.6**, App **1.3.6+17** ([Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.5.6)).

- **Eingangsstromgrenze nach Quelle:** USB-SDP, keine Quelle und OTG bleiben bei 500 mA; ein erkanntes Ladegerät bekommt Ladegrenze + 500 mA, höchstens 2,5 A.
- **Ladelimit über BLE** (`0x17`): 0,5 / 1,0 / 1,5 / 2,0 A, direkt am BQ25895.
- **Debug-Schalter** in der Firmware-Karte, dauerhaft nach Freischaltung sichtbar.

## Frühere Versionen

| Version | Wichtigste Änderung |
|---|---|
| 1.5.5 | Debug-Schalter-Freischaltung und Ladestrom über BLE |
| 1.5.4 | Debug-Quellen (App-Ereignisse, Ladecontroller, System-Log) und persistenter Debug-Schalter |
| 1.5.3 | Erweiterte Diagnose als gepackte Characteristic `0x34` |
| 1.5.2 | Diagnose-Characteristic `0x33`, Farbwinkel-Korrektur, Debug-Tab |
| 1.5.1 | BLE-Advertising: 100 ms im Koppelfenster, 500 ms sonst |
| 1.5.0 | BLE als Hauptweg: GATT-Profil, Koppelfenster, ein Besitzer |
| 1.4.x | Modularisierung von Firmware, WebUI und OTA-Server; Settings-Schema, Upload-Grenzen, OTA v2 mit SHA-256 |
| 1.3.x | Erste Flutter-App mit HTTP-Adapter; Android- und Web-Build |

## Stand

Die öffentliche Version ist **1.8.2**. Die Firmware-Stände 1.6.1, 1.6.2 und 1.7.1–1.7.3 sind lokale, diagnostische Stände ohne öffentliches Release.
