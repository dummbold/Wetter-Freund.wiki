# Nutzung im Stand-Alone-Betrieb

Natürlich kann man die Wetterstation einfach so nutzen – ohne Anschluss an ein Smarthome-System. Die Oberfläche ist nicht besonders hübsch anzusehen, denn das würde die Leistungsgrenze des Microcontrollers übersteigen. Aber wer hier keine allzu großen ästhetischen Ansprüche hat kann sicher damit leben. 

Dazu wurde die Software aber nicht entwickelt. Der Grundgedanke war, dass die eigene Oberfläche eine rein administrative Funktion hat und die Wetterstation ihre Daten an einen Smarthome-Server sendet. Dort kann man andere Sensoren integrieren (Wind, Regen, Licht) und ein anspruchsvolles gemeinsames Dashboard mit allen Daten gestalten. Aber wo steht, dass eine Administrationsoberfläche technisch-nüchtern-kalt aussehen muss?

Vielleicht findet sich in der Community ein Entwickler, der die Software auf den ESP8685-WROOM-03 migriert. Dieser ESP ist baugleich mit dem ESP-02S aber ein deutlich leistungsstärkerer ESP32 - auch mit mehr Speicher. Hier ließe sich dann ein richtig schickes Dashboard bauen. Macht es gerne.

# Nutzung mit HAOS

Wie im Kapitel Software beschrieben kann man den Wetter•Freund problemlos über _HAOS-Auto-Discovery_ in HAOS einbinden. Da ich gerade mein Smarthome-System komplett umbaue konnte ich das nicht testen. Feedback bitte gerne in die "Issues".

# Nutzung eines dezidierten MQTT-Brokers

Ich selbst habe eine dezidierten MQTT-Broker auf einem Pi Zero 2 aufgesetzt. Sobald das Projekt beendet ist werde ich hier ein Repo anlegen und den Prozess beschreiben. Auch dieser hat (natürlich!) eine (selbstgemachte) Benutzeroberfläche, denn es ist Raspberry OS ohne Desktop installiert. Hier ein kleiner Preview:

<img width="640" height="585" alt="Mittel (Broker)" src="https://github.com/user-attachments/assets/ed23ce51-8dd0-4419-b7b4-45286ef76d11" />

# Nutzung von JSON

Natürlich kann man auch einfach die JSON auslesen. Damit ist der Sensor mit wirklich jedem Smarthome-System kompatibel. Als kleine Reminiszenz an die gute alte Zeit habe ich mich von den Bernstein-Monitoren inspirieren lassen, die ich immer viel schicker fand als das stechende grün der Standardmonitore ...

<img width="559" height="170" alt="json" src="https://github.com/user-attachments/assets/a66cd2e7-4048-42cf-9d82-2bde97254444" />

***

# Quick Links
- [[Home]] - Über den Wettersensor
- [[Hardware]] — Aufbau, Zusammenspiel der Komponenten
- [[Software]] — Programmierung
- [[System]] — Integration in das Smarthome-System (Homeassistant)
