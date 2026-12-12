# Entwicklung

Dieses Repository ist die **öffentliche Verteilerseite** (Doku und Assets) und enthält keinen Projektquellcode.

## Quelltext beziehen

- **Kein Quelltext im Release:** Ein Release enthält nur Firmware und App (Komplett-Image, vier Einzelimages, APK, `SHA256SUMS.txt`). Ein Quelltext-Archiv gibt es nicht.
- **Privates Repo:** Der vollständige Quelltext von Firmware, App, OTA-Server und Tests liegt im privaten Repo `Anigx/LED.Badge.ArdyMoon` und ist nicht öffentlich zugänglich.
- **Lizenz:** Der eigene Code steht unter **MIT**. Die Lizenztexte der Fremdbibliotheken sammelt [`LICENSES.md`](https://github.com/Anigx/LED-Badge-ArdyMoon/blob/main/LICENSES.md) im öffentlichen Repo; im privaten Repo ergänzt `THIRD_PARTY_NOTICES.md` die geprüften Fassungen. Offene Punkte stehen unter [Sicherheit und Grenzen](Sicherheit-und-Grenzen.md#lizenzstand).
- **Einzeldateien:** `firmware.bin`, `bootloader.bin`, `partitions.bin`, `boot_app0.bin` für getrenntes Flashen ([Flashen](Flashen.md)).

## Firmware bauen

Voraussetzungen: [PlatformIO Core](https://docs.platformio.org/) oder die VS-Code-Erweiterung.

```bash
pio run                                   # bauen
pio run --target upload --upload-port COM5
pio device monitor -b 115200
```

Ergebnis: `.pio/build/esp32s3/firmware.bin`. Nur die Umgebung `esp32s3` mit 8 MB Flash wird unterstützt (`default_8MB.csv`).

### WLAN-Zugangsdaten

Die Firmware baut ohne vorkonfiguriertes WLAN und startet dann im Access Point. Wer Zugangsdaten fest einkompilieren will, legt `include/secrets.h` nach dem Beispiel `include/secrets.h.example` an. Diese Datei gehört **nicht** ins Repository; ohne sie bleiben die Felder leer.

### Flash-Modus

Das Release setzt auf **DIO**. Beim Bauen eigener Images immer `--flash_mode dio` verwenden und ein Komplett-Image mit `merge_bin --flash_mode dio --flash_freq 80m --flash_size 8MB` erzeugen. Der Grund steht unter [Flashen](Flashen.md#warum---flash_mode-dio).

## Tests

```bash
pio test -e native        # Host-Tests der Firmware-Logik inkl. LED-Simulator
pytest -q tests           # OTA-Server-Logik
```

Die Host-Tests laufen ohne Hardware. Sie decken unter anderem Einstellungen und Persistenz, Display-Aufbau, Bilddekodierung, Ladecontroller-Formeln, WLAN-Entscheidungen, OTA-Entscheidungen, LED-Ausgabe und den LED-Simulator ab. Für die pytest-Suite wird ein gebautes Firmware-Artefakt erwartet; ohne Artefakt wird ein Test übersprungen.

## LED-Simulator

Die 25 Modi lassen sich ohne Badge rendern:

```bash
make -C tools/led_sim
tools/led_sim/build/led_sim --out /tmp/led-frames
tools/led_sim/build/led_sim --check --golden tools/led_sim/golden.fingerprint
```

Der Simulator kompiliert die **unveränderte** Produktionsdatei `src/led_animations.cpp` gegen Host-Shims mit einem deterministischen Ganzzahl-Sinus. Die Golden-Fingerprints (FNV-1a-64 über alle Frames) erkennen unbeabsichtigte Änderungen an den Modi, sind aber **keine** Pixelparität: Sie ersetzen keinen Blick auf das echte Badge.

## App bauen

```bash
cd app
flutter pub get
flutter run                      # Android/iOS, BLE-Pfad
flutter test                     # Widget- und Controller-Tests
flutter build apk --release      # APK
```

Web-Vorschau (HTTP statt Bluetooth, weil Browser kein BLE sprechen):

```bash
flutter run -d chrome --dart-define=TRANSPORT=http --dart-define=BADGE_HOST=192.168.1.42
```

Die App-Version steht in `app/pubspec.yaml` und wird für Android und iOS übernommen.

## Aufbau des Projekts

| Pfad | Inhalt |
|---|---|
| `src/` | Firmware: Einstieg, WebUI, Display, Netzwerk, OTA-Client, Ladecontroller |
| `lib/badge_core/` | Arduino-freie Entscheidungslogik, host-getestet |
| `lib/web_assets/` | HTML/JS-Seiten der WebUI, je Seite eine Übersetzungseinheit |
| `test/` | native Unity-Tests |
| `tests/` | pytest-Tests des OTA-Servers |
| `src/ota_server.py`, `src/ota_backend/` | Flask-OTA-Server |
| `app/` | Flutter-App für Android/iOS |
| `tools/led_sim/` | Host-Simulator und Golden-Prüfung |
| `platformio.ini`, `requirements.txt` | Build- und Python-Abhängigkeiten |

## Versionen

- **Firmware:** eine zentrale Versionskonstante; sie steht im Boot-Log und in der WebUI.
- **App:** `versionName`/`versionCode` aus `app/pubspec.yaml`.
- **Release:** Tag = Firmwareversion (z. B. `v1.7.0`), App-Version im Dateinamen der APK (`LED-Badge-1.5.0+35.apk`).

## Mitwirken

Es gibt keinen öffentlichen Issue- oder Pull-Request-Prozess. Das öffentliche Repo dient der Verteilung von Firmware, App und Dokumentation; der Quelltext liegt privat. Der eigene Code ist MIT-lizenziert, die Fremdlizenzen stehen in `LICENSES.md`. Fragen zur gewerblichen Nutzung von `flutter_blue_plus` (License 1.6) sind mit dem Autor zu klären.
