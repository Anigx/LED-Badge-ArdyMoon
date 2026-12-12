# WebUI

Die Firmware liefert eine kleine WebUI direkt aus dem Badge. Sie braucht keinen Server und keine App – nur einen Browser im selben Netz.

| Modus | Adresse |
|---|---|
| Access Point | `http://192.168.4.1` |
| Eigenes WLAN | `http://badge.local` oder die vom Router vergebene IP |

## Seiten

| Pfad | Inhalt |
|---|---|
| `/` | **LEDs:** Modus, Helligkeit, Tempo, Dichte, Primär- und Akzentfarbe (Farbton und Sättigung), Musikempfindlichkeit, LEDs ein/aus |
| `/network` | **Netzwerk:** WLAN-Zugang, AP-Name und AP-Passwort, Verbindungsstatus, Firmware-Version, OTA-Status, letzter Serverkontakt, Download-/Installationszustand |
| `/display` | **Display:** Name, Beschreibung, Telegram-Handle, Bild-Upload, Farboptionen |
| `/update` | **Lokales OTA:** Firmware-Datei hochladen, danach startet das Badge neu |
| `/test`, `/battery-test`, `/logs-test`, `/diagnose` | Diagnoseansichten für Akku, Logs und Laufzeitwerte |

Die Seiten laden ihre Werte live per `fetch()` und schreiben Änderungen sofort zurück. Modus und Helligkeit vom Gerät sind sofort in der WebUI sichtbar und umgekehrt.

## Bild hochladen

Auf der Display-Seite lässt sich ein beliebiges Bild auswählen. Der **Browser** schneidet es mittig auf ein Quadrat, skaliert auf 64 × 64, dithert es und baut daraus ein 574 Byte großes 1-Bit-BMP. Nur dieses BMP geht ans Badge.

- Die Firmware akzeptiert **nur BMP** mit vollständigem 54-Byte-Kopf; andere Formate werden mit `415` abgelehnt.
- Die Upload-Grenze liegt bei **512 KiB**.
- Ein abgebrochener Upload lässt das bisherige Bild stehen.
- Ein neues Bild ersetzt das alte.

Nach einem App-Neustart kennt die App das gespeicherte Bild nicht (es gibt keinen Rücklesekanal), das Badge behält es aber.

## Lokales OTA

`/update` ist die lokale Upload-Seite. Der Upload ist an eine kurze Sitzung mit Nonce und Request-ID gebunden und verlangt eine MD5-Prüfsumme; nach Erfolg startet das Badge in etwa zwei Sekunden neu. Für die reguläre Verteilung gibt es den [OTA-Server](OTA-Server.md).

## Netzwerk wechseln

Unter `/network` trägst du SSID und Passwort deines WLANs ein. Beim Speichern bleibt der Access Point offen, bis die Verbindung steht; schlägt sie fehl, bleibt das Badge über `LED-Badge` erreichbar. Beim Wechsel blockiert die WebUI nicht.

## Grenzen

- **Keine Anmeldung:** Jeder im selben Netz kann LEDs schalten, WLAN-Zugangsdaten auslesen, das Gerät neu starten und Firmware hochladen. Betreibe das Badge nur im vertrauenswürdigen Netz ([Sicherheit und Grenzen](Sicherheit-und-Grenzen.md)).
- Die WLAN-Zugangsdaten liegen im Klartext im Flash und werden über `/network-values` im Klartext ausgeliefert.
- Der Webserver läuft im Gerät; mehrere gleichzeitige Zugriffe sind möglich, aber nicht auf hohe Last ausgelegt.
- Die Diagnoseansichten zeigen Werte des Geräts, keine Historie.
- Ohne verbautes E-Paper-Panel bleiben Display-Änderungen unsichtbar, werden aber gespeichert.
