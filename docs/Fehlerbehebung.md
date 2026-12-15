# Fehlerbehebung

Die häufigsten Fälle, ihre Ursache und der nächste Schritt. Wenn nichts hilft: Firmware neu flashen ([Flashen](Flashen.md)); ein Werksreset per Tastenkombination gibt es nicht.

| Symptom | Wahrscheinliche Ursache | Weiter bei |
|---|---|---|
| Badge bleibt dunkel oder startet neu | kein/leerer Akku, QIO-Header, USB zu schwach | [Starten und Strom](#starten-und-strom) |
| Flashen bricht ab, kein COM-Port | kein Download-Modus, Treiber, falscher Port | [Flash-Modus und COM-Port](#flash-modus-und-com-port) |
| App findet das Badge nicht | kein Koppelfenster, veralteter Bond, Bluetooth aus | [Badge wird in der App nicht gefunden](#badge-wird-in-der-app-nicht-gefunden) |
| WebUI nicht erreichbar | nicht im Netz `LED-Badge`, WLAN aus, mDNS | [WebUI nicht erreichbar](#webui-nicht-erreichbar) |
| APK lässt sich nicht installieren | andere Signatur, altes Android | [APK-Installation](#apk-installation) |
| Display bleibt leer | kein Panel verbaut, Voll-Refresh dauert | [Display bleibt leer](#display-bleibt-leer) |
| Akku lädt nicht (0 mA) | Akku voll, unbekannte Quelle, USB | [Akku lädt nicht](#akku-lädt-nicht) |
| Update aus der App scheitert | Android unter 10, kein Internet, Badge-WLAN, Akku | [Update aus der App](#update-aus-der-app) |

## Starten und Strom

- **Akku anschließen.** Ohne Akku bricht der 5-V-Boost der LEDs die USB-Versorgung beim Einschalten ein; das Badge startet dann nicht stabil. Das ist die häufigste Ursache für „bleibt dunkel“.
- **Dauerreset nach dem Flashen:** Ein QIO-Header führte auf einem Board zu einem Dauerreset (`TG0WDT_SYS_RST`). Schreibe das Image mit `--flash_mode dio` ([Flashen](Flashen.md#warum---flash_mode-dio)).
- **USB-Quelle:** Ein schwacher Port oder ein reines Ladekabel reicht nicht. Nutze ein Datenkabel an einem aktiven USB-Port.
- **Tiefentladener Akku:** Das Badge lädt zunächst und startet erst bei ausreichender Spannung. Bei ≤ 2,9 V geht es in Deep Sleep und weckt nur per Timer – nicht per Taste.

## Flash-Modus und COM-Port

**Download-Modus herstellen:** BOOT halten, RESET drücken, BOOT loslassen. Der Port erscheint nur in diesem Modus.

- **Port prüfen:** Windows `COM5` o. ä. im Geräte-Manager, Linux `/dev/ttyACM0`, macOS `/dev/cu.usbmodem…`. Bei falschem Port bricht esptool sofort ab.
- **Treiber:** Auf Windows braucht der ESP32-S3 je nach Board einen USB-CDC-Treiber; ohne Treiber erscheint kein Port.
- **Zugriff gesperrt:** Ein offenes Terminal oder eine IDE blockiert den Port. Alle Programme schließen, die den seriellen Port halten. Unter Windows hilft oft ein anderes USB-Kabel, ein anderer Port oder ein Neustart des Rechners, wenn ein Gerät „hängt“.
- **Baudrate:** 460800 ist schnell und üblich; bei Abbrüchen `-b 115200` versuchen.
- **Nach dem Flashen:** RESET drücken – ohne Reset bleibt das Badge im Download-Modus.

## Badge wird in der App nicht gefunden

1. **Koppelfenster öffnen:** MODE **6 Sekunden** halten, bis die Status-LED **cyan** blinkt. Es bleibt 60 Sekunden offen.
2. **Bluetooth und Berechtigungen:** Bluetooth am Telefon einschalten; der App die Berechtigungen für Bluetooth (Android 12+) bzw. Standort (älter) erteilen.
3. **Nur ein Besitzer:** Ist das Badge bereits mit einem anderen Telefon gekoppelt, öffnet MODE 6 s ein neues Fenster und vergisst die alte Bindung.
4. **Nach dem Flashen:** Die Kopplung kann nach einem Flash weg sein; dann einfach neu koppeln.
5. **Veralteter Android-Bond:** Das Badge in den Bluetooth-Einstellungen des Telefons entfernen, dann erneut koppeln. In der App hilft „Neu koppeln“ bzw. ein Entkoppeln.
6. **Abstand:** Nah am Badge koppeln (unter einem Meter); Metall und viele WLANs stören.
7. **Zweites Telefon:** Jedes Telefon braucht ein eigenes Koppelfenster; gleichzeitige Kopplungen gehen nicht.

Die Kopplung ist bewusst einfach („Just Works“) und nicht gegen Angreifer in Funkreichweite gehärtet. Nur eigene Geräte koppeln.

## WebUI nicht erreichbar

- **Mit dem Badge-Netz verbinden:** Das Badge öffnet nur sein eigenes Netz `LED-Badge` (ab Werk ohne Passwort). Telefon oder Rechner dort einwählen, dann `http://192.168.4.1` öffnen. Ein Heim-WLAN gibt es seit 1.8.0 nicht mehr.
- **WLAN aus:** BOOT 3 s schaltet WLAN ein (bzw. aus). Die Status-LED zeigt den Zustand: grün blinkend = AP, gedimmt weiß = WLAN aus.
- **Netz heißt anders:** Name und Passwort lassen sich ändern; der aktuelle Name steht in der App im Reiter „Gerät“ unter „Access Point“.
- **Nur 2,4 GHz:** Der ESP32-S3 funkt nur auf 2,4 GHz.
- **Internet fehlt im Badge-Netz:** Das ist normal; das Badge hat keinen Internetzugang.

## APK-Installation

- **`INSTALL_FAILED_UPDATE_INCOMPATIBLE`:** Die installierte App ist mit einem anderen Schlüssel signiert. Vorher deinstallieren – dabei gehen App-Daten und die gespeicherte Kopplung verloren.
- **„App nicht installiert“:** „Unbekannte Quellen“ für den Dateimanager/Browser erlauben, genug Speicher freigeben, Android 7 oder neuer.
- **Signatur:** Die Release-APK ist debug-signiert. Sie ist funktionsfähig, aber nicht für den Play Store gedacht.

## Display bleibt leer

- **Kein Panel verbaut:** An dem zuletzt geprüften Badge war kein E-Paper-Panel installiert. Die Firmware läuft normal weiter; alle Anzeige-Aufrufe bleiben wirkungslos. Das ist kein Firmwarefehler ([Hardware](Hardware.md#e-paper-hinweis-zum-auslieferungsstand)).
- **Panel vorhanden:** Ein Voll-Refresh dauert mehrere Sekunden und flackert. SAO kurz löst eine Aktualisierung aus; Rot ist nur beim Voll-Refresh zuverlässig.
- **Kein Inhalt:** Name, Beschreibung und Bild lassen sich in App und WebUI setzen; ohne verbundenes Gerät zeigt die App nur eine Vorschau.

## Akku lädt nicht

- **Akku fast voll:** Der Ladecontroller beendet den Zyklus bei 64 mA. Danach fließen 0 mA, bis die Spannung um etwa 100 mV fällt oder USB neu eingesteckt wird – normal.
- **Direkt nach dem Start:** Bei hoher Last und 500-mA-Eingangsgrenze kann der Ladestrom kurz auf 0 gehen; das System stützt sich aus dem Akku. Erst wenn die Last fällt, lädt es.
- **Unbekannte Quelle:** Wird das Ladegerät nicht erkannt, gilt der 500-mA-Fallback. Ein anderes Netzteil oder Kabel testen.
- **Ladelimit:** In der App prüfen, ob ein niedriges Limit gesetzt ist.
- **Tiefentladung:** Ein sehr leerer Akku lädt langsam mit Vorladestrom; einige Minuten warten.

## Update aus der App

- **Android 10 oder neuer:** Der WLAN-Beitritt der App braucht Android 10+. Auf älteren Telefonen zeigt die App das an; dann per Kabel flashen ([Flashen](Flashen.md)).
- **Internet beim Start:** Die App lädt die Firmware aus dem GitHub-Release. Ohne Internet meldet sie „Kein Internet“; später erneut versuchen. Bei zu vielen Anfragen sperrt GitHub kurz („GitHub-Limit“).
- **Android-Abfrage:** Beim Beitritt zum Badge-WLAN fragt Android einmal „Verbinden?“. Ohne Bestätigung bricht das Update ab.
- **Bluetooth muss verbunden sein:** Version, Akku und Neustart-Bestätigung kommen über Bluetooth.
- **Akku:** Ohne USB braucht das Update einen ausreichend geladenen Akku; sonst lehnt das Badge ab.
- **Während des Updates** hat das Telefon kurz kein Internet; danach ist es wieder normal online.
- **1.7.7 oder älter:** Diese Firmware kann noch nicht über die App aktualisiert werden. Einmal per Kabel auf 1.8.1 flashen.
