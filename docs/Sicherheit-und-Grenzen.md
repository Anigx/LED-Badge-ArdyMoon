# Sicherheit und Grenzen

Dieses Projekt ist ein **Konversations-Badge für den Eigengebrauch**, kein Sicherheitsprodukt. Der Sicherheitsumfang wurde bewusst klein gehalten; die folgenden Punkte sind bekannt und akzeptiert.

## Bewusst offen

| Bereich | Zustand |
|---|---|
| WebUI im Gerät | **keine Anmeldung** – jeder im Netz `LED-Badge` kann LEDs schalten, Einstellungen ändern, neu starten und Firmware hochladen; das Netz ist ab Werk ohne Passwort |
| `/network-values` | liefert das AP-Passwort im **Klartext** als JSON |
| Speicherung | `settings.json` und `display.json` liegen unverschlüsselt im Flash |
| Firmware-Upload (`/ota/start`, `/ota/upload`) | kein Login; an Nonce und Request-ID gebunden, aber keine Authentifizierung; `/ota/start` ist ein GET ohne CSRF-Token. Die Firmware prüft vor dem Aktivieren die SHA-256 der von der App gelieferten Datei |
| Bluetooth | „Just Works“ ohne MITM-Schutz, ein Besitzer, Koppelfenster 60 s |
| APK | **debug-signiert**, nicht Play-Store-fähig |

**Was das praktisch heißt:** Betreibe das Badge nur in vertrauenswürdiger Umgebung. Wer sich in Funkreichweite mit dem Netz `LED-Badge` verbindet, kann das Gerät vollständig steuern; ein AP-Passwort in der App (Reiter „Gerät“) schließt das. Wer physischen Zugriff hat, kann den Flash auslesen. Für ein Namensschild auf einer Konferenz oder in einem fremden Netz ist das nicht ausgelegt.

## Datenfluss

Seit Firmware 1.8.0 verbindet sich das Badge mit **keinem Server** und keinem fremden WLAN; der frühere OTA-Check-in (Geräte-ID, Version, SSID, öffentliche IP) ist entfallen. Für ein Firmware-Update lädt die **App** die Datei aus dem GitHub-Release (HTTPS) und prüft SHA-256 und Größe. Danach tritt sie dem Badge-WLAN bei und lädt die Datei dort unverschlüsselt hoch; das Badge rechnet die SHA-256 selbst nach und aktiviert das Image nur, wenn sie stimmt.

## Bluetooth

- Es gibt genau **eine** Bindung. Ein neues Telefon braucht ein Koppelfenster (MODE 6 s), das 60 Sekunden offen ist.
- Das Öffnen des Koppelmodus **vergisst die alte Bindung** – das ist gewollt und der Weg, ein veraltetes Pairing zu lösen.
- Ohne Koppelfenster werden fremde Verbindungen abgewiesen; ein Angreifer in Funkreichweite kann das Badge aber grundsätzlich anfunken.
- SSID, IP und MAC zeigt nur der Debug-Tab; die App schreibt sie nicht in Logs oder die Zwischenablage.

## Lizenzstand

- **Eigener Code: MIT** seit 2026-12-09. Das öffentliche Repo enthält `LICENSE` und [`LICENSES.md`](https://github.com/Anigx/LED-Badge-ArdyMoon/blob/main/LICENSES.md); der Quelltext selbst liegt im privaten Repo, dort sammelt `THIRD_PARTY_NOTICES.md` die geprüften Fremdlizenzen.
- **Kein Quelltext-Archiv im Release:** Releases enthalten nur Firmware und App. Die Lizenztexte der Fremdbibliotheken stehen in `LICENSES.md`.
- Wichtige Fremdlizenzen: GxEPD2 (GPL-3.0), ESPAsyncWebServer/AsyncTCP (LGPL-3.0), Arduino-Core (LGPL-2.1), FastLED/ArduinoJson (MIT), NimBLE-Arduino (Apache-2.0).
- **Offen (T-122, zurückgestellt):** GxEPD2 (GPL-3.0) bindet Bedingungen an ein weitergegebenes Firmware-Image; ElegantOTA (AGPL-3.0) ist seit 1.8.0 nicht mehr enthalten; `flutter_blue_plus` steht unter **License 1.6** und ist für gewerbliche Nutzung lizenzpflichtig. Das Fehlen eines Quelltext-Archivs im Release erfüllt diese Pflichten **nicht**; die Verteilung über den privaten Gebrauch hinaus ist bis zur Klärung nicht freigegeben.
- Diese Angaben sind eine technische Bestandsaufnahme, keine Rechtsberatung.

## Weitere bekannte Grenzen

- **Kein Werksreset per Taste.** Ein vergessenes AP-Passwort oder eine verlorene Kopplung brauchen ein erneutes Flashen (`erase_flash`) bzw. ein neues Koppelfenster.
- **Kein Downgrade-Schutz in der Firmware.** Die App bietet nur neuere Versionen an; die Firmware selbst lehnt ein älteres Image nicht ab.
- **Rollback** des Bootloaders greift nur vor der ersten erfolgreichen Validierung, nicht bei einer App, die später abstürzt.
- **Fester mDNS-Name** `badge`: Zwei Badges im selben Netz kollidieren.
- **Lineare Akku-Prozentanzeige** (3,0–4,2 V), keine echte Kapazitätskurve.
- **Kein Ruhestrom-Messwert** mit BLE; die Akkulaufzeit ist nicht dokumentiert.
- **E-Paper:** Am zuletzt geprüften Badge war kein Panel verbaut. Display-Funktionen sind vorhanden, aber dort nicht sichtbar prüfbar ([Hardware](Hardware.md#e-paper-hinweis-zum-auslieferungsstand)).
- **iOS:** Die App wurde nie für iOS gebaut (kein Mac); der iOS-Pfad ist ungetestet.
- **Kein Schaltplan:** Pins sind nur im Quelltext belegt; Hardwareänderungen sind nicht dokumentiert.

## Sicherheitslücken melden

Dieses Projekt hat keinen Bug-Bounty- oder Security-Kontakt. Da es sich um ein privates Bastelprojekt handelt, gibt es keinen zugesagten Reaktionsweg. Wenn du das Badge in einem fremden Netz betreiben willst, ändere das vorher: eigenes AP-Passwort setzen und nur in vertrauenswürdiger Umgebung nutzen.
