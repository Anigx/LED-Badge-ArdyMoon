# Flashen

Diese Seite beschreibt das Schreiben der Firmware über USB. Für den ersten Start reicht das Komplett-Image; Einzeldateien brauchst du nur, wenn du sie bewusst getrennt schreibst.

> **Nur für ESP32-S3 mit 8 MB Flash.** Die Adressen und das Image gelten nicht für andere Varianten.

## Voraussetzungen

- Python 3 mit `esptool`: `pip install esptool`
- USB-Datenkabel und ein freier serieller Port (`COM5`, `/dev/ttyACM0`, `/dev/cu.usbmodem…`)
- **Akku angeschlossen**, sonst startet das Badge nach dem Flashen nicht zuverlässig

## Download-Modus

1. **BOOT** gedrückt halten.
2. **RESET** drücken und loslassen.
3. **BOOT** loslassen.

Das Badge meldet sich jetzt als serielles Gerät. Nach dem Flashen genügt ein **RESET**.

## Komplett-Image (empfohlen)

Lade `LED-Badge-ArdyMoon-1.8.0-full.bin` aus dem [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) und schreibe es an Adresse `0x0`:

```bash
python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash --flash_mode dio 0x0 LED-Badge-ArdyMoon-1.8.0-full.bin
```

Das Image enthält Bootloader, Partitionstabelle, Boot-Auswahl der zwei App-Partitionen und die App.

### Warum `--flash_mode dio`?

Das Release-Image trägt den Flash-Modus **DIO**. Auf einem Testgerät führte ein QIO-Header zu einem Dauerreset (`TG0WDT_SYS_RST`), mit DIO startet die Firmware. Schreibe deshalb auch Einzeldateien immer mit `--flash_mode dio`, selbst wenn der Header schon DIO ist – so ist der Modus eindeutig.

## Einzeldateien

Alle vier Dateien aus dem Release herunterladen und in einem Befehl schreiben:

| Datei | Inhalt | Adresse |
|---|---|---|
| `bootloader.bin` | Bootloader | `0x0` |
| `partitions.bin` | Partitionstabelle (`default_8MB.csv`) | `0x8000` |
| `boot_app0.bin` | Boot-Auswahl der App-Partitionen | `0xe000` |
| `firmware.bin` | App-Image | `0x10000` |

```bash
python -m esptool --chip esp32s3 -p COM5 -b 460800 write_flash --flash_mode dio \
  0x0 bootloader.bin \
  0x8000 partitions.bin \
  0xe000 boot_app0.bin \
  0x10000 firmware.bin
```

## Prüfsummen

Im Release liegt `SHA256SUMS.txt`. Prüfe die Dateien vor dem Flashen:

```bash
# Linux/macOS
sha256sum -c SHA256SUMS.txt

# Windows (PowerShell)
Get-FileHash .\LED-Badge-ArdyMoon-1.8.0-full.bin -Algorithm SHA256
```

Die Werte stehen in `SHA256SUMS.txt`.

## Nach dem Flashen prüfen

1. **RESET** drücken.
2. Das Badge öffnet das WLAN `LED-Badge` (ohne Passwort).
3. In der App unter **Info** (das „i“ im LEDs-Reiter) oder **Gerät** steht die Firmware-Version. Die WebUI erreichst du unter `http://192.168.4.1`.
4. Die App muss nach dem Flashen unter Umständen neu gekoppelt werden (MODE 6 s).

Wer die Übertragung gegenprüfen will, liest den Flash-Inhalt zurück:

```bash
python -m esptool --chip esp32s3 -p COM5 verify_flash 0x10000 firmware.bin
```

`Hash of data verified` bestätigt den Inhalt.

## `erase_flash`: was verloren geht

Ein vollständiges Löschen setzt das Badge auf den Auslieferungszustand zurück:

```bash
python -m esptool --chip esp32s3 -p COM5 erase_flash
```

Danach sind **Einstellungen, Display-Inhalt, Bild und Bluetooth-Kopplung weg**. Die Effektdichte steht wieder auf dem Standardwert. Nach dem Neu-Flashen **MODE 6 s** halten und das Telefon neu koppeln; unter Umständen muss der alte Android-Bond in den Bluetooth-Einstellungen entfernt werden. Ein Werksreset per Tastenkombination existiert nicht – ein erneutes Flashen ist der Weg zurück.

`erase_flash` ist für ein normales Update **nicht** nötig.

## Serielle Ausgabe

```bash
python -m esptool --chip esp32s3 -p COM5 -b 115200 run
# oder mit einem beliebigen Terminal:
# 115200 Baud, 8N1
```

Der Boot-Log nennt unter anderem den WLAN-Modus (Access Point) und den Ladecontroller-Status.

Weitere Probleme: [Fehlerbehebung](Fehlerbehebung.md#flash-modus-und-com-port).
