# LED-Badge ArdyMoon

**ESP32-S3-LED-Namensschild mit 75 RGB-LEDs, 2,9"-E-Paper, WebUI und Android-App.**

[**Release v1.5.8**](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) · [**Wiki**](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki) · Firmware **1.5.8** · App **1.4.1+21**

<p align="center">
  <img src="assets/badge.svg" alt="ArdyMoon Badge" width="760">
</p>

| Farbe | Modi | Display & Bild | Gerät |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/01-farbe.png" width="190" alt="Farbspektrum für Haupt- und Akzentfarbe"> | <img src="assets/screenshots/02-modi.png" width="190" alt="LED-Modi"> | <img src="assets/screenshots/03-display-bild.png" width="190" alt="Display mit Bild-Upload"> | <img src="assets/screenshots/04-geraet.png" width="190" alt="Gerät mit Akku und Firmware"> |

## Features

- 25 LED-Modi inkl. musikreaktiv
- **Farbspektrum:** Haupt- und Akzentfarbe stufenlos über Farbton und Sättigung (Sättigung 0 = Weiß)
- 2,9"-E-Paper mit Name, Text und **Bild**: jedes gängige Bild wird in der App zugeschnitten, gedithert und per Bluetooth übertragen
- WebUI und Android-App über Bluetooth
- BQ25895-Akkuüberwachung und Deep Sleep
- OTA-Updates über WLAN

## Flashen

1. [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) herunterladen: `ArdyMoon-1.5.8-full.bin`
2. **BOOT** halten, **RESET** drücken, **BOOT** loslassen.
3. Flashen:

```bash
pip install esptool
python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash --flash_mode dio 0x0 ArdyMoon-1.5.8-full.bin
```

4. **Akku anschließen**, dann das Badge einschalten. Ohne Akku startet es nicht zuverlässig.
5. Mit WLAN `LED-Badge` verbinden (ab Werk ohne Passwort) und `http://192.168.4.1` öffnen.
6. APK installieren, **MODE 6 s** halten, in der App koppeln.

Nur für **ESP32-S3 mit 8 MB Flash**. Einzeldateien (mit `--flash_mode dio`) und Prüfsummen stehen im Release.

## Hinweise

- Die APK ist **debug-signiert**, nicht Play-Store-fähig.
- WebUI und OTA haben **keine Anmeldung** - nur im vertrauenswürdigen Netz betreiben.
- Der OTA-Check-in sendet Geräte-ID, Version, SSID und öffentliche IP an `ota.ardyconnect.com`.
- Keine Projektlizenz; Fremdlizenzen in [LICENSES.md](LICENSES.md).

**Mehr:** [Wiki](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki) · [Hardware](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Hardware) · [Fehlerbehebung](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Fehlerbehebung)
