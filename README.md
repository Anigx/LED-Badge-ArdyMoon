# LED-Badge ArdyMoon

**ESP32-S3-LED-Namensschild mit 75 RGB-LEDs, 2,9"-E-Paper, WebUI und Android-App.**

Projekt und Gerät heißen **LED-Badge ArdyMoon**, die Android-App heißt **LED-Badge**.

[**Release v1.7.7**](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) · [**Doku**](docs/README.md) · Firmware **1.7.7** · App **1.5.2+37**

<p align="center">
  <img src="assets/badge.png" alt="LED-Badge ArdyMoon" width="760">
</p>

| LEDs & Dichte | Modi | Display | Gerät |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/01-leds-dichte.png" width="190" alt="LEDs-Seite mit Badge-Foto, E-Paper-Vorschau, Helligkeit, Tempo und Dichte"> | <img src="assets/screenshots/02-modi.png" width="190" alt="LED-Modi"> | <img src="assets/screenshots/03-display.png" width="190" alt="Display-Seite mit E-Paper-Vorschau"> | <img src="assets/screenshots/04-geraet.png" width="190" alt="Gerät mit Akku, Firmwareversion und Aktionen"> |

## Features

- 25 LED-Modi inkl. musikreaktiv
- **Live-Vorschau:** Die LEDs-Seite der App zeigt in Echtzeit, wie das Badge leuchtet, samt Status-LEDs, angestecktem USB-Kabel und Lade-LED
- **Effektdichte:** ein Regler bestimmt, wie viele LEDs in den sieben Funkel-Modi gleichzeitig leuchten
- **Farbspektrum:** Haupt- und Akzentfarbe stufenlos über Farbton und Sättigung (Sättigung 0 = Weiß)
- 2,9"-E-Paper mit Name, Text und **Bild**: jedes gängige Bild wird in der App zugeschnitten, als **Massiv** (geschlossene Flächen, für Logos und Grafiken) oder **Foto** (Punktraster) in Schwarz-Weiß umgerechnet und per Bluetooth übertragen
- WebUI und Android-App über Bluetooth
- BQ25895-Akkuüberwachung und Deep Sleep
- OTA-Updates über WLAN

## Flashen

1. [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) herunterladen: `LED-Badge-ArdyMoon-1.7.7-full.bin`
2. **BOOT** halten, **RESET** drücken, **BOOT** loslassen.
3. Flashen:

```bash
pip install esptool
python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash --flash_mode dio 0x0 LED-Badge-ArdyMoon-1.7.7-full.bin
```

4. **Akku anschließen**, dann das Badge einschalten. Ohne Akku startet es nicht zuverlässig.
5. Mit WLAN `LED-Badge` verbinden (ab Werk ohne Passwort) und `http://192.168.4.1` öffnen.
6. APK installieren, **MODE 6 s** halten, in der App koppeln.

Nur für **ESP32-S3 mit 8 MB Flash**. Einzeldateien (mit `--flash_mode dio`) und Prüfsummen stehen im Release.

**DIO ist Pflicht.** Seit Firmware 1.6.3 tragen Bootloader **und** App den Flash-Modus DIO. Bis 1.6.2 trug nur der Bootloader DIO, das App-Image aber QIO; ein Board lief damit in einen Dauerreset. Deshalb immer `--flash_mode dio` angeben, auch bei Einzeldateien.

## Neu in 1.7.7

- **Regler live:** Helligkeit, Tempo, Dichte und Farben wirken am Badge schon während du ziehst.
- **QR-Code:** Die Karte sitzt unten im Display-Reiter, klappt weich auf und zu und zeigt den Code live in der Badge-Ansicht. „Auf Badge anwenden“ schickt ihn mit.
- **Ruhigere App:** Kein „Live“-Chip mehr, USB-Kabel und E-Paper dimmen mit, wenn die LEDs aus sind.
- **Chip-Revision:** Die Debug-Ansicht zeigt die echte Revision statt v0.0.

| QR live in der Badge-Ansicht | QR-Karte aufgeklappt | Neue Reihenfolge |
|:---:|:---:|:---:|
| <img src="assets/screenshots/03-display.png" width="190" alt="Display-Seite mit QR-Code live in der Badge-Ansicht"> | <img src="assets/screenshots/06-qr-karte.png" width="190" alt="Aufgeklappte QR-Karte mit Plattform-Chips und Link"> | <img src="assets/screenshots/07-display-unten.png" width="190" alt="Bildoptionen, eingeklappte QR-Karte und Auf Badge anwenden"> |

Dateien und Download: [Release v1.7.7](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest).

## Hinweise

- Die APK ist **debug-signiert**, nicht Play-Store-fähig.
- WebUI und OTA haben **keine Anmeldung** - nur im vertrauenswürdigen Netz betreiben.
- Der OTA-Check-in sendet Geräte-ID, Version, SSID und öffentliche IP an `ota.ardyconnect.com`.
- Der eigene Code steht seit 2026-12-09 unter der **MIT-Lizenz** ([LICENSE](LICENSE)); Fremdlizenzen und offene Punkte stehen in [LICENSES.md](LICENSES.md). Dieses Repository enthält Dokumentation und Release-Assets, **keinen Quelltext**; die Release-Assets enthalten nur Firmware und App (kein Quelltext, kein Doku-Archiv).

**Mehr:** [Doku](docs/README.md) · [Hardware](docs/Hardware.md) · [Fehlerbehebung](docs/Fehlerbehebung.md)
