# LED-Badge ArdyMoon

**ESP32-S3-LED-Namensschild mit 75 RGB-LEDs, 2,9"-E-Paper, WebUI und Android-App.**

Projekt und Gerät heißen **LED-Badge ArdyMoon**, die Android-App heißt **LED-Badge**.

[**Release v1.6.4**](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) · [**Wiki**](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki) · Firmware **1.6.4** · App **1.4.14+34**

<p align="center">
  <img src="assets/badge.png" alt="LED-Badge ArdyMoon" width="760">
</p>

| LEDs & Dichte | Modi | Display | Gerät |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/01-leds-dichte.png" width="190" alt="LEDs-Seite mit Badge-Foto, E-Paper-Vorschau, Helligkeit, Tempo und Dichte"> | <img src="assets/screenshots/02-modi.png" width="190" alt="LED-Modi"> | <img src="assets/screenshots/03-display.png" width="190" alt="Display-Seite mit E-Paper-Vorschau"> | <img src="assets/screenshots/04-geraet.png" width="190" alt="Gerät mit Akku, Firmwareversion und Aktionen"> |

## Features

- 25 LED-Modi inkl. musikreaktiv
- **Effektdichte:** ein Regler bestimmt, wie viele LEDs in den sieben Funkel-Modi gleichzeitig leuchten
- **Farbspektrum:** Haupt- und Akzentfarbe stufenlos über Farbton und Sättigung (Sättigung 0 = Weiß)
- 2,9"-E-Paper mit Name, Text und **Bild**: jedes gängige Bild wird in der App zugeschnitten, als **Massiv** (geschlossene Flächen, für Logos und Grafiken) oder **Foto** (Punktraster) in Schwarz-Weiß umgerechnet und per Bluetooth übertragen
- WebUI und Android-App über Bluetooth
- BQ25895-Akkuüberwachung und Deep Sleep
- OTA-Updates über WLAN

## Flashen

1. [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) herunterladen: `LED-Badge-ArdyMoon-1.6.4-full.bin`
2. **BOOT** halten, **RESET** drücken, **BOOT** loslassen.
3. Flashen:

```bash
pip install esptool
python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash --flash_mode dio 0x0 LED-Badge-ArdyMoon-1.6.4-full.bin
```

4. **Akku anschließen**, dann das Badge einschalten. Ohne Akku startet es nicht zuverlässig.
5. Mit WLAN `LED-Badge` verbinden (ab Werk ohne Passwort) und `http://192.168.4.1` öffnen.
6. APK installieren, **MODE 6 s** halten, in der App koppeln.

Nur für **ESP32-S3 mit 8 MB Flash**. Einzeldateien (mit `--flash_mode dio`) und Prüfsummen stehen im Release.

**DIO ist Pflicht.** Seit Firmware 1.6.3 tragen Bootloader **und** App den Flash-Modus DIO. Bis 1.6.2 trug nur der Bootloader DIO, das App-Image aber QIO; ein Board lief damit in einen Dauerreset. Deshalb immer `--flash_mode dio` angeben, auch bei Einzeldateien.

## Neu in 1.6.4

- **Badge war auf manchen Platinen unsichtbar:** Das WLAN startete parallel zur Bluetooth-Initialisierung. Auf einer von zwei baugleichen Platinen sendete der Bluetooth-Controller dadurch nichts, obwohl die Firmware „Advertising aktiv“ meldete. Das WLAN startet jetzt erst nach Bluetooth.
- **Einstellungen und Display-Inhalte werden gespeichert:** Die Firmware wurde mit Bibliotheken für einen anderen Flash-Modus gebaut, als im Image steht (DIO). Auf einer Platine las sie den Flash dadurch falsch, das Dateisystem ließ sich nicht einbinden, und „Auf Badge anwenden“ speicherte nichts. Die Bibliotheken passen jetzt zum DIO-Modus. Auf einem Board, dessen Dateisystem bisher nicht lief, wird es beim ersten Start einmalig neu angelegt (rund 10 Sekunden).
- **App 1.4.14+34: Bilder massiv statt Punktraster.** Beim Bild gibt es einen Umschalter **Massiv | Foto**. Massiv (Standard) macht jede nicht fast weiße Farbe schwarz, ohne Punktmuster, für Logos und Grafiken. Foto behält das bisherige Raster. Die WebUI rechnet Bilder weiterhin als Raster um.

Zuvor in 1.6.3: DIO als Build-Default, System-Log mit 32 Zeilen, strengere Bildprüfung, Skia/OpenGL statt Impeller in der App. Details und Dateiliste: [Release v1.6.4](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest).

## Hinweise

- Die APK ist **debug-signiert**, nicht Play-Store-fähig.
- WebUI und OTA haben **keine Anmeldung** - nur im vertrauenswürdigen Netz betreiben.
- Der OTA-Check-in sendet Geräte-ID, Version, SSID und öffentliche IP an `ota.ardyconnect.com`.
- Der eigene Code steht seit 2026-12-09 unter der **MIT-Lizenz** ([LICENSE](LICENSE)); Fremdlizenzen und offene Punkte stehen in [LICENSES.md](LICENSES.md). Dieses Repository enthält Dokumentation und Release-Assets, **keinen Quelltext**; die Release-Assets enthalten nur Firmware und App (kein Quelltext, kein Doku-Archiv).

**Mehr:** [Wiki](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki) · [Hardware](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Hardware) · [Fehlerbehebung](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Fehlerbehebung)
