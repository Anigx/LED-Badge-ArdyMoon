# OTA-Server

Der OTA-Server ist ein kleiner Flask-Dienst, der Firmware an Badges verteilt. Er läuft auf einem Rechner im Netz, nicht auf dem Badge. Das Badge fragt alle 60 Sekunden an, lädt ein angebotenes Update über HTTPS und prüft es vor der Installation.

Der Quelltext (`src/ota_server.py` und `src/ota_backend/`) liegt im privaten Repo; das öffentliche Repo enthält nur Doku und Assets. Die Fremdlizenzen stehen in [`LICENSES.md`](https://github.com/Anigx/LED-Badge-ArdyMoon/blob/main/LICENSES.md) ([Entwicklung](Entwicklung.md)).

## Starten

```bash
pip install -r requirements.txt
python src/ota_server.py        # http://localhost:5000
```

Unter Windows gibt es zusätzlich `start_ota_server.bat`. Den Flask-Schlüssel liest der Server aus der Umgebungsvariable `OTA_SERVER_SECRET`; fehlt sie, erzeugt er pro Start einen zufälligen Wert.

## Laufzeitdateien

| Datei/Ordner | Inhalt |
|---|---|
| `devices.json` | bekannte Geräte, zugewiesene Firmware, Sperren |
| `firmwares/` | hochgeladene Firmware-Dateien |
| `firmware_metadata.json` | Version, Größe, SHA-256, Image-ID je Datei |
| `checkins.log` | Check-ins mit Geräte-ID, Version, SSID und öffentlicher IP |

Diese Dateien entstehen zur Laufzeit und gehören nicht ins Repository.

## Ablauf eines Updates

1. **Check-in:** Das Badge meldet Geräte-ID, Firmwareversion und Verbindungsdaten. Der Server entscheidet, ob ein Update angeboten wird (normal, erzwungen, gesperrt oder Wiederholung).
2. **Angebot:** Der Server nennt Version, relativen Pfad, tatsächliche Dateigröße, SHA-256 der Datei und die **Image-ID** des Builds.
3. **Download:** Das Badge lädt ausschließlich über **HTTPS** mit vertrauenswürdigem Zertifikat und Hostnamenprüfung. Es akzeptiert kein Downgrade auf HTTP und folgt keinen Umleitungen.
4. **Prüfung:** Größe und SHA-256 werden streamend geprüft, die Image-ID muss zum laufenden Build passen. Erst dann wird das Update abgeschlossen (MD5-Pflicht beim Schreiben).
5. **Neustart:** Das Badge startet in die neue Partition. Der Bootloader kann vor der ersten erfolgreichen Validierung zurückrollen.

Voraussetzung für Schritt 3 ist ein **TLS-Endpunkt mit gültigem Zertifikat** vor dem Flask-Server (z. B. Reverse Proxy). Der Server selbst spricht HTTP; das Gerät verlangt HTTPS.

## Verwaltung

Die Weboberfläche auf Port 5000 zeigt Geräte, letzte Check-ins und Firmware-Dateien. Dort lassen sich Firmware hochladen, Geräten Versionen zuweisen, Updates erzwingen, Geräte sperren und Neustarts auslösen.

Der **lokale Browser-Upload** am Badge (`/update`) ist davon getrennt: Er verlangt eine MD5-Prüfsumme und ist an eine kurze Sitzung mit Nonce und Request-ID gebunden ([WebUI](WebUI.md#lokales-ota)).

## Grenzen und Sicherheit

- **Keine Anmeldung:** Die Verwaltung ist für jeden im Netz offen. `debug=True` kann bei einem Fehler den Werkzeug-Debugger mit Codeausführung exponieren. Nur im vertrauenswürdigen Netz betreiben.
- **Kein CSRF-Schutz, keine Dateisperren:** Parallele schreibende Aktionen sind nicht abgesichert. Das ist eine bewusste Entscheidung für dieses Projekt ([Sicherheit und Grenzen](Sicherheit-und-Grenzen.md)).
- **Datenschutz:** `checkins.log` enthält Geräte-ID, Firmwareversion, SSID und öffentliche IP – personenbezogen lesbar. Wer das nicht möchte, betreibt keinen Server oder blockiert den Host am Router.
- **Versionen:** Ein Update wird über die Image-ID des Builds identifiziert, nicht über eine semantische Ordnung. Ein erzwungenes oder manuell zugewiesenes älteres Image wird deshalb nicht automatisch abgelehnt.
- **Quelltext:** Der Server liegt im privaten Repo; die Fremdlizenzen stehen in `LICENSES.md` des öffentlichen Repos.

## Firmware anbieten

1. Firmware-Datei in der Verwaltung hochladen.
2. Dem Gerät die Datei zuweisen (normal oder erzwungen).
3. Das Badge fragt innerhalb von 60 Sekunden an; der Status erscheint in der WebUI unter **Netzwerk**.

Für ein Update braucht das Badge WLAN und eine plausible Uhr (für die TLS-Zertifikatsprüfung). Ohne beides lehnt es den Check-in ab, statt ungeprüft zu laden.
