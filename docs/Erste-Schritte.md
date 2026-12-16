# Erste Schritte

Von der heruntergeladenen Datei zum laufenden Badge – in etwa zehn Minuten.

## 1. Vorbereiten

Du brauchst:

- ein **LED-Badge ArdyMoon** (ESP32-S3, 8 MB Flash) mit **angeschlossenem Akku**,
- ein USB-Datenkabel (kein reines Ladekabel),
- einen Rechner mit Python 3,
- optional ein Android-Telefon mit Bluetooth.

Das Badge startet nur mit Akku zuverlässig. Der 5-V-Boost der LEDs bricht sonst die USB-Versorgung beim Einschalten ein; das Gerät bleibt dunkel oder startet neu.

## 2. Firmware flashen

Lade aus dem [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) die Datei `LED-Badge-ArdyMoon-1.8.2-full.bin` herunter. Sie enthält Bootloader, Partitionstabelle und App.

1. **BOOT** gedrückt halten, **RESET** drücken, **BOOT** loslassen. Das Badge ist jetzt im Download-Modus.
2. Flashen (Port anpassen, unter Windows z. B. `COM5`, unter Linux `/dev/ttyACM0`):

   ```bash
   pip install esptool
   python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash --flash_mode dio 0x0 LED-Badge-ArdyMoon-1.8.2-full.bin
   ```

3. Nach `Hash of data verified` **RESET** drücken.

Hattest du das Badge schon mit der App gekoppelt, koppelst du es nach dem Flashen einmal neu (MODE 6 s, siehe Schritt 5).

Details, Einzeldateien und Prüfsummen: [Flashen](Flashen.md).

## 3. Erster Start

Nach dem Start öffnet das Badge ein eigenes WLAN:

| Feld | Wert |
|---|---|
| Netzwerk (SSID) | `LED-Badge` |
| Passwort | keines (ab Werk) |
| Adresse | `http://192.168.4.1` oder `http://badge.local` |

1. Mit dem Handy oder Rechner in das Netz `LED-Badge` einwählen.
2. Im Browser `http://192.168.4.1` öffnen.
3. Unter **Netzwerk** lassen sich Name und Passwort des Access Points ändern. Das Badge verbindet sich **nicht** mit deinem Heim-WLAN; es gibt nur das eigene Netz `LED-Badge`.

Das ist so gewollt und kein Fehler: Seit Firmware 1.8.0 gibt es keinen WLAN-Client mehr.

## 4. Erste Einstellungen

- **LEDs:** Modus, Helligkeit, Tempo, Dichte und Farben auf der Startseite der WebUI.
- **Display:** Name, Beschreibung, Telegram-Handle und ein Bild (die WebUI rechnet jedes gängige Bild auf 64 × 64 um).
- **Netzwerk:** AP-Name und AP-Passwort.

Die WebUI hat **keine Anmeldung**. Das Netz `LED-Badge` ist ab Werk offen; betreibe das Badge nur in vertrauenswürdiger Umgebung ([Sicherheit und Grenzen](Sicherheit-und-Grenzen.md)).

## 5. App koppeln (optional)

1. `LED-Badge-1.6.2+40.apk` aus dem Release installieren (Android 7+).
2. Am Badge **MODE 6 Sekunden** halten, bis die Status-LED **cyan** blinkt. Das Koppelfenster ist 60 Sekunden offen.
3. In der App **Badge koppeln** wählen, das Badge in der Liste antippen.
4. Nach dem Koppeln verbindet sich die App automatisch wieder.

Nach einem Flashen ist die alte Kopplung unter Umständen weg; dann einfach erneut koppeln. Das Koppelfenster schließt nach dem ersten erfolgreichen Koppeln. Ein zweites Telefon braucht ein neues Fenster. Details: [Bedienung](Bedienung.md) und [App](App.md).

## 6. Bedienung ohne App

| Taste | Wirkung |
|---|---|
| MODE kurz | nächster LED-Modus |
| COLOR | Primärfarbe weiter, Akzentfarbe automatisch als Gegenfarbe |
| BRIGHT | heller (in Stufen, Untergrenze 12) |
| SAO kurz | Display aktualisieren |
| SAO 1 s | LEDs ein/aus |
| BOOT 3 s | WLAN ein/aus |
| MODE 6 s | Bluetooth-Koppelfenster öffnen |

Alle Zeitfenster und Rückmeldungen: [Bedienung](Bedienung.md).

## Wenn etwas nicht klappt

- Kein COM-Port, Flashen bricht ab: [Fehlerbehebung](Fehlerbehebung.md#flash-modus-und-com-port).
- App findet das Badge nicht: [Fehlerbehebung](Fehlerbehebung.md#badge-wird-in-der-app-nicht-gefunden).
- WebUI nicht erreichbar: [Fehlerbehebung](Fehlerbehebung.md#webui-nicht-erreichbar).
