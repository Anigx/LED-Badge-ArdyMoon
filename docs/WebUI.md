# WebUI

Die Firmware liefert eine kleine WebUI direkt aus dem Badge. Sie braucht keinen Server und keine App – nur einen Browser im Netz `LED-Badge`.

| Modus | Adresse |
|---|---|
| Access Point `LED-Badge` | `http://192.168.4.1` oder `http://badge.local` |

## Seiten

| Pfad | Inhalt |
|---|---|
| `/` | **LEDs:** Modus, Helligkeit, Tempo, Dichte, Primär- und Akzentfarbe (Farbton und Sättigung), Musikempfindlichkeit, LEDs ein/aus, LED-Anzahl (1–75) |
| `/network` | **Netzwerk:** AP-Name und AP-Passwort |
| `/display` | **Display:** Name, Beschreibung, Telegram-Handle, Bild-Upload, Farboptionen |
| `/test`, `/battery-test`, `/logs-test`, `/diagnose` | Diagnoseansichten für Akku, Logs und Laufzeitwerte |

Die Seiten laden ihre Werte live per `fetch()` und schreiben Änderungen sofort zurück. Modus und Helligkeit vom Gerät sind sofort in der WebUI sichtbar und umgekehrt.

## Bild hochladen

Auf der Display-Seite lässt sich ein beliebiges Bild auswählen. Der **Browser** schneidet es mittig auf ein Quadrat, skaliert auf 64 × 64, dithert es und baut daraus ein 574 Byte großes 1-Bit-BMP. Nur dieses BMP geht ans Badge.

- Die Firmware akzeptiert **nur BMP** mit vollständigem 54-Byte-Kopf; andere Formate werden mit `415` abgelehnt.
- Die Upload-Grenze liegt bei **512 KiB**.
- Ein abgebrochener Upload lässt das bisherige Bild stehen.
- Ein neues Bild ersetzt das alte.

Nach einem App-Neustart kennt die App das gespeicherte Bild nicht (es gibt keinen Rücklesekanal), das Badge behält es aber.

## Firmware-Update

Eine Upload-Seite für Firmware gibt es seit 1.8.0 nicht mehr (die frühere Seite `/update` ist entfallen). Updates spielt die App ein ([Firmware-Update](Firmware-Update.md)).

## Access Point ändern

Unter `/network` änderst du Name und Passwort des Netzes `LED-Badge`. Beim Speichern startet der Access Point mit den neuen Werten neu; danach verbindest du dich mit dem neuen Namen. Ein Heim-WLAN lässt sich nicht mehr eintragen.

## Grenzen

- **Keine Anmeldung:** Jeder im Netz `LED-Badge` kann LEDs schalten, den AP-Namen ändern, das Gerät neu starten und Firmware hochladen (`/ota/*`). Betreibe das Badge nur im vertrauenswürdigen Netz ([Sicherheit und Grenzen](Sicherheit-und-Grenzen.md)).
- Das AP-Passwort liegt im Klartext im Flash und wird über `/network-values` im Klartext ausgeliefert.
- Der Webserver läuft im Gerät; mehrere gleichzeitige Zugriffe sind möglich, aber nicht auf hohe Last ausgelegt.
- Die Diagnoseansichten zeigen Werte des Geräts, keine Historie.
- Ohne verbautes E-Paper-Panel bleiben Display-Änderungen unsichtbar, werden aber gespeichert.
