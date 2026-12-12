# Lizenzen

Stand: 2026-12-12 (Release 1.7.4).

## Projekt

Der **eigene Code** dieses Projekts steht seit 2026-12-09 unter der **MIT-Lizenz** ([LICENSE](LICENSE), Copyright (c) 2026 Anigx). Die MIT-Lizenz gilt nur für die eigenen Dateien und ersetzt nicht die Bedingungen der unten gelisteten Fremdkomponenten.

Dieses Repository (`Anigx/LED-Badge-ArdyMoon`) enthält **Dokumentation und Release-Assets**, nicht den Quelltext von Firmware und App. Die Release-Assets seit 1.6.3 enthalten deshalb **kein Quelltext-Archiv**, seit 1.6.4 bestehen sie nur aus Firmware, App und Prüfsummen (auch ohne Doku-Archiv); frühere Releases bis 1.6.0 lieferten `ArdyMoon-<Version>-source.tar.gz` (die Dateinamen dieser älteren Releases bleiben unverändert).

## Fremdbibliotheken der Firmware

| Bibliothek | Version | Lizenz |
|---|---|---|
| GxEPD2 | 1.6.9 | **GPL-3.0** |
| ElegantOTA | 3.1.1 | **AGPL-3.0** |
| ESPAsyncWebServer | `b70d36f` | LGPL-3.0 |
| AsyncTCP | `b20e92e` | LGPL-3.0 |
| Arduino-ESP32-Core | 2.0.x | LGPL-2.1 |
| ESP-IDF (im Arduino-Core) | 4.4.x | Apache-2.0 |
| FastLED | 3.5.0 | MIT |
| ArduinoJson | 6.21.6 | MIT |
| Adafruit GFX Library | 1.13.0 | BSD-3-Clause |
| Adafruit BusIO | 1.17.4 | MIT |
| U8g2_for_Adafruit_GFX | 1.8.0 | BSD-2-Clause |
| NimBLE-Arduino | 1.4.3 | Apache-2.0 |

## OTA-Server

| Komponente | Version | Lizenz |
|---|---|---|
| Flask | 2.3.3 | BSD-3-Clause |
| Werkzeug | 2.3.7 | BSD-3-Clause |
| requests | 2.31.0 | Apache-2.0 |
| Python-Laufzeit | 3.x | PSF License 2.0 |

## App

| Komponente | Version | Lizenz |
|---|---|---|
| Flutter / Dart | 3.50.x | BSD-3-Clause |
| flutter_blue_plus und Plattform-Pakete | 2.3.16 / 9.0.x | **FlutterBluePlus License 1.6** |
| flutter_blue_plus_winrt | 0.0.23 | MIT |
| shared_preferences | 2.5.6 | BSD-3-Clause |
| image_picker | 1.2.4 | BSD-3-Clause |
| flutter_svg | 2.5.1 | MIT |
| http | 1.6.0 | BSD-3-Clause |
| cupertino_icons | 1.0.8 | MIT |
| material_ui | 1.12.0 | BSD-3-Clause |

Weitere transitive Flutter-Pakete sind in der App-Abhängigkeitsliste gepinnt; ihre Lizenztexte liegen im Paket-Cache und werden für ein vollständiges Lizenz-Bundle noch gesammelt.

## Offene Punkte (bewusst nicht beschönigt)

Diese Punkte löst die MIT-Lizenz des eigenen Codes nicht. Sie sind hier genannt, weil die Release-Assets Firmware und App enthalten.

1. **`flutter_blue_plus` (2.3.16, FlutterBluePlus License 1.6).** Die Lizenz ist nicht OSI-Open-Source: kostenlose Nutzung, Veränderung und Weitergabe sind für Privatpersonen, gemeinnützige Organisationen, Forschung und Lehre vorgesehen; für gewerbliche Nutzer ist eine kommerzielle Lizenz erforderlich, und ein Relizenzieren ist untersagt. Die öffentlich angebotene APK ist damit nicht für eine kommerzielle Weitergabe freigegeben.
2. **GxEPD2 (GPL-3.0).** Das Firmware-Image bindet GxEPD2 ein. Wer das Image weitergibt, muss die GPL-3.0-Bedingungen erfüllen, insbesondere den vollständigen korrespondierenden Quelltext und den Lizenztext bereitstellen. Ein Quelltextangebot ist in diesem Release **nicht** enthalten.
3. **ElegantOTA (AGPL-3.0).** Die Bibliothek ist im Firmware-Image enthalten. Bei einer Verteilung sind die AGPL-3.0-Pflichten zu prüfen, insbesondere die Quelltextangebotspflicht für Netzwerknutzung. Ein Quelltextangebot ist in diesem Release **nicht** enthalten.
4. **LGPL-3.0 (AsyncTCP, ESPAsyncWebServer) und LGPL-2.1 (Arduino-Core).** Eine Weitergabe des Firmware-Images muss die LGPL-Bedingungen erfüllen (Lizenztext, Quelltext der Bibliotheken, Austauschbarkeit).
5. **Transitive Flutter-Pakete.** Die vollständige Sammlung der Lizenztexte für ein Release-Asset steht aus.

## Hinweis

Diese Datei ist keine Rechtsberatung. Wer Teile des Projekts kommerziell nutzen oder weiterverbreiten will, muss die jeweiligen Lizenzen selbst prüfen.
