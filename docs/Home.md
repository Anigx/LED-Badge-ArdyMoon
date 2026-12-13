# LED-Badge ArdyMoon

**ESP32-S3-LED-Namensschild mit 75 RGB-LEDs, 2,9″-E-Paper, WebUI und Android-App.**

[**Release v1.7.7**](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) · Firmware **1.7.7** · App **1.5.2+37**

<p align="center">
  <img src="https://raw.githubusercontent.com/Anigx/LED-Badge-ArdyMoon/main/assets/badge.png" alt="LED-Badge ArdyMoon" width="760">
</p>

## Was ist das?

Ein selbstgebautes LED-Namensschild auf ESP32-S3-Basis. 75 adressierbare RGB-LEDs zeigen 25 Animationsmodi, ein 2,9″-E-Paper zeigt Name, Beschreibung, Telegram-Handle und ein 64 × 64 großes Bild. Gesteuert wird über fünf Tasten am Gerät, eine WebUI im Gerät und eine Android-App über Bluetooth. Ein BQ25895 überwacht den Akku, ein kleiner Flask-Server verteilt Firmware-Updates per WLAN (OTA).

Dieses Repository ist die **Verteilerseite**: README, Screenshots, Releases und diese Doku. Releases enthalten nur Firmware und App; der Quelltext liegt im privaten Repo, der eigene Code steht unter MIT (siehe [Entwicklung](Entwicklung.md)).

| Live-Vorschau | Modi | Display | Gerät |
|:---:|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/Anigx/LED-Badge-ArdyMoon/main/assets/screenshots/01-leds-dichte.png" width="180" alt="LEDs-Seite mit Live-Vorschau, E-Paper-Vorschau, Helligkeit, Tempo und Dichte"> | <img src="https://raw.githubusercontent.com/Anigx/LED-Badge-ArdyMoon/main/assets/screenshots/02-modi.png" width="180" alt="LED-Modi"> | <img src="https://raw.githubusercontent.com/Anigx/LED-Badge-ArdyMoon/main/assets/screenshots/03-display.png" width="180" alt="Display-Seite mit E-Paper-Vorschau"> | <img src="https://raw.githubusercontent.com/Anigx/LED-Badge-ArdyMoon/main/assets/screenshots/04-geraet.png" width="180" alt="Gerät mit Akku, Firmwareversion und Aktionen"> |

> Die Screenshots zeigen die App mit Beispieltext, nicht die Daten eines echten Besuchers.

## Schnellstart

1. [Release v1.7.7](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) herunterladen: `LED-Badge-ArdyMoon-1.7.7-full.bin`.
2. **BOOT** halten, **RESET** drücken, **BOOT** loslassen (Download-Modus).
3. Flashen:

   ```bash
   pip install esptool
   python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash --flash_mode dio 0x0 LED-Badge-ArdyMoon-1.7.7-full.bin
   ```

4. **Akku anschließen**, dann einschalten. Ohne Akku startet das Badge nicht zuverlässig.
5. Mit dem WLAN `LED-Badge` verbinden (ab Werk ohne Passwort) und `http://192.168.4.1` öffnen.
6. APK installieren, **MODE 6 s** halten, in der App koppeln.

Nur für **ESP32-S3 mit 8 MB Flash**. Einzeldateien und Prüfsummen stehen im Release, die Details auf [Flashen](Flashen.md).

## Funktionen

- **25 LED-Modi** inklusive musikreaktiv ([LED-Modi](LED-Modi.md))
- **Effektdichte** für die sieben Funkel-Modi, **Tempo** bis 200 ms, Farbton und Sättigung stufenlos
- **2,9″-E-Paper** mit Name, Text, Telegram-Handle und Bild; Bild-Upload aus App und WebUI
- **WebUI im Gerät** für LEDs, WLAN, Display, Diagnose und lokalen Firmware-Upload
- **Android-App** mit BLE-Kopplung, Live-Vorschau, Bild-Upload, Ladelimit und Debug-Tab
- **Akkuüberwachung** mit Warnstufen und Deep Sleep, OTA-Updates über WLAN

## Hardware in Kürze

| Teil | Anbindung |
|---|---|
| ESP32-S3, 8 MB Flash | PlatformIO-Board `esp32-s3-devkitc-1` |
| 75 WS2812B (GRB) | GPIO 16 |
| 5 Status-LEDs | GPIO 15 |
| E-Paper 2,9″ 296 × 128, drei Farben | SPI: SDA 11, SCL 12, BUSY 13, RES 8, DC 9, CS 10 |
| BQ25895 Ladecontroller | I2C `0x6A`: SDA 45, SCL 46, INT 3 |
| Tasten | MODE 7, COLOR 6, BRIGHT 5, SAO 4, BOOT 0 |
| Mikrofon (MAX4466) | GPIO 34 |
| Boost-Freigabe | GPIO 35 |

Vollständige Tabelle, Pinbelegung und bekannte Unsicherheiten: [Hardware](Hardware.md).

## Doku

| Seite | Inhalt |
|---|---|
| [Erste Schritte](Erste-Schritte.md) | Auspacken, flashen, erster Start, WLAN, App koppeln |
| [Flashen](Flashen.md) | Adresstabelle, esptool-Befehle, Prüfsummen, DIO |
| [Hardware](Hardware.md) | Pins, Bauteile, E-Paper-Hinweis, Grenzen |
| [Bedienung](Bedienung.md) | Tasten, Koppelfenster, Status-LEDs, Akku |
| [LED-Modi](LED-Modi.md) | Die 25 Modi und ihre Wirkung |
| [WebUI](WebUI.md) | Seiten und Aufgaben der WebUI im Gerät |
| [App](App.md) | Installation, Kopplung, Live-Vorschau, Bild-Upload, Debug-Tab |
| [OTA-Server](OTA-Server.md) | Betrieb, HTTPS-Hinweis, Ablauf |
| [Fehlerbehebung](Fehlerbehebung.md) | Badge nicht sichtbar, WLAN, Flash-Modus, APK-Signatur |
| [Sicherheit und Grenzen](Sicherheit-und-Grenzen.md) | Offene WebUI/OTA, Debug-APK, Lizenzstand, OTA-Datenfluss |
| [Changelog](Changelog.md) | Versionen 1.7.7, 1.7.6, 1.7.5, 1.7.4, 1.7.0, 1.6.4, 1.6.3, 1.6.0 und früher |
| [Entwicklung](Entwicklung.md) | Quelltext privat, MIT, bauen, testen |

## Stand

Firmware **1.7.7** und App **1.5.2+37** sind als [Release v1.7.7](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/tag/v1.7.7) veröffentlicht. Bewusst offen und in [Sicherheit und Grenzen](Sicherheit-und-Grenzen.md) benannt: WebUI und OTA-Server ohne Anmeldung, debug-signierte APK, Drittanbieter-Lizenzen (T-122), OTA-Check-in an `ota.ardyconnect.com`. Der eigene Code steht unter MIT. Am zuletzt geprüften Badge war außerdem kein E-Paper-Panel verbaut ([Hardware](Hardware.md#e-paper-hinweis-zum-auslieferungsstand)).
