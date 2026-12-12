# Bedienung

Das Badge lässt sich ohne App und ohne Browser bedienen: fünf Tasten steuern Modus, Farbe, Helligkeit, Display, WLAN und den Bluetooth-Koppelmodus.

## Tasten

| Taste | Aktion |
|---|---|
| **MODE** kurz (< 3 s) | nächster LED-Modus (0–24, danach wieder 0) |
| **MODE** 3–6 s halten | beim Loslassen zwischen Access Point und eigenem WLAN umschalten |
| **MODE** ≥ 6 s halten | Bluetooth-Koppelfenster für 60 s öffnen |
| **COLOR** | Primärfarbe um 16 Schritte weiter; die Akzentfarbe folgt automatisch als Gegenfarbe |
| **BRIGHT** | Helligkeit in Stufen erhöhen (modulo 255, Untergrenze 12) |
| **SAO** kurz | Display aktualisieren (bei verbautem Panel) |
| **SAO** 1 s halten | LEDs ein- oder ausschalten (schaltet auch den Boost-Wandler) |
| **BOOT** 3 s halten | WLAN ein- oder ausschalten |

Wiederholtes kurzes Drücken von MODE, COLOR, BRIGHT und SAO braucht mindestens 300 ms Abstand. Die Tasten werden einmal pro Hauptschleife gelesen; ein sehr kurzer Tap kann ausfallen.

## Bluetooth koppeln

1. **MODE 6 Sekunden** halten.
2. Die Status-LED blinkt **cyan** (250-ms-Takt). Das Fenster bleibt 60 Sekunden offen.
3. In der App **Badge koppeln** wählen und das Badge antippen.
4. Nach erfolgreicher Kopplung schließt das Fenster.

Es gibt genau **eine** Bindung (einen Besitzer). Ein neues Telefon braucht ein neues Koppelfenster; ein bereits gekoppeltes Telefon verbindet sich ohne Fenster wieder. Das Öffnen des Koppelmodus **vergisst die alte Bindung** (Firmware ≥ 1.5.9) – das ist der Weg, ein veraltetes Pairing loszuwerden. Die App entfernt nach einem Bond-Fehler zusätzlich den alten Android-Bond und versucht das Pairing einmal erneut.

> Wo ein E-Paper-Panel verbaut ist, zeigt es während des Koppelns „Koppelmodus“, nach dem Koppeln „Gekoppelt“ und nach Ablauf „Koppelmodus beendet“. Ohne Panel bleibt nur die LED-Rückmeldung.

## WLAN

| Aktion | Ergebnis |
|---|---|
| BOOT 3 s | WLAN aus; erneut 3 s: WLAN ein |
| MODE 3–6 s | Wechsel zwischen Access Point und eigenem WLAN |
| Fehlende oder falsche WLAN-Daten | Access Point bleibt als Fallback erreichbar |

Im Access-Point-Modus heißt das Netz `LED-Badge` (ab Werk ohne Passwort), die WebUI liegt unter `http://192.168.4.1`. Im Client-Modus ist das Badge unter `http://badge.local` (mDNS) oder seiner IP erreichbar. Der Wechsel blockiert die Bedienung nicht.

## Status-LEDs

Fünf LEDs auf GPIO 15 zeigen den Zustand:

| Anzeige | Bedeutung |
|---|---|
| Blau | WLAN-Client verbunden |
| Grün blinkend | Access-Point-Modus |
| Blau blinkend | Client verbindet gerade |
| Gedimmt weiß, atmend | WLAN deaktiviert |
| Gelb/orange blinkend | Akku-Warnung (≤ 3,5 V) |
| Rot blinkend | Akku kritisch (≤ 3,3 V) |
| Grün blinkend | Update läuft |
| Gelb blinkend | Neustart |
| Rot schnell blinkend | Gerät gesperrt |
| Blau schnell blinkend | Gerät entsperrt |
| Cyan blinkend | Bluetooth-Koppelfenster offen |

Zusätzlich bestätigen die Status-LEDs 1–3 (MODE, COLOR, BRIGHT) einen Tastendruck für eine Sekunde weiß; nach einem Moduswechsel leuchten sie zwei Sekunden. LED 4 (SAO) bleibt aus. Der Akkustatus hat Vorrang vor dem WLAN-Status.

## Akku

| Spannung | Verhalten |
|---|---|
| ≤ 3,5 V | Warnung, gelb/orange blinken |
| ≤ 3,3 V | kritisch, rot blinken, Haupt-LEDs setzen aus |
| ≤ 3,0 V | Boost-Wandler aus (Hysterese 0,1 V) |
| ≤ 2,9 V | Deep Sleep, außer USB liegt an oder der Akku lädt |

Im Deep Sleep wacht das Badge nach 15 Minuten per Timer auf. Bei weiterhin leerem Akku schläft es erneut ein. Taster und USB wecken es nicht; zum Wecken einschalten bzw. laden.

Während eines laufenden OTA-Downloads oder Check-ins verschiebt sich der Deep Sleep, damit kein Update abgebrochen wird.

## Gespeicherte Einstellungen

Modus, Helligkeit, Farben, Dichte, Tempo und die Display-Inhalte bleiben nach einem Neustart erhalten (`settings.json` bzw. `display.json` im Flash). Ein `erase_flash` löscht sie ([Flashen](Flashen.md#erase_flash-was-verloren-geht)).
