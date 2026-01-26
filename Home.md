<p align="right"><img width="220" height="52" alt="dgpt" src="https://github.com/user-attachments/assets/e763407f-dff7-4a2b-9bbd-d04cf14373ff" /></p>

<p align="center"><h1>🇪🇺 Welcome to the Wetter•Freund Wiki.</h1></p>

# Babylon

🇺🇸🇬🇧🇫🇷🇪🇸🇮🇹🇪🇺🇺🇦🇦🇺🇫🇮🇨🇿🇧🇷🇨🇦🇰🇿🇨🇴🇲🇶🇳🇬🇸🇨🇪🇭🇺🇾🇺🇬🏳️🏴‍☠️
>
>_International users:_
>
>_This text is intentionally written in german language. Please use your browsers translation feature to read it in your language. A translation from german into other languages mainly generates better results then a translation from any language (especially english) into other languages (eg. german), due to specific linguistic characteristics of the german language._ 
>
>_Thanks for your compliance. And please leave a feedback in the issues._
>

***

# Was ist der **Wetter•Freund**?

Wer sich mit Smarthome beschäftigt und verschiedene Automatisierungen anstrebt benötigt irgendwann eine eigene Umweltsensorik. Hier ist mein erstes Projekt in diesem Bereich: ein Wettersensor.

Er misst Temperatur, Luftdruck und Luftfeuchtigkeit und errechnet daraus weitere Werte. Die Software hat eine Benutzeroberfläche die in erster Linie dem Monitoring und der Administration dient. Deshalb ist es kein typisches "Wetter-Dashboard". Aber ich habe schon Wert darauf gelegt, dass man es gerne anschaut. Dazu ist es 100% responsiv und gut für das Smartphone-Display geeignet.

# Meine Philosophie:

Meiner Ansicht nach muss jedes Gerät in einem smarten Netzwerk autonom laufen und es muss eine eigene Benutzeroberfläche haben. Bei irgendwelchen Probleme möchte ich über die jeweilige IP auf jedes Gerät direkt zugreifen, um die Ursache des Problems zu finden. Dazu sind Logs ganz wichtig – aber nicht irgendwo hinter einem zwei Meter langen Shell-Befehl versteckt. Sie müssen direkt in der Benutzeroberfläche verankert sein.

Ausserdem soll jedes Gerät von den Messwerten abgeleitete oder berechnete Werte selbst generieren und wenn möglich und nötig auch autonom seine eigenen Werte speichern. Diese Verteilung der smarten Intelligenz über die Geräte hinweg erhöht natürlich die Wahrscheinlichkeit von Ausfällen – diese haben aber immer eine geringere Auswirkung auf das Gesamtsystem. Fällt ein zentraler Server aus über den ALLES läuft steht das smarte home still. Ein Server oder mehrere: es ist eine Frage der Resilienz des Gesamtsystems. Oder anders ausgedrückt: manche Menschen haben einen Stall voller Kaninchen - ich habe ein Regal voller Server.

Da ich viele verschiedene Geräte baue beschäftige ich mich eine gewissen Zeit mit jedem Gerät. Wenn es fertig ist vergesse ich natürlich die Details wieder. Deshalb muss die Oberfläche so gestaltet sein, dass ich sie auch in 10 Jahren noch verstehe, wenn ich mich mit etwas völlig anderem beschäftige – und irgendwann (hoffentlich später als früher) muss jemand den ganzen Kram übernehmen und damit klarkommen! Diese Nachhaltigkeit vor dem Hintergrund meiner eigenen Endlichkeit ist mir sehr wichtig.

Hinsichtlich des Anschlusses an die Smarthome-Zentrale konzentriere ich mich auf MQTT und JSON. Ich bin da selbst noch nicht so wirklich entschieden ob ich nur auf eine Technik setzen soll – vielleicht ist eine Mischung beider sinnvoll – vor allem in einem verteilten Netzwerk mit mehreren Servern das ich gerade aufbaue. Mit JSON stellt das Endgerät die direkte Verbindung zu "seinem" Server her. Hingegen läuft MQTT über einen dezidierten MQTT-Broker (Raspberry Pi Zero 2). Dieser Weg bietet sich an wenn Informationen überall im Netzwerk zeitkritisch zur Verfügung stehen müssen (z.B. wird die Aussentemperatur von mehreren Geräten genutzt). Aber hier ist ein weiteres Gerät involviert mit entsprechender Ausfallwahrscheinlichkeit. Ein Fehler im Broker sollte den Anschluss des Endgerätes an seinem Server nicht beeinflussen. Also sowohl MQTT (indirekt), als auch JSON (direkt). Vermutlich.

# Funktionen:

Der Wetter•Freund bietet eine Unzahl von Funktionen zur Einbindung ins Smarthome, die man bei kommerziellen Produkten vergeblich sucht:

- Vorschau der Messdaten in einer übersichtlichen Tabelle - Refresh alle 5 Sekunden
- Berechnete Daten (Barometer, Taupunkt, Wetterwarnungen)
- Standort (manuelle Eingabe)
- WLAN-Einstellungen für WLAN-Wechsel
- MQTT (1x pro Minute) mit Auswahl der zu sendenden Parameter und -r-flag (ermöglicht Speicherung auf dem Broker)
- Verschiedene Techniken für Logs (Weblog auf dem ESP, Syslog für externe Programme wie Graylog und MQTT-Distribution)
- Direktansicht des Weblogs mit 5s Refresh
- Speicherung aller relevanter Einstellungen im EEPROM (bleiben beim Neustart erhalten)
- Systemdaten des ESP (z.B. Speicherplatz, RSSI etc.)
- OTA - Update über WLAN! Direkt von Arduino oder über das Einspielen einer .bin-Datei.
- JSON (Link zur Ansicht der /json-Seite ist natürlich eingebaut)
- RESET des ESP mit EEPROM-Löschung und Rückfall auf den Access Point
- Responsive Oberfläche - perfekt auch für die Nutzung auf dem Smartphone
- RESET-Knopf am Sensor selbst - wenn gar nichts mehr geht mit gedrücktem Knopf starten und der AP öffnet sich
- Professionelles Gehäuse - regen- und windsicher, aber es behindert die Messung nicht
- optional: Illumination mit einer LED zur Vermeidung von Kollisionen mit Fluggeräten aller Art 😉

Wer eine Wetterstation im Markt findet die alles das kann ... der darf sie behalten!

# Wie geht es weiter:

Ein Lichtsensor für Helligkeit und UV ist bereits in Arbeit. Regen- und Windsensoren wären wichtig, aber das ist nicht einfach – ich verfolge gerade innovative Lösungen. Vor allem möchte ich keine hunderte von Euros investieren!

# Über die Nutzung von KI:

Aus meinem Studium und meiner Berufstätigkeit beherrsche ich mehrere Computersprachen inklusive HTML. Das sind aber alles alte Sprachen der 3. Generation. Selbst gecodet habe ich seit gefühlt 200 Jahren nicht mehr.

Bei diesem Projekt habe ich die [🇩🇪**DeutschlandGPT**](https://www.deutschlandgpt.de) intensiv genutzt: nicht nur für Planung des gesamten Projektes, sondern auch um für mich zu coden (ich unterscheide zwischen dem Programmieren - _also dem Entwickeln eines Programmes_ - und dem Coden - _also dem Übersetzen des Programmes in eine entsprechende Computersprache_). 

Ich habe in diesem Projekt keine einzige Codezeile selbst geschrieben. Das ist eine ganz andere herangehensweise und geht viel schneller - vor allem wenn man kein ausgewiesener Experte auf einem speziellen Fachgebiet ist. Aber es braucht andere Fähigkeiten: 

- man muss vorher ganz intensiv und strukturiert _programmieren_
- man muss in der Lage sein den Code zu lesen und zumindest passiv zu verstehen. 

Das Ergebnis ist vielleicht nicht immer "clean code", es ist vielleicht nicht immer die beste oder einfachste Art der Codierung, es könnte mit der Zeit "Spaghetti-Code" werden - aber es funktioniert! Und das war mein Ziel.

**Allerdings rate ich jedem der keine aktive Programmiererfahrung ab, dieses Werkzeug zum Programmieren zu nutzen. Die KI ist für den Coder genauso ein Werkzeug wie ein Schweißgerät für den Metallbauer. Man muss das Handwerk beherrschen, um das Werkzeug sinnvoll einsetzen zu können!**

***

# Quick Links
- [[Home]] - Über den Wettersensor
- [[Hardware]] — Aufbau, Zusammenspiel der Komponenten
- [[Software]] — Programmierung
- [[System]] — Integration in das Smarthome-System (Homeassistant)
