# Sicherheit und Grenzen

Dieses Projekt ist ein **Konversations-Badge für den Eigengebrauch**, kein Sicherheitsprodukt. Der Sicherheitsumfang wurde bewusst klein gehalten; die folgenden Punkte sind bekannt und akzeptiert.

## Bewusst offen

| Bereich | Zustand |
|---|---|
| WebUI im Gerät | **keine Anmeldung** – jeder im selben Netz kann LEDs schalten, Einstellungen ändern, neu starten und Firmware hochladen |
| `/network-values` | liefert WLAN- und AP-Passwort im **Klartext** als JSON |
| Speicherung | `settings.json` und `display.json` liegen unverschlüsselt im Flash |
| Lokales OTA (`/update`, `/ota/start`, `/ota/upload`) | kein Login; an Nonce und Request-ID gebunden, aber keine Authentifizierung; `/ota/start` ist ein GET ohne CSRF-Token |
| OTA-Server (Port 5000) | keine Anmeldung, `debug=True`; ohne CSRF-Schutz und ohne Dateisperren |
| Bluetooth | „Just Works“ ohne MITM-Schutz, ein Besitzer, Koppelfenster 60 s |
| APK | **debug-signiert**, nicht Play-Store-fähig |

**Was das praktisch heißt:** Betreibe das Badge nur in einem vertrauenswürdigen WLAN. Wer Zugriff auf das Netz hat, kann das Gerät vollständig steuern. Wer physischen Zugriff hat, kann den Flash auslesen. Für ein Namensschild auf einer Konferenz oder in einem fremden Netz ist das nicht ausgelegt.

## OTA-Datenfluss

Der Check-in geht an `ota.ardyconnect.com` und überträgt:

- Geräte-ID (aus der MAC gebildet),
- Firmwareversion,
- SSID des verbundenen WLANs,
- die öffentliche IP, die der Server sieht.

Der Server speichert diese Angaben in `checkins.log`. Wer das nicht möchte, konfiguriert kein WLAN oder blockiert den Host am Router. Der Firmware-Download läuft über HTTPS mit Zertifikats- und Hostnamenprüfung; der lokale Browser-Upload am Badge ist davon getrennt und unverschlüsselt.

## Bluetooth

- Es gibt genau **eine** Bindung. Ein neues Telefon braucht ein Koppelfenster (MODE 6 s), das 60 Sekunden offen ist.
- Das Öffnen des Koppelmodus **vergisst die alte Bindung** – das ist gewollt und der Weg, ein veraltetes Pairing zu lösen.
- Ohne Koppelfenster werden fremde Verbindungen abgewiesen; ein Angreifer in Funkreichweite kann das Badge aber grundsätzlich anfunken.
- SSID, IP und MAC zeigt nur der Debug-Tab; die App schreibt sie nicht in Logs oder die Zwischenablage.

## Lizenzstand

- **Eigener Code: MIT** seit 2026-12-09. Das öffentliche Repo enthält `LICENSE` und [`LICENSES.md`](https://github.com/Anigx/LED-Badge-ArdyMoon/blob/main/LICENSES.md); der Quelltext selbst liegt im privaten Repo, dort sammelt `THIRD_PARTY_NOTICES.md` die geprüften Fremdlizenzen.
- **Kein Quelltext-Archiv im Release:** Releases enthalten nur Firmware und App. Die Lizenztexte der Fremdbibliotheken stehen in `LICENSES.md`.
- Wichtige Fremdlizenzen: GxEPD2 (GPL-3.0), ElegantOTA (AGPL-3.0), ESPAsyncWebServer/AsyncTCP (LGPL-3.0), Arduino-Core (LGPL-2.1), FastLED/ArduinoJson (MIT), NimBLE-Arduino (Apache-2.0).
- **Offen (T-122, zurückgestellt):** GxEPD2 (GPL-3.0) und ElegantOTA (AGPL-3.0) binden Bedingungen an ein weitergegebenes Firmware-Image; `flutter_blue_plus` steht unter **License 1.6** und ist für gewerbliche Nutzung lizenzpflichtig. Das Fehlen eines Quelltext-Archivs im Release erfüllt diese Pflichten **nicht**; die Verteilung über den privaten Gebrauch hinaus ist bis zur Klärung nicht freigegeben.
- Diese Angaben sind eine technische Bestandsaufnahme, keine Rechtsberatung.

## Weitere bekannte Grenzen

- **Kein Werksreset per Taste.** Falsche WLAN-Daten oder eine verlorene Kopplung brauchen ein erneutes Flashen bzw. ein neues Koppelfenster.
- **Kein Downgrade-Schutz.** Updates werden über die Image-ID des Builds erkannt, nicht über eine Versionsordnung; ein erzwungenes älteres Image wird nicht automatisch abgelehnt.
- **Rollback** des Bootloaders greift nur vor der ersten erfolgreichen Validierung, nicht bei einer App, die später abstürzt.
- **Fester mDNS-Name** `badge`: Zwei Badges im selben Netz kollidieren.
- **Lineare Akku-Prozentanzeige** (3,0–4,2 V), keine echte Kapazitätskurve.
- **Kein Ruhestrom-Messwert** mit BLE; die Akkulaufzeit ist nicht dokumentiert.
- **E-Paper:** Am zuletzt geprüften Badge war kein Panel verbaut. Display-Funktionen sind vorhanden, aber dort nicht sichtbar prüfbar ([Hardware](Hardware.md#e-paper-hinweis-zum-auslieferungsstand)).
- **iOS:** Die App wurde nie für iOS gebaut (kein Mac); der iOS-Pfad ist ungetestet.
- **Kein Schaltplan:** Pins sind nur im Quelltext belegt; Hardwareänderungen sind nicht dokumentiert.

## Sicherheitslücken melden

Dieses Projekt hat keinen Bug-Bounty- oder Security-Kontakt. Da es sich um ein privates Bastelprojekt handelt, gibt es keinen zugesagten Reaktionsweg. Wenn du das Badge in einem fremden Netz betreiben willst, ändere das vorher: eigenes Netz, eigenes Passwort, kein OTA-Server im offenen Netz.
