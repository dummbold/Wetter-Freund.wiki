# Installation der Software

Die Software wurde in **Arduino** programmiert. Man benötigt also die **Arduino IDE**, um die Software zu überspielen und zu verändern (wenn man das möchte).

Wer so etwas noch nie gemacht hat muss wissen, dass man ESP (und andere Microcontroller) mit einem USB-Adapter flashen muss. Diese Adapter bekommt man in unterschiedlicher Qualität und zu unterschiedlichen Preisen. Wichtig bei der Auswahl: mit einem CH340G-Chip hat der Adapter eine hohe Kompatibilität zu vielen Microcontrollern. Billige Adapter haben zudem oft das Problem dass sie zu wenig Leistung haben: man kann den Chip damit flashen, aber ihn anschließend nicht betreiben (zur Prüfung und zum erstmaligen Anmelden am WLAN).

Die Software des Wetter•Freund hat eine serielle Ausgabe eingebaut. Nach dem initialen Flashen kann man in Arduino den seriellen Monitor einschalten und sieht dann einige relevante Informationen die zeigen ob es dem Chip gut geht und ob die WLAN-Verbindung hergestellt werden kann. Dazu ist aber ein Adapter notwendig der den ESP auch betreiben kann!


![USB](https://github.com/user-attachments/assets/9e42df01-6b29-46a2-923b-af35f38cdf8e)


Das Bild zeigt einen Adapter von [az-delivery.de](https://www.az-delivery.de/products/usb-ttl-adapter-3-3v-oder-5v-mit-ch340g-und-20cm-jumperkabel?_pos=3&_psq=usb+ada&_ss=e&_v=1.0), den ich selbst benutze und absolut empfehlen kann. Man sollte bei solch einen Adapter nicht dein einen Euro sparen, sondern ihn im Fachhandel kaufen! Möchte man später ein Update installieren wird man das in der Regel OTA (Over-The-Air) nutzen. Dieses Feature ist in der Software eingebaut! Dann kann man natürlich keine serielle Ausgabe mehr erzeugen. Das ist aber auch nicht nötig, denn das WebUI zeigt die wichtigsten Telemetriedaten an.

Nach dem erstmaligen Installieren des Programmes kann man dann updates über OTA übertragen. Dazu liegen ab der Version 2 immer die dazu notwendigen .bin-Dateien hier im Repository: (version_x/bin/).

# Überblick WebUI

## Startseite

<img width="640" height="589" alt="Mittel (Wetter•Freund-Daten 2)" src="https://github.com/user-attachments/assets/4c6394db-e1fc-432f-86cc-3c71101bfdeb" />

Die Startseite zeigt die gemessenen und berechneten Werte an:

- **Temperatur** (gemessen)
- **Luftfeuchtigkeit** (gemessen)
- **Luftdruck** (gemessen)
- **Luftdruckdurchschnitt** der aktuellen Stunde
- **Luftdruckdurchschnitt** der letzten Stunde
- **Luftdruckdurchschnitt** der vorletzten Stunde
- Die **Barometeranzeige** wird gemäß metereologischer Regeln berechnet. Dazu wird der Luftdruck der aktuellen Stunde rollierend gemittelt (arithmetisches Mittel). Das ist der aktuelle Stundenwert. Ausserdem werden die letzten Stundendurchschnitte der letzten beiden vorherigen Stunden gespeichert. Für die farbigen Punkte werden der Mittelwert der aktuellen Stunde und der Mittelwert der Stunde -2 verglichen nach folgendem Schema:
  - Sehr stark steigend (+3): Druck steigt um >2,0 hPa → Hochdruckgebiet kommt
  - Stark steigend (+2): Druck steigt um 1,0-2,0 hPa → deutliche Wetterbesserung
  - Steigend (+1): Druck steigt um 0,5-1,0 hPa → leichte Besserung
  - Stabil (0): Änderung <0,5 hPa → gleichbleibendes Wetter
  - Fallend (-1): Druck fällt um 0,5-1,0 hPa → leichte Verschlechterung
  - Stark fallend (-2): Druck fällt um 1,0-2,0 hPa → deutliche Wetterverschlechterung
  - Sehr stark fallend (-3): Druck fällt um >2,0 hPa → Unwetter naht
- Der **Taupunkt** wird ebenfalls berechnet nach folgendem Schema:
  - Aus Temperatur und Luftfeuchtigkeit wird der Sättigungsdampfdruck berechnet
  - Daraus ergibt sich der aktuelle Dampfdruck in der Luft
  - Mit einer Umkehrformel wird die Taupunkttemperatur ermittelt
  - ... und für die Freaks hier die Formel:
><img width="441" height="221" alt="Bildschirmfoto 2025-11-28 um 03 09 19" src="https://github.com/user-attachments/assets/7468be6f-fb1e-45b4-9783-ff855dcfd5d3" />
- Auch die **Wetterwarnung** wird berechnet und angezeigt nach folgendem Muster:
  - Glatteis-Gefahr ❄️
    - Bedingung: Temperatur ≤ 2°C UND Luftfeuchtigkeit ≥ 85%
    - Grund: Bei hoher Feuchtigkeit und Frost bildet sich Eis auf Straßen
  - Nebel 🌫️
    - Bedingung: Luftfeuchtigkeit ≥ 95% UND Temperatur ≥ Taupunkt - 1°C
    - Grund: Wenn Temperatur fast am Taupunkt liegt, kondensiert Wasserdampf zu Nebel
  - Schnee-Wahrscheinlichkeit 🌨️
    - Bedingung: Temperatur ≤ 2°C UND Luftfeuchtigkeit ≥ 70%
    - Grund: Niederschlag bei Frost fällt als Schnee
  - Regen-Wahrscheinlichkeit 🌧️
    - Bedingung: Luftfeuchtigkeit ≥ 80% UND fallender Luftdruck
    - Grund: Hohe Feuchtigkeit + fallender Druck = Tiefdruckgebiet mit Niederschlag
- **Standort und Höhe des Sensors** können in den Einstellungen eingetragen werden. Man kann sie einfach mit dem Smartphone und einer GPS-App ermitteln. Sie werden auf der Startseite angezeigt und stehen auch im JSON, sodaß andere Geräte darauf zugreifen können. Per MQTT werden sie nicht distribuiert, da sie sich nicht verändern.

(P.S.: ich habe von den Berechnungen keine Ahnung und vertraue da voll auf die Kompetenz der KI. Anfragen zu diesem Thema kann ich nicht beantworten. Aber wenn jemand eine fundiert bessere Lösung hat kann ich sie gerne einbauen.)

## Einstellungen

<img width="595" height="1280" alt="Groß (Wetter•Freund-Einstellungen)" src="https://github.com/user-attachments/assets/027c9027-018a-45ce-a4e3-0576928879f5" />

1. Kachel - Darstellung

Hier kann man zwischen Tag- und Nachtmodus wechseln bzw. das UI an das Verhalten des Systems anpassen

2. Kachel - WLAN:

Die Version 2 benötigt KEIN WLAN! Es reicht aus, den Access-Point anzuwählen und den Browser zu öffnen und man landet automatisch im WebUI des Wettersensors. Falls das nicht funktioniert gibt man 10.10.10.1 ein. 

Um den Sensor in ein WLAN zu integrieren gibt man hier WLAN und Passwort ein. Der Sensor startet anschließend neu und man muss dann die IP-Adresse aufrufen, die der Router vergeben hat - oder einfacher http://wetter-freund.local.

3. Kachel - MQTT:

Der Wetter•Freund sendet Messwerte per MQTT ins Hausnetz – und zwar sehr selektiv. 
- Neben der Kachelüberschrift sieht man einen Button der anzeigt ob die Verbindung zum Broker aktiv ist.
- Die MQTT-Funktion muss aktiviert werden
- In der Regel ist ein Nutzername und ein Passwort erforderlich, man kann beides aber weglassen und sich als "anonymus" beim Broker melden. Diese Funktion muss aber im Broker freigegeben sein.
- Die folgende Tabelle zeigt die sechs Messwerte die über MQTT gesendet werden können. Mit dem Auswahlfeld "Speichern" setzt man selektiv das -r flag. Das weist den Broker an den Wert zu speichern. MQTT sendet folgende Topics:
  - Topic: bme280/temperature<br>
    Payload: 21.45|2025-11-28T22:03:15Z<br>
    _(Die Einheit ist °C)_
  - Topic: bme280/humidity<br>
    Payload: 65.30|2025-11-28T22:03:15Z<br>
    _(Die Einheit ist %)_
  - Topic: bme280/pressure<br>
    Payload: 1013.25|2025-11-28T22:03:15Z<br>
    _(Die Einheit ist hPa)_
  - Topic: bme280/barometer<br>
    Payload: 2|2025-11-28T22:03:15Z<br>
    _(Der übermittelte Wert ist -3...3)_
  - Topic: bme280/dewpoint<br>
    Payload: 14.82|2025-11-28T22:03:15Z<br>
    _(Die Einheit ist °C)_
  - Topic: bme280/warning<br>
    Payload: 0|2025-11-28T22:03:15Z<br>
    _(Der übermittelte Wert ist 1-4 oder default)_
      - 1 = 🌧️ (Regenwarnung)
      - 2 = 🌨️ (Schneewarnung)
      - 3 = 🌫️ (Nebelwarnung)
      - 4 = ❄️ (Eiswarnung)
      - default = — (keine Warnung)
  - Topic: bme280/log<br>
    Payload: _message_|2025-11-28T22:03:15Z<br>
    ACHTUNG: Die MQTT Log Meldungen werden zusammen mit den Daten 1x pro Minute gesendet. Es werden immer alle Meldungen seit der letzten Sendung distribuiert. Benötigt man ein schnelleres Messaging muss man im Weblog schauen oder ein Syslog anlegen. Ein zweiter und unabhängiger MQTT-Versand der Log Meldungen wäre zu aufwändig gewesen und hätte den ESP überfordert!
  - Mit dem grünen Button wird die Einstellung gespeichert und bei der nächsten Sendung (1x pro Minute) berücksichtigt.
  - Durch die Aktivierung des Auswahlfeldes für HAOS sendet der Wetter•Freund mit der nächsten Betätigung des grünen MQTT-Buttons die "HAOS-Auto-Discovery". Das ist eine Folge von MQTT-Topics, die HAOS empfängt und darauf hin den Sensor und die Entitäten für alle sieben Wetter•Freund Parameter anlegt. Es werden automatisch alle sieben Parameter als Entitäten angelegt, jedoch werden nur die Inhalte gesendet die in der Tabelle darüber aktiviert wurden. Nicht benötigte Entitäten können in HAOS gelöscht werden - man kann sie aber auch einfach belassen. Wer den MQTT-Broker von HAOS nicht nutzt ignoriert das Feld einfach. Das Feld muss also nur unter folgenden Voraussetzungen aktiviert werden:
    - Der Nutzer hat den MQTT-Broker in HAOS aktiviert
    - Der Wetter•Freund wird erstmalig am Broker angemeldet (oder der Broker in HAOS wurde neu aufgesetzt)

4. Kachel - Standort:

Hier können der Standort und die Höhe über NN eingegeben werden. Das dient nur der Information. Zur Distributon an andere Geräte ist der Standort Teil der .JSON-Ausgabe. In MQTT wurde er nicht übernommen, da sich die Werte nicht ändern. Bitte immer sechs Stellen nach dem Komma eingeben resp. die nicht bekannten Stellen mit Nullen auffüllen.

5. Kachel - Logging:

Es sind zwei verschiedene Möglichkeiten für Logs eingebaut:
 - Weblog:<br>
   Die letzten 50 Logeinträge werden im RAM gespeichert und können im Log-Tab eingesehen werden.<br> 
 - Syslog:<br>
   Nutzer eines externen Logging-Servers (z.B. Graylog) können hier IP und Port des Servers eingeben

Folgende Lognachrichten werden erzeugt:

## Log-Meldungen

| **Index** | **Kategorie** | **Level** | **Meldung** |
|-------|-----------|-------|---------|
| 0 | System | INFO | System gestartet |
| 1 | System | INFO | Webserver gestartet |
| 2 | System | INFO | EEPROM gelöscht |
| 10 | WLAN | INFO | WLAN verbunden |
| 11 | WLAN | ERROR | WLAN-Verbindung fehlgeschlagen |
| 12 | WLAN | INFO | Access Point Modus gestartet |
| 13 | WLAN | INFO | WLAN-Konfiguration gespeichert |
| 20 | OTA | INFO | OTA Update gestartet |
| 21 | OTA | INFO | OTA Update erfolgreich |
| 22 | OTA | ERROR | OTA Update fehlgeschlagen |
| 30 | MQTT | INFO | MQTT-Konfiguration gespeichert |
| 31 | MQTT | INFO | MQTT verbunden |
| 33 | MQTT | INFO | Home Assistant Discovery erfolgreich |
| 34 | MQTT | ERROR | Home Assistant Discovery fehlgeschlagen |
| 39 | MQTT | ERROR | MQTT: Maximale Verbindungsversuche erreicht |
| 40 | MQTT | ERROR | MQTT Fehler: Timeout (-4) |
| 41 | MQTT | ERROR | MQTT Fehler: Verbindung verloren (-3) |
| 42 | MQTT | ERROR | MQTT Fehler: Verbindung fehlgeschlagen (-2) |
| 43 | MQTT | ERROR | MQTT Fehler: Getrennt (-1) |
| 44 | MQTT | ERROR | MQTT Fehler: Protokollfehler (1) |
| 45 | MQTT | ERROR | MQTT Fehler: Ungültige Client-ID (2) |
| 46 | MQTT | ERROR | MQTT Fehler: Server nicht verfügbar (3) |
| 47 | MQTT | ERROR | MQTT Fehler: Authentifizierung fehlgeschlagen (4) |
| 48 | MQTT | ERROR | MQTT Fehler: Nicht autorisiert (5) |
| 49 | MQTT | ERROR | MQTT Fehler: Unbekannter Fehler |
| 50 | Konfiguration | INFO | Standort-Konfiguration gespeichert |
| 51 | Konfiguration | INFO | Logging-Konfiguration gespeichert |

Empfehlung:

Das Weblog sollte immer eingeschaltet sein. Das ist der der erste und wichtigste Hinweis auf ein Problem. Einige Meldungen werde NICHT im Weblog angezeigt - z.B.: EEPROM gelöscht. Das hat funktionale Gründe: nach dem Löschen des EEPROMS startet der ESP neu - damit sind alle Daten weg. Also auch die Information dass das EEPROM gelöscht wurde. Diese Meldungen sind aber für Nutzer von Syslog interessant.

## Systeminformationen 📊

<img width="1923" height="2862" alt="Wetter•Freund-System 19 53 37" src="https://github.com/user-attachments/assets/f1f5c835-438e-443c-9df4-2da54448faab" />

In der Tabelle sieht man zunächst verschiedene Telemetriedaten. Die CPU/RAM/FLASH-Lasten sollten eigentlich als mehrfarbige Balken dargestellt werden. Das hat aber den ESP am Ende überfordert - es war nicht mehr möglich ein Update per OTA einzuspielen. Dies als Hinweis an alle Programmierer die den Code verändern möchten. Mit dem aktuellen Sketch läuft der ESP-02S an seiner Leistungsgrenze!

Für OTA-Updates gibt es zwei Wege: wenn sich Entwicklungs-Client und Sensor im selben Netzwerk befinden kann man das direkt über die Arduino-Oberfläche machen. Wenn sie in unterschiedlichen Netzwerken sind muss man eine .bin-Datei generieren und diese über die OTA-Schaltfläche hochladen.

Der Link in JASON-API öffnet ein neues Browserfenster (IP/json) mit den distribuierten JSON-Strings

Vorsicht beim RESET! Diese Funktion löscht alle Werte im EEPROM und startet den ESP komplett neu im AP-Modus. Es ist quasi ein kompletter Neuanfang!


## Weblog 🗒️

<img width="451" height="640" alt="Mittel (4-Log)" src="https://github.com/user-attachments/assets/5467e67c-ea12-4cff-9dcc-04eeec436106" />

Im Weblog sieht man die letzten 100 Logeinträge. Nur hier sieht man einen Eintrage jede Minute der nachweist ob die MQTT-Daten gesendet wurden. Man sollte das Weblog also immer aktiviert lassen.

# Responsivität

Das WebUI ist 100% responsiv und optimiert für die Anzeige auf einem Smartphone. Aus diesem Grund wurden Icons als Tab-Kennzeichnung gewählt. Ausgeschriebene Begriffe (Daten, Einstellungen, System, Log) waren zu lang für die Tab-Leiste auf dem Smartphone-Screen. Wenn man die Website auf den Smartphone-Desktop legt (bei Android und iOS möglich) wird sie wie eine App behandelt. Man sieht die Seite jetzt ohne Browserelemente. Eine App ist also nicht nötig – man kann sich ganz schnell aus der Website seine eigene App bauen. Und wer von Unterwegs auf den Sensor schauen möchte sollte sich eine VPN-Verbindung auf dem Router einrichten. Damit kann er problemlos und sicher auf sein Hausnetz zugreifen. Wie ich immer sage:

"Apps und Clouddienste werden grundsätzlich überbewertet. Das benötigen nur die Anbieter der Apps und Dienste, weil sie unsere Daten sammeln wollen. Der Nutzer braucht es nicht."

***

# Quick Links
- [[Home]] - Über den Wettersensor
- [[Hardware]] — Aufbau, Zusammenspiel der Komponenten
- [[Software]] — Programmierung
- [[System]] — Integration in das Smarthome-System (Homeassistant)
