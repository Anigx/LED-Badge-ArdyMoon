# LED-Badge ArdyMoon

**Ein selbstgebautes LED-Namensschild auf ESP32-S3-Basis: 75 adressierbare RGB-LEDs, 2,9"-E-Paper, fünf Status-LEDs, Akkuüberwachung, WebUI im Gerät und eine Flutter-App für Android.**

<p align="center">
  <img src="assets/badge.svg" alt="ArdyMoon Badge mit E-Paper und 75 LEDs" width="760">
</p>

[**Release v1.5.6 herunterladen**](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) · [**Wiki mit Anleitungen**](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki) · Firmware **1.5.6** · App **1.3.6+17**

## Was ist das?

Das Badge zeigt auf 75 WS2812B-LEDs 25 Animationsmodi – vom Regenbogen über Feuer und Matrix bis zum musikreaktiven Modus. Auf dem E-Paper stehen Name, Beschreibung, Telegram-Handle und ein 64×64-Bild. Vier Tasten und die BOOT-Taste steuern Modus, Farbe, Helligkeit, Display und WLAN, ohne dass ein Browser nötig ist. Die WebUI im Gerät konfiguriert alles per Handy oder Rechner; die App steuert dasselbe über Bluetooth.

- **25 LED-Modi** inkl. musikreaktivem Modus über ein MAX4466-Mikrofon
- **2,9"-E-Paper** (296×128, drei Farben) mit Name, Text und Bild
- **WebUI im Gerät** für LEDs, WLAN, Display, Diagnose und lokales OTA
- **Android-App** mit Steuerung, Modi, Display-Vorschau, Geräteansicht und Debug-Tab
- **BLE-Kopplung** über ein 60-Sekunden-Fenster (MODE 6 s halten)
- **BQ25895-Akkuüberwachung** mit Warnstufen, Ladezustand und Deep Sleep
- **OTA-Server** (Flask) für Firmware-Updates über WLAN

## Screenshots

Aufgenommen auf einem Galaxy A70 mit App 1.3.6+17, per Bluetooth mit dem Badge verbunden. Die Screenshots zeigen den 1.5.5-Stand; Firmware 1.5.6 ändert nur die quellenabhängige Eingangsstromgrenze.

| LEDs / Steuerung | Gerät |
|:---:|:---:|
| <img src="assets/screenshots/01-steuerung.png" width="300" alt="App: LEDs und Steuerung"> | <img src="assets/screenshots/02-geraet.png" width="300" alt="App: Geräteansicht"> |
| **Debug** | **Log-Quellen** |
| <img src="assets/screenshots/03-debug.png" width="300" alt="App: Debug-Ansicht"> | <img src="assets/screenshots/04-log-quellen.png" width="300" alt="App: Log-Quellen"> |

## Hardware

| Teil | Anbindung |
|---|---|
| ESP32-S3, **8 MB Flash** | PlatformIO-Board `esp32-s3-devkitc-1` |
| 75 WS2812B (GRB) | GPIO 16 |
| 5 Status-LEDs | GPIO 15 |
| E-Paper 2,9" 296×128 (3 Farben) | SPI: SDA 11, SCL 12, BUSY 13, RES 8, DC 9, CS 10 |
| BQ25895-Ladecontroller | I²C 0x6A: SDA 45, SCL 46, INT 3 |
| Tasten | MODE 7, COLOR 6, BRIGHT 5, SAO 4, BOOT 0 |
| Mikrofon (MAX4466) | GPIO 34 |
| Boost-Freigabe | GPIO 35 |

> Das Release ist **nur für die 8-MB-Variante** gebaut. Andere Flash-Größen brauchen eine eigene Partitionstabelle und ein eigenes Image.

## Schnellstart

### 1. Firmware flashen

Lade aus dem [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) die Datei `ArdyMoon-1.5.6-full.bin`. Sie enthält Bootloader, Partitionstabelle und App-Image in einer Datei.

```bash
pip install esptool
python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash 0x0 ArdyMoon-1.5.6-full.bin
```

Unter Linux/macOS ist der Port z. B. `/dev/ttyACM0` oder `/dev/ttyUSB0`. Beim Badge ggf. **BOOT halten und RESET drücken**, um in den Download-Modus zu kommen.

Alternativ lassen sich die vier Einzeldateien flashen:

| Datei | Adresse |
|---|---|
| `bootloader.bin` | `0x0000` |
| `partitions.bin` | `0x8000` |
| `boot_app0.bin` | `0xe000` |
| `firmware.bin` | `0x10000` |

```bash
python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash \
  0x0 bootloader.bin 0x8000 partitions.bin 0xe000 boot_app0.bin 0x10000 firmware.bin
```

Die Prüfsummen aller Dateien stehen in `SHA256SUMS.txt` im Release.

### 2. Erster Start

1. Badge einschalten. Es öffnet den Access Point **`LED-Badge`** – ab Werk **ohne Passwort**. Name und Passwort lassen sich in der WebUI ändern; ein dort gesetztes AP-Passwort bleibt nach dem Neustart erhalten.
2. Mit dem Handy verbinden und `http://192.168.4.1` oder `http://badge.local` öffnen.
3. Unter **Netzwerk** die WLAN-Zugangsdaten eintragen. Danach ist das Badge im Heimnetz erreichbar.

### 3. App installieren

Die App liegt als `ArdyMoon-1.3.6+17.apk` im Release. Sie ist mit dem Flutter-Debug-Schlüssel signiert, nicht Play-Store-fähig und läuft ab Android 7 (minSdk 24).

```bash
adb install -r ArdyMoon-1.3.6+17.apk
```

Oder die APK aufs Handy kopieren und dort öffnen. Ist eine ältere, anders signierte APK installiert, muss sie vorher deinstalliert werden.

**Koppeln:** MODE am Badge **6 Sekunden** halten, bis die Status-LED cyan blinkt und das E-Paper „Koppelmodus“ zeigt. In der App **„Badge koppeln“** wählen und das Badge in der Liste antippen.

## WebUI

| Pfad | Inhalt |
|---|---|
| `/` | LED-Modus, Helligkeit, Tempo, Farben, Musikempfindlichkeit |
| `/network` | WLAN, Access Point, OTA-Status, Firmware-Version |
| `/display` | Name, Beschreibung, Telegram, Bild-Upload |
| `/update` | lokale Firmware-Datei hochladen |
| `/diagnose`, `/test`, `/battery-test`, `/logs-test` | Diagnoseansichten |

## OTA-Server

Der Flask-Server gehört zum Quelltext und liegt im Quelltext-Archiv des Releases. Er verteilt Firmware an die Badges, sammelt Check-ins und hat eine kleine Verwaltungsoberfläche. Für eigene Updates:

```bash
pip install -r requirements.txt
python src/ota_server.py      # http://localhost:5000
```

Der Firmware-Client verlangt für Check-in und Download **HTTPS** mit vertrauenswürdigem Zertifikat. Vor den Flask-Server gehört deshalb ein TLS-Terminator. Details stehen in `OTA_README.md` im Quelltext-Archiv.

## Datenschutz

Beim OTA-Check-in sendet das Badge seine Geräte-ID (aus der MAC-Adresse), die Firmwareversion und die **SSID** des verbundenen WLANs an `https://ota.ardyconnect.com/api/device_checkin`. Der Server sieht außerdem die öffentliche IP-Adresse. Das ist der Update-Server dieses Projekts.

Wer das nicht möchte, konfiguriert kein WLAN oder blockiert den Host im Netzwerk. Ohne WLAN läuft das Badge weiter im Access-Point-Modus, dann findet kein Check-in statt.

## Sicherheit und Grenzen

- **WebUI und OTA-Server haben keine Anmeldung.** Jeder im selben Netz kann LEDs schalten, Einstellungen ändern, das Gerät neu starten oder Firmware hochladen. Nur in einem vertrauenswürdigen Netz betreiben.
- Die **APK ist debug-signiert** und nicht für den Play Store gedacht. Updates über eine anders signierte APK schlagen fehl.
- Firmware 1.5.6 ist der veröffentlichte Stand. Die App 1.3.6+17 wurde am Gerät mit Firmware 1.5.5 geprüft; 1.5.6 hebt nur die Eingangsstromgrenze quellenabhängig an.
- Ein iOS-Build der App wurde nie erzeugt und ist nicht getestet.
- Es gibt noch **keine Projektlizenz**; alle Rechte liegen beim Autor.

## Quelltext und Lizenzen

Dieses Repo enthält bewusst nur README, Wiki und Release-Dateien. Der vollständige Quelltext von Firmware **1.5.6** und App **1.3.6+17** liegt als `ArdyMoon-1.5.6-source.tar.gz` im Release.

Die Firmware nutzt unter anderem GxEPD2 (GPL-3.0), ElegantOTA (AGPL-3.0), ESPAsyncWebServer und AsyncTCP (LGPL-3.0) sowie den Arduino-Core (LGPL-2.1). Lizenztexte und Quelltext-Hinweise stehen in [LICENSES.md](LICENSES.md) und im Quelltext-Archiv.

## Wiki

- [Erste Schritte](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Erste-Schritte)
- [Flashen](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Flashen)
- [Hardware](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Hardware)
- [Bedienung](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Bedienung)
- [LED-Modi](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/LED-Modi)
- [WebUI](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/WebUI)
- [App](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/App)
- [OTA-Server](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/OTA-Server)
- [Fehlerbehebung](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Fehlerbehebung)
- [Sicherheit und Grenzen](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Sicherheit-und-Grenzen)
- [Changelog](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Changelog)
