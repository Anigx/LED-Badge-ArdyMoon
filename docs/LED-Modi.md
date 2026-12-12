# LED-Modi

75 WS2812B-LEDs, 25 Modi. MODE am Gerät blättert durch, in der App gibt es eine Liste mit Suche und in der WebUI die Startseite. Die Nummern sind fest und entsprechen der Reihenfolge in App und Firmware.

## Die 25 Modi

| Nr | Modus | Wirkung |
|---:|---|---|
| 0 | Einfarbig | alle LEDs in der Primärfarbe |
| 1 | Regenbogen | volles Spektrum über den Streifen |
| 2 | Regenbogenwelle | laufende Welle durch das Spektrum |
| 3 | Farbwisch | eine Farbe füllt den Streifen nach und nach |
| 4 | Theater-Verfolgung | drei Punkte jagen mit Lücke |
| 5 | Funkeln | einzelne LEDs blitzen zufällig auf **†** |
| 6 | Feuer | flackernde Flammen in Rot/Orange |
| 7 | Pulsieren | gleichmäßiges Heller/Dunkler |
| 8 | Welle | weiche Helligkeitswelle |
| 9 | Glitzern | viele kurze, helle Sprenkel **†** |
| 10 | Verlauf | Farbverlauf über den Streifen |
| 11 | Punkte | wandernde Punkte |
| 12 | Komet | heller Kopf mit Schweif |
| 13 | Springender Ball | ein Punkt hüpft mit Nachleuchten |
| 14 | Feuerwerk | Explosionen mit herabfallenden Funken **†** |
| 15 | Blitz | kurze, grelle Entladungen |
| 16 | Konfetti | bunte Partikel **†** |
| 17 | Atmung | langsames Ein- und Ausatmen |
| 18 | Regen | Tropfen fallen und verblassen **†** |
| 19 | Matrix | grüne Zeichenregen-Optik **†** |
| 20 | Umlaufbahn | Punkte kreisen |
| 21 | Spirale | Spiralmuster in Bewegung |
| 22 | Meteorschauer | viele Sternschnuppen **†** |
| 23 | Farbrotation | Farbton dreht sich fortlaufend |
| 24 | Musikreaktiv | Helligkeit folgt dem Mikrofonpegel |

**†** Diese sieben Modi werten die **Effektdichte** aus.

## Farbe

- **Primärfarbe** und **Akzentfarbe** werden getrennt über Farbton (0–255) und Sättigung (0–255) eingestellt.
- Sättigung **0** ergibt Weiß; 255 ist die volle Farbe.
- **COLOR** am Gerät dreht die Primärfarbe weiter und setzt die Akzentfarbe automatisch als Gegenfarbe (+128).
- Reine Regenbogen-Modi bleiben vom Farbschema unabhängig.

## Helligkeit, Tempo, Dichte

| Regler | Bereich | Anmerkung |
|---|---|---|
| Helligkeit | 0–100 % (Rohwert 12–255) | Untergrenze 12, damit die LEDs nicht ganz ausgehen |
| Tempo | 1–200 ms | höherer Wert = langsamer; in der WebUI umgekehrt dargestellt |
| Dichte | 5–100 % (Rohwert 13–255) | nur die sieben **†**-Modi; bei 50 % entspricht sie dem klassischen Bild |

Die Dichte steuert, wie viele LEDs in den Funkel-Modi gleichzeitig leuchten: niedrig = wenige kurze Blitze, hoch = fast die ganze Kette in Bewegung. In allen anderen Modi hat der Regler keine Wirkung. Alle drei Werte bleiben nach einem Neustart erhalten und sind über App, WebUI und BLE erreichbar.

## Musikreaktiv (Modus 24)

Ein MAX4466-Mikrofon an GPIO 34 liefert den Pegel; die Helligkeit folgt laut und leise. Die Empfindlichkeit lässt sich in der WebUI einstellen. Bei hoher Empfindlichkeit oder schnellem Takt kann die Bildrate sinken, weil die Abtastung Zeit kostet.

## Tipps

- **Feuer** ist ein guter Alltagsmodus; er ignoriert die Dichte bewusst.
- Für Fotos wirken **Regenbogen** und **Farbwisch** gleichmäßig; **Funkeln**, **Glitzern** und **Meteorschauer** brauchen eine höhere Dichte, damit etwas zu sehen ist.
- Bei kritischem Akku (≤ 3,3 V) setzen die Haupt-LEDs aus, bis die Spannung wieder steigt.
- SAO 1 s schaltet die LEDs samt Boost-Wandler aus; das spart Strom, ohne die Einstellung zu verlieren.

Die technische Umsetzung (Rendering, Mutexe, Simulator) steht unter [Entwicklung](Entwicklung.md#led-simulator).
