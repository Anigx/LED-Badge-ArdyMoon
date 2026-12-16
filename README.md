# LED-Badge ArdyMoon

**ESP32-S3-LED-Namensschild mit 75 RGB-LEDs, 2,9"-E-Paper, WebUI und Android-App.**

Projekt und Gerät heißen **LED-Badge ArdyMoon**, die Android-App heißt **LED-Badge**.

[**Release v1.8.2**](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) · [**Doku**](docs/README.md) · Firmware **1.8.2** · App **1.6.2+40**

<p align="center">
  <img src="assets/badge.png" alt="LED-Badge ArdyMoon" width="760">
</p>

| LEDs | LED-Modus | Display | Gerät |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/01-leds.png" width="190" alt="LEDs-Seite mit Badge-Foto, E-Paper-Vorschau, Akku, Helligkeit, Tempo und Farben"> | <img src="assets/screenshots/02-modi.png" width="190" alt="LED-Modus aufgeklappt mit Suche und Filter"> | <img src="assets/screenshots/03-display.png" width="190" alt="Display-Seite mit E-Paper-Vorschau"> | <img src="assets/screenshots/04-geraet.png" width="190" alt="Gerät mit Akku, Verbindung, Access Point und Kennung"> |

## Features

- 25 LED-Modi inkl. musikreaktiv, in der App mit Suche und Filter
- **Live-Vorschau:** Die LEDs-Seite der App zeigt in Echtzeit, wie das Badge leuchtet, samt Status-LEDs, angestecktem USB-Kabel und Lade-LED
- **Effektdichte:** ein Regler bestimmt, wie viele LEDs in den sieben Funkel-Modi gleichzeitig leuchten
- **Farbspektrum:** Haupt- und Akzentfarbe stufenlos über Farbton und Sättigung (Sättigung 0 = Weiß)
- 2,9"-E-Paper mit Name, Text und **Bild**: jedes gängige Bild wird in der App zugeschnitten, als **Massiv** (geschlossene Flächen, für Logos und Grafiken) oder **Foto** (Punktraster) in Schwarz-Weiß umgerechnet und per Bluetooth übertragen
- **QR-Code** für das E-Paper direkt aus der App
- **LED-Anzahl je Platine:** 51 oder 70–75 LEDs einstellbar; Effekte, Strombudget, Boot-/Update-Kreis und App-Vorschau rechnen mit der echten Anzahl
- **App-Update-Hinweis:** Ist auf GitHub Releases eine neuere App verfügbar, klappt die Info-Seite die Update-Zeile auf und das Info-Symbol trägt eine rote 1
- WebUI im Gerät (über das eigene WLAN `LED-Badge`) und Android-App über Bluetooth
- **Firmware-Update aus der App:** Die App lädt die neue Firmware aus dem GitHub-Release, verbindet sich kurz mit dem Badge-WLAN und spielt sie ein
- BQ25895-Akkuüberwachung und Deep Sleep

## Flashen

1. [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) herunterladen: `LED-Badge-ArdyMoon-1.8.2-full.bin`
2. **BOOT** halten, **RESET** drücken, **BOOT** loslassen.
3. Flashen:

```bash
pip install esptool
python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash --flash_mode dio 0x0 LED-Badge-ArdyMoon-1.8.2-full.bin
```

4. **Akku anschließen**, dann das Badge einschalten. Ohne Akku startet es nicht zuverlässig.
5. APK installieren, **MODE 6 s** halten, in der App koppeln. Nach dem Flashen muss das Badge einmal neu in der App gekoppelt werden.
6. Optional: Mit WLAN `LED-Badge` verbinden (ab Werk ohne Passwort) und `http://192.168.4.1` öffnen.

Nur für **ESP32-S3 mit 8 MB Flash**. Einzeldateien (mit `--flash_mode dio`) und Prüfsummen stehen im Release.

**DIO ist Pflicht.** Seit Firmware 1.6.3 tragen Bootloader **und** App den Flash-Modus DIO. Bis 1.6.2 trug nur der Bootloader DIO, das App-Image aber QIO; ein Board lief damit in einen Dauerreset. Deshalb immer `--flash_mode dio` angeben, auch bei Einzeldateien.

**Von 1.7.7 oder älter** flasht du 1.8.2 einmal per Kabel. Danach geht das Aktualisieren über die App.

## Neu in 1.8.2

- **LED-Anzahl je Platine:** Die Einstellung „LED-Anzahl“ (1–75, Standard 51) passt Effekte, Strombudget, Boot-/Update-Kreis und App-Vorschau an Platinen mit 51 oder 70–75 LEDs an. In der App steht der Regler im Debug-Tab unter „Einstellungen“, außerdem in WebUI und Web-Flasher.
- **Debug-Aktionen und Prozentwerte:** Im Debug-Tab der App lassen sich E-Paper testen/leeren/neu initialisieren, Werkeinstellungen und alle Einstellungen zurücksetzen (jeweils mit Rückfrage); die Diagnose zeigt CPU-Last je Kern sowie RAM, DMA und SPIFFS in Prozent und kann ohne SSID/IP/MAC kopiert werden.
- **App-Update-Hinweis:** Die Info-Seite prüft GitHub Releases. Ist eine neuere App verfügbar, klappt unter „App-Version“ die Zeile „Update verfügbar“ auf (Tipp öffnet die APK im Browser) und am Info-Symbol im LEDs-Reiter erscheint oben rechts eine kleine rote 1.
- **Info-Seite aufgeräumt:** Sie zeigt nur noch App-Version, Hilfe-Links und Lizenzen; die früheren Zeilen Firmware/Verbindung/Badge, der Hilfe-Erklärtext und „Diagnose kopieren“ sind entfernt. Die E-Paper-Namensvorschau skaliert gleichmäßig.

| LEDs | Display | Info-Seite |
|:---:|:---:|:---:|
| <img src="assets/screenshots/01-leds.png" width="190" alt="LEDs-Seite mit Live-Vorschau, Helligkeit, Tempo und Farben"> | <img src="assets/screenshots/03-display.png" width="190" alt="Display-Seite mit E-Paper-Vorschau"> | <img src="assets/screenshots/08-info.png" width="190" alt="Info-Seite mit App-Version, Hilfe-Links und Lizenzen"> |

Dateien und Download: [Release v1.8.2](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest).

## Hinweise

- Die APK ist **debug-signiert**, nicht Play-Store-fähig.
- WebUI und Firmware-Upload (`/ota/*`) haben **keine Anmeldung** - nur in der Nähe des Badges betreiben; das WLAN `LED-Badge` ist ab Werk offen.
- Seit 1.8.0 verbindet sich das Badge mit keinem Server mehr; der frühere OTA-Check-in an `ota.ardyconnect.com` ist entfallen.
- Der eigene Code steht seit 2026-12-09 unter der **MIT-Lizenz** ([LICENSE](LICENSE)); Fremdlizenzen und offene Punkte stehen in [LICENSES.md](LICENSES.md). Dieses Repository enthält Dokumentation und Release-Assets, **keinen Quelltext**; die Release-Assets enthalten nur Firmware und App (kein Quelltext, kein Doku-Archiv).

**Mehr:** [Doku](docs/README.md) · [Hardware](docs/Hardware.md) · [Fehlerbehebung](docs/Fehlerbehebung.md)
