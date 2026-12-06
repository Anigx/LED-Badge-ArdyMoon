# LED-Badge ArdyMoon

**ESP32-S3-LED-Namensschild mit 75 RGB-LEDs, 2,9"-E-Paper, WebUI und Android-App.**

[**Release v1.5.6**](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) · [**Wiki**](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki) · Firmware **1.5.6** · App **1.3.6+17**

<p align="center">
  <img src="assets/badge.svg" alt="ArdyMoon Badge" width="760">
</p>

| LEDs | Gerät | Debug | Log-Quellen |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/01-steuerung.png" width="190" alt="LEDs"> | <img src="assets/screenshots/02-geraet.png" width="190" alt="Gerät"> | <img src="assets/screenshots/03-debug.png" width="190" alt="Debug"> | <img src="assets/screenshots/04-log-quellen.png" width="190" alt="Log-Quellen"> |

## Features

- 25 LED-Modi inkl. musikreaktiv
- 2,9"-E-Paper mit Name, Text und Bild
- WebUI und Android-App über Bluetooth
- BQ25895-Akkuüberwachung und Deep Sleep
- OTA-Updates über WLAN

## Flashen

1. [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) herunterladen: `ArdyMoon-1.5.6-full.bin`
2. **BOOT** halten, **RESET** drücken, **BOOT** loslassen.
3. Flashen:

```bash
pip install esptool
python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash 0x0 ArdyMoon-1.5.6-full.bin
```

4. Mit WLAN `LED-Badge` verbinden (ab Werk ohne Passwort) und `http://192.168.4.1` öffnen.
5. APK installieren, **MODE 6 s** halten, in der App koppeln.

Nur für **ESP32-S3 mit 8 MB Flash**. Einzeldateien und Prüfsummen stehen im Release.

## Hinweise

- Die APK ist **debug-signiert**, nicht Play-Store-fähig.
- WebUI und OTA haben **keine Anmeldung** – nur im vertrauenswürdigen Netz betreiben.
- Der OTA-Check-in sendet Geräte-ID, Version, SSID und öffentliche IP an `ota.ardyconnect.com`.
- Keine Projektlizenz; Fremdlizenzen in [LICENSES.md](LICENSES.md).

**Mehr:** [Wiki](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki) · [Hardware](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Hardware) · [Fehlerbehebung](https://github.com/Anigx/LED-Badge-ArdyMoon/wiki/Fehlerbehebung)
