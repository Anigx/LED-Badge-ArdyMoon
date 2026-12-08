# LED-Badge ArdyMoon

**ESP32-S3-LED-Namensschild mit 75 RGB-LEDs, 2,9"-E-Paper, WebUI und Android-App.**

[**Release v1.6.0**](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) · [**Wiki**](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki) · Firmware **1.6.0** · App **1.4.9+29**

<p align="center">
  <img src="assets/badge.svg" alt="ArdyMoon Badge" width="760">
</p>

| LEDs & Dichte | Modi | Display | Gerät |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/01-leds-dichte.png" width="190" alt="LEDs-Seite mit Badge-Foto, E-Paper-Vorschau, Helligkeit, Tempo und Dichte"> | <img src="assets/screenshots/02-modi.png" width="190" alt="LED-Modi"> | <img src="assets/screenshots/03-display.png" width="190" alt="Display-Seite mit E-Paper-Vorschau"> | <img src="assets/screenshots/04-geraet.png" width="190" alt="Gerät mit Akku, Firmwareversion und Aktionen"> |

## Features

- 25 LED-Modi inkl. musikreaktiv
- **Effektdichte:** ein Regler bestimmt, wie viele LEDs in den sieben Funkel-Modi gleichzeitig leuchten
- **Farbspektrum:** Haupt- und Akzentfarbe stufenlos über Farbton und Sättigung (Sättigung 0 = Weiß)
- 2,9"-E-Paper mit Name, Text und **Bild**: jedes gängige Bild wird in der App zugeschnitten, gedithert und per Bluetooth übertragen
- WebUI und Android-App über Bluetooth
- BQ25895-Akkuüberwachung und Deep Sleep
- OTA-Updates über WLAN

## Flashen

1. [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) herunterladen: `ArdyMoon-1.6.0-full.bin`
2. **BOOT** halten, **RESET** drücken, **BOOT** loslassen.
3. Flashen:

```bash
pip install esptool
python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash --flash_mode dio 0x0 ArdyMoon-1.6.0-full.bin
```

4. **Akku anschließen**, dann das Badge einschalten. Ohne Akku startet es nicht zuverlässig.
5. Mit WLAN `LED-Badge` verbinden (ab Werk ohne Passwort) und `http://192.168.4.1` öffnen.
6. APK installieren, **MODE 6 s** halten, in der App koppeln.

Nur für **ESP32-S3 mit 8 MB Flash**. Einzeldateien (mit `--flash_mode dio`) und Prüfsummen stehen im Release.

## Neu in 1.6.0

Die LEDs-Seite zeigt jetzt ein Foto des Badges mit dem **echten E-Paper-Inhalt** an der richtigen Stelle. Neu ist der Regler **Dichte** (nur in den Funkel-Modi sichtbar), das Tempo reicht bis 200 ms, und der LED-Schalter sitzt oben in der Beleuchtung. Die Bestätigungsdialoge blurren den ganzen Hintergrund. Details und Screenshots: [Release v1.6.0](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest).

## Hinweise

- Die APK ist **debug-signiert**, nicht Play-Store-fähig.
- WebUI und OTA haben **keine Anmeldung** - nur im vertrauenswürdigen Netz betreiben.
- Der OTA-Check-in sendet Geräte-ID, Version, SSID und öffentliche IP an `ota.ardyconnect.com`.
- Keine Projektlizenz; Fremdlizenzen in [LICENSES.md](LICENSES.md).

**Mehr:** [Wiki](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki) · [Hardware](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Hardware) · [Fehlerbehebung](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Fehlerbehebung)
