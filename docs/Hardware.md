# Hardware

Der Aufbau ist ein ESP32-S3 mit 75 RGB-LEDs, fünf Status-LEDs, einem E-Paper-Anschluss, Ladecontroller, Tasten und Mikrofon.

## Bauteile

| Teil | Anbindung | Anmerkung |
|---|---|---|
| ESP32-S3, 8 MB Flash | PlatformIO-Board `esp32-s3-devkitc-1` | nur diese Variante wird unterstützt |
| 75 WS2812B (GRB) | GPIO 16 | Hauptstreifen, FastLED |
| 5 Status-LEDs | GPIO 15 | Rückmeldung für Tasten, WLAN, Akku, Update |
| E-Paper 2,9″, 296 × 128, drei Farben | SPI: SDA 11, SCL 12, BUSY 13, RES 8, DC 9, CS 10 | GxEPD2, WeAct-Panel |
| BQ25895 Ladecontroller | I2C `0x6A`: SDA 45, SCL 46, INT 3 | Akkumessung, Laden, VBUS |
| Mikrofon MAX4466 | GPIO 34 | für den musikreaktiven Modus |
| Boost-Freigabe | GPIO 35 | schaltet den 5-V-Wandler der LEDs |

## Tasten

| Taste | GPIO | Pegel |
|---|---:|---|
| BOOT | 0 | aktiv low mit Pull-up |
| MODE | 7 | aktiv high |
| COLOR | 6 | aktiv high |
| BRIGHT | 5 | aktiv high |
| SAO | 4 | aktiv high |

Was die Tasten auslösen, steht unter [Bedienung](Bedienung.md).

## E-Paper: Hinweis zum Auslieferungsstand

Die Firmware ist für ein 2,9″-Drei-Farb-Panel (296 × 128, WeAct) ausgelegt: Name, Beschreibung, Telegram-Handle und ein 64 × 64 großes Bild. Die App zeigt diesen Inhalt als Vorschau über einem Badge-Bild (Render).

**Stand 2026-12-09:** An dem Badge, an dem die Firmware zuletzt geprüft wurde, war **kein E-Paper-Panel verbaut**. Die Firmware initialisiert den Treiber weiterhin und läuft ohne Panel normal weiter; alle Display-Aufrufe bleiben dann wirkungslos, und es gibt keine sichtbare Anzeige. Ob an früheren Testgeräten ein Panel verbaut war, ist nicht abschließend belegt. Die Firmware- und App-Funktionen für das Display sind vorhanden und getestet, aber an diesem Gerät nicht sichtbar prüfbar.

## Stromversorgung

- **Akku:** Einzellen-Li-Ion über den BQ25895. Das Badge startet nur mit angeschlossenem Akku zuverlässig; ohne Akku bricht der 5-V-Boost die USB-Versorgung beim Einschalten ein.
- **Laden:** CC/CV bis 4,192 V, Terminierung bei 64 mA. Bei fast vollem Akku fließen 0 mA, bis die Spannung um etwa 100 mV fällt oder USB neu eingesteckt wird – das ist Datenblattverhalten, kein Defekt.
- **Ladelimit:** In der App (Firmware ≥ 1.5.5) und über BLE einstellbar: 0,5 / 1,0 / 1,5 / 2,0 A.
- **Schwellen:** ≤ 3,5 V Warnung (gelb), ≤ 3,3 V kritisch (rot, LEDs setzen aus), ≤ 3,0 V Boost aus, ≤ 2,9 V Deep Sleep (außer bei USB oder laden).
- **Deep Sleep:** weckt nach 15 Minuten per Timer. Taster und USB sind keine Weckquellen; das Badge bleibt dann aus, bis es neu eingeschaltet wird.

## Bekannte Unsicherheiten

- Ein **Schaltplan fehlt**. Alle Pins sind nur im Quelltext belegt.
- Akkutyp und -kapazität sind nicht dokumentiert; reale Laufzeiten sind nicht gemessen.
- Ob die D+/D-Leitungen des BQ25895 am USB-Anschluss hängen und ob Ladegeräte korrekt erkannt werden, ist offen.
- Der Ruhestrom mit BLE ist nicht gemessen.
- Das Gerät hat keinen Schutz gegen physischen Zugriff: Der Flash ist auslesbar.

## Gehäuse und Optik

Das Badge liegt quer in einem Acrylrahmen; die Tasten MODE, COLOR, BRIGHT und SAO sitzen als weiße Platten unter dem LED-Ring. Die App zeigt ein Renderbild dieses Aufbaus als Illustration ([App](App.md)).
