# App

Die Android-App **LED-Badge** (Version 1.6.2+40 im Release 1.8.2) steuert das Badge über Bluetooth. Sie ist in Flutter geschrieben, dunkel gehalten und zeigt nur echte Werte vom Badge – ohne Verbindung bleiben die Felder leer.

| LEDs | LED-Modus | Display | Gerät |
|:---:|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/Anigx/LED-Badge-ArdyMoon/main/assets/screenshots/01-leds.png" width="170" alt="LEDs-Seite mit Live-Vorschau"> | <img src="https://raw.githubusercontent.com/Anigx/LED-Badge-ArdyMoon/main/assets/screenshots/02-modi.png" width="170" alt="LED-Modus aufgeklappt"> | <img src="https://raw.githubusercontent.com/Anigx/LED-Badge-ArdyMoon/main/assets/screenshots/03-display.png" width="170" alt="Display"> | <img src="https://raw.githubusercontent.com/Anigx/LED-Badge-ArdyMoon/main/assets/screenshots/04-geraet.png" width="170" alt="Gerät"> |

## Installieren

1. `LED-Badge-1.6.2+40.apk` aus dem [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) herunterladen.
2. Auf dem Telefon installieren (Android 7 oder neuer; „Unbekannte Quellen“ erlauben).
3. Die APK ist **debug-signiert**, nicht Play-Store-fähig. Eine App mit anderem Signaturschlüssel musst du vorher deinstallieren – dabei gehen gespeicherte Kopplung und App-Daten verloren.

## Koppeln

1. Am Badge **MODE 6 Sekunden** halten, bis die Status-LED **cyan** blinkt. Das Fenster ist 60 Sekunden offen.
2. In der App **Badge koppeln** wählen und „Nach Badge suchen“.
3. Das Badge in der Kandidatenliste antippen (stärkstes Signal zuerst).
4. Nach Erfolg speichert die App nur die Badge-ID und verbindet sich künftig automatisch.

Nach einem Flashen der Firmware ist die Kopplung unter Umständen weg; dann koppelst du einmal neu. Scheitert die Kopplung, zeigt die App „Badge nicht im Koppelmodus? MODE 6 s halten“. Bei einem veralteten Android-Bond entfernt sie den Bond nach einem Fehler und versucht es genau einmal erneut.

Es gibt genau **einen** Besitzer. Ein zweites Telefon braucht ein neues Koppelfenster; das Öffnen des Fensters vergisst die alte Bindung am Badge.

## Die Bereiche

| Tab | Inhalt |
|---|---|
| **LEDs** | Badge-Bild (Render) mit **Live-Vorschau** der LEDs (USB-Stecker und Lade-LED), **Info-Knopf** („i“, oben rechts), Akku auf der Zeile „Beleuchtung“, **LED-Modus** (aufklappbar, 25 Modi mit Suche und Filter), Helligkeit, Tempo, Dichte (nur in den Funkel-Modi), LED-Schalter, Primär- und Akzentfarbe (Farbton und Sättigung) |
| **Display** | E-Paper-Vorschau, Name, Beschreibung (drei Zeilen), Telegram-Handle, Bild-Upload, **Massiv/Foto**, **Bild entfernen**, **Display leeren**, Optionen (Farben invertieren, Name rot) |
| **Gerät** | Akku (Prozent, Spannung, Strom, Laden), Ladelimit, Verbindung, **Access Point** (Name und Passwort ändern), Kennung, Firmware-Version mit **Update**, Debug-Schalter, Badge neu starten, Entkoppeln |
| **Debug** | nur nach Freischaltung: Live-Diagnose (Prozentwerte für CPU/RAM/DMA/SPIFFS), Log-Konsole, „Animationen testen“ (Boot-Kreis, Update, Update-Fehler am Badge abspielen), „E-Paper testen“ und „System“ (Neustart, alle Einstellungen zurücksetzen, jeweils mit Rückfrage), „Einstellungen“ mit LED-Anzahl und Werkzeuge (Log leeren, Diagnose neu laden, Bericht ohne SSID/IP/MAC kopieren) |

### Info-Seite

Das „i“ oben rechts im LEDs-Reiter öffnet eine eigene Seite: **App-Version** (bei verfügbarem Update klappt darunter „Update X verfügbar“ auf; ein Tipp öffnet die APK im Browser), Links zu Support-Anfragen (GitHub-Issues), Anleitung und Releases (jeweils zum Öffnen oder Kopieren) und die Lizenzen (MIT und die Open-Source-Lizenzen der App). Firmware, Verbindung und Badge-Endung stehen dort nicht mehr.

Die App prüft beim Start, beim Öffnen der Info-Seite und bei Rückkehr in den Vordergrund GitHub Releases auf eine neuere App-Version (Dateiname `LED-Badge-<Version>.apk`). Ist eine neuere Version verfügbar, trägt das Info-Symbol im LEDs-Reiter oben rechts eine kleine rote 1. Ohne Internet oder bei GitHub-Fehlern bleibt die Seite ruhig.

### Firmware-Update

Im Reiter **Gerät** zeigt eine Zeile unter „Version“, wenn eine neuere Firmware im GitHub-Release liegt. Der Ablauf steht unter [Firmware-Update](Firmware-Update.md).

### Live-Vorschau

Seit App 1.5.0 zeigt die LEDs-Seite den aktuellen Zustand des Badges: Farben, Helligkeit, Status-LEDs und – bei angeschlossenem Kabel – einen USB-Stecker samt Lade-LED. Die Vorschau läuft über eine eigene Bluetooth-Benachrichtigung und nur, solange der LEDs-Reiter sichtbar und die App im Vordergrund ist. Ältere Firmware ohne diese Benachrichtigung bleibt beim statischen Badge-Bild.

### Bild aufs Badge

Unter **Display → Bild** wählst du ein Foto. Die App schneidet es mittig quadratisch zu und skaliert auf 64 × 64. Mit **Massiv | Foto** legst du die Umrechnung fest: **Massiv** (Standard) macht helle Flächen weiß und dunkle schwarz, ideal für Logos; **Foto** dithert das Bild für Fotos. Danach überträgt die App das Bild in Blöcken über Bluetooth. Ein abgelehnter Block wird bis zu dreimal wiederholt; am Ende meldet das Badge „übernommen“ oder einen Fehler (ungültig, Speicher voll, Akku zu niedrig).

**Bild entfernen** und **Display leeren** wirken erst mit **Auf Badge anwenden**: Das Badge löscht dann sein gespeichertes Bild, „Display leeren“ verwirft zusätzlich ein noch nicht übertragenes Bild. Bei älterer Firmware ohne Löschbefehl bleibt das Bild und die App weist darauf hin.

Nach einem App-Neustart zeigt die Vorschau wieder den Platzhalter – die App kann das gespeicherte Bild nicht zurücklesen. Das Badge behält sein Bild, bis du es entfernst oder ersetzt.

Lange Display-Texte laufen nicht mehr unter das Bild: Die Beschreibung umbricht in höchstens drei Zeilen, die vierte Zeile ist dem Telegram-Handle vorbehalten.

### Ladelimit

Bei Firmware ≥ 1.5.5 erscheint unter den Akku-Werten die Auswahl **0,5 / 1,0 / 1,5 / 2,0 A**. Der Wert geht direkt an den Ladecontroller. Ältere Firmware ohne die passende Bluetooth-Characteristic blendet die Auswahl aus.

### Debug-Tab

Zehn Taps auf **Gerät → Firmware → Version** schalten den Debug-Tab frei; der Zustand bleibt gespeichert. Er zeigt Live-Werte zu Chip, Speicher, WLAN, BLE, Akku/Ladecontroller, Tasks, LEDs, Mikrofon und Display sowie eine Log-Konsole mit drei Quellen: App-Ereignisse, Ladecontroller-Register und System-Log des Badges. Der Debug-Tab liest nur, solange er offen ist; im Hintergrund pausiert er.

### Entkoppeln und Neustart

- **Entkoppeln** entfernt nur die gespeicherte Badge-ID und trennt die Verbindung. Der Bond bleibt am Badge, bis dort das Koppelfenster geöffnet wird; zusätzlich solltest du das Badge in den Bluetooth-Einstellungen des Telefons entfernen.
- **Badge neu starten** startet die Firmware neu. Beide Aktionen fragen in einem Glasdialog nach; Abbrechen hat den Fokus.

## Grenzen

- **Nur Android gebaut und geprüft.** Der iOS-Code ist vorhanden, aber ohne Mac/Xcode nie gebaut oder getestet.
- Die App steuert das Badge über Bluetooth. Für das Firmware-Update tritt sie kurz dem Badge-WLAN bei; ein Heim-WLAN trägt weder App noch Firmware mehr ein.
- Kein Bild-Rücklesekanal: Die Vorschau kennt nur ein in dieser Sitzung gewähltes Bild.
- Ohne verbautes E-Paper-Panel ist die Display-Vorschau nur eine Vorschau; sichtbare Ausgabe gibt es am Gerät nicht.
- Die APK ist debug-signiert; Updates über eine anders signierte Version schlagen fehl.
- Die App schreibt SSID, IP und MAC nie in Logs oder die Zwischenablage; der Diagnosebericht im Debug-Tab enthält sie nicht, und die Info-Seite hat kein „Diagnose kopieren“ mehr.
