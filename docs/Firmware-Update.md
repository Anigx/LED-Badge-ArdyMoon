# Firmware-Update

Seit 1.8.0 aktualisiert die **App** die Firmware. Ein OTA-Server und eine Upload-Seite im Badge gibt es nicht mehr; das Badge verbindet sich mit keinem Server und keinem Heim-WLAN.

## Voraussetzungen

- Badge mit Firmware **1.8.0 oder neuer** (von 1.7.7 oder älter einmal per Kabel flashen, siehe [Flashen](Flashen.md)).
- Android-Telefon mit Android **10 oder neuer** und Internet.
- Badge per Bluetooth mit der App verbunden (Version, Akku und die Neustart-Bestätigung kommen darüber).
- Akku ausreichend geladen oder USB angesteckt.

## Ablauf

1. Im Reiter **Gerät** erscheint unter „Version“ eine Zeile, wenn im GitHub-Release eine neuere Firmware liegt („Version … verfügbar“).
2. **Aktualisieren** antippen. Die App lädt `firmware.bin` aus dem [Release](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest) und prüft Größe, SHA-256 (aus der Release-Prüfsumme) und den Image-Kopf.
3. Die App tritt dem Badge-WLAN bei. Android fragt einmal „Verbinden?“; bestätigen.
4. Die App überträgt die Datei an das Badge (`192.168.4.1`). Das Badge rechnet die SHA-256 selbst mit und aktiviert das Image nur, wenn sie stimmt.
5. Das Badge startet neu; die App wartet auf die neue Version und zeigt „Aktualisiert auf …“.

Währenddessen hat das Telefon kurz kein Internet. Das Update lässt sich in der App abbrechen; das Badge behält dann seine bisherige Firmware.

## Anzeige am Badge

Ab Firmware 1.8.1 zeigt das Badge ein laufendes Update selbst an:

1. Alle LEDs blinken zweimal grün.
2. Der Ring füllt sich einmal grün als Fortschritt; das Display zeigt „Firmware-Update – Bitte nicht ausschalten“.
3. Am Ende blinken die LEDs zweimal grün, dann startet das Badge neu und das Display zeigt wieder den normalen Inhalt. Bei einem Fehler oder Abbruch blinken sie zweimal rot.

Die Anzeige läuft in der Firmware, die das Update empfängt: Beim Update von 1.8.0 auf 1.8.1 ist sie noch nicht zu sehen, ab dem nächsten Update bei jedem. Sie gilt nur bei eingeschalteten LEDs und läuft mit fester Helligkeit. Beim Einschalten des Badges läuft ein grüner Kreis einmal um den Ring.

## Wenn es nicht klappt

Typische Ursachen und Abhilfe stehen unter [Fehlerbehebung](Fehlerbehebung.md#update-aus-der-app).

## Grenzen

- Der Upload läuft unverschlüsselt über das offene Badge-WLAN und ist an keine Anmeldung gebunden ([Sicherheit und Grenzen](Sicherheit-und-Grenzen.md)); die Prüfsumme schützt vor Übertragungsfehlern, nicht vor einem absichtlich falschen Image.
- Die App bietet nur neuere Versionen an; ein Downgrade gibt es nicht.
- Das Update von 1.7.7 auf 1.8.0 über die App ist nicht möglich und nicht geprüft; 1.7.7 hat den Prüfmodus noch nicht.
- Die App-APK ist debug-signiert; sie aktualisierst du von Hand über die [Releases](https://github.com/Anigx/LED-Badge-ArdyMoon/releases/latest).
