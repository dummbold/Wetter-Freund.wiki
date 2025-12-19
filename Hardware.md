# Hardware-Bausteine:

Folgende Hardware wird benötigt:

## BME280:

Der BME280 misst Temperatur, Luftdruck und Luftfeuchtigkeit. Es gibt ihn für 3,3V und 5V. Da der ESP mit 3,3V arbeitet sollte der BME dieselbe Spannung nutzen. Es gibt auch einen BM**P**280 - ACHTUNG: Verwechslungsgefahr – dieser misst nur Temperatur und Luftdruck. Keine Luftfeuchtigkeit!

<img width="447" height="452" alt="Bildschirmfoto 2025-11-26 um 00 35 27" src="https://github.com/user-attachments/assets/ddaf8f76-96b9-4f76-a024-59761e7bd4c5" />

## ESP-02S:

Dieser ESP wurde ursprünglich für TUYA entwickelt und steckt noch in vielen älteren Tuya-Geräten (vor allem smarte Steckdosen und Lampen). Nachdem Tuya inzwischen Beken-Mikrocontroller einsetzt sind diese frei im Handel erhältlich. Sie haben einen Flash-Speicher von 1MB, wodurch man ihnen eine ordentliche Portion Code mitgeben kann! Und ihr werden euch wundern was dieser kleine Kerl alles kann wenn ihr den Sketch seht bzw. das UI!

Natürlich haben sie bauartbedingt nicht sehr viele GPIOs - aber mit fünf digitalen und einem analogen Port sind sie ideal für Sensoren.

<img width="225" height="252" alt="Bildschirmfoto 2025-11-26 um 00 33 05" src="https://github.com/user-attachments/assets/b8f239b2-a005-4a03-a8bf-5555ecb0256a" />
<img width="499" height="277" alt="ESP-02S" src="https://github.com/user-attachments/assets/b251b4ac-b912-4d51-8297-4e6cc70cc178" />

Leider haben diese Mikrocontroller einen Nachteil:

Sie sind für die senkrechte Montage auf einem Board gedacht. Meine Versuche einen entsprechenden Schlitz in eine Lochrasterplatine zu fräsen und ihn dort zu verdrahten waren nicht wirklich erfolgreich. Aber dann habe ich das hier gefunden:

![Mittel (IMG_6262)](https://github.com/user-attachments/assets/0d0e0fb3-3389-405e-9593-a91cc261354e)

Diese kleinen Breakout Boards für den ESP und verschiedene baugleiche Chips werden für wenig Geld auf [ebay](https://www.ebay.de/itm/166160863000) verkauft. Man kann darauf sogar eine PWM-Schaltung realisieren (vermutlich für den Modellbau). Wer den ESP-02S einsetzt sollte die unbedingt besorgen.

## Buck-Konverter:

Die Stromzuführung sollte immer 5V (+/-) betragen. Dadurch haben Spannungsverluste bei längeren Kabeln keine relevante Auswirkung. Der Buck-Konverter direkt vor dem ESP sorgt dann für eine gleichmäßige Spannungsversorgung mit 3,3V. Die geringe Eingangsspannung sorgt zudem dafür dass er nicht zu heiß wird - was gerade bei einem Temperatursensor in der Nähe durchaus kritisch sein kann.

<img width="251" height="212" alt="Bildschirmfoto 2025-11-26 um 00 36 56" src="https://github.com/user-attachments/assets/b17a1d73-f6b8-435b-91ba-35ace171265e" />
<img width="251" height="212" alt="Bildschirmfoto 2025-11-26 um 00 37 06" src="https://github.com/user-attachments/assets/0113e40e-efd8-4e76-80a1-06f2c5232ce9" />

Ich nutze meistens diese kleinen Konverter, die man mit einer Lötbrücke auf die Ausgangsspannung einstellen ODER mit dem Potentiometer regulieren kann. Achtung undokumentiert: nach dem Setzen der Lötbrücke muss man die Leiterbahn-Verbindung an ADJ trennen (Cuttermesser oder Schraubendreher)! **Ohne Lötbrücke** und **mit ADJ** lässt sich die Ausgangsspannung über das Potentiometer einstellen!

## Netzteil:

Da gibt es keine Alternative: nehmt ein Netzteil/Ladekabel mit festem Kabel (nicht USB!) von einem **alten Handy**! Diese Netzteile sind nicht nur sehr gut stabilisiert, sondern sie pegeln sich selbständig auf den Verbraucher ein - sie sind ja eigentlich zum Laden der Akkus gedacht mit einer Ladespannung von 5V-7V. 

Ältere Trafo-Netzteile sind nicht zu empfehlen. Sie haben unter Last einen deutlichen Spannungsabfall und sind immer so ausgelegt, dass sie unter der Last des dafür vorgesehenen Gerätes die Nennleistung bringen. Und diese kann erheblich sein! Ich habe 5V Netzteile die ohne Last rund 12V bringen. Mit dem dafür geeigneten Endgerät sinkt das dann auf 5V - ABER: der kleine ESP mit seinem Sensor zieht ja kaum Strom! Deshalb ist die Spannung zu hoch und der Buck-Konverter spielt dann Gartenheizung ...

![Mittel (IMG_6263)](https://github.com/user-attachments/assets/43fbfbbd-e6fe-47e3-b424-89b20d85ae89)

Wenn ihr kein solches Netzteil habt: Fragt im Bekanntenkreis - oder macht einen Aushang beim Supermarkt. Ich habe auf diesem Weg von einem netten Menschen eine ganze Kiste dieser Netzteile bekommen, die er sonst weggeworfen hätte.

USB ist übrigens keine Option (ausser ihr nehmt einen anderen ESP auf einem Development-Board mit USB). Denn USB benötigt neben + und GND noch zwei Kabel zur Datenübertragung zwischen Netzteil und Verbraucher. Ohne Daten kein Strom.

## ... und ausserdem:
Man benötigt noch Lochrasterplatinen (6x28 Löcher ≘ 20x80mm), optional eine LED für die Illumination, optional Schraubklemmen (Terminal Block) und ebenfalls optional JST-Stecker und Buchsen im Rastermaß der Platine (2,54mm). Dazu braucht man aber eine Crimpzange! Steckerleisten können nicht schaden falls man mal eine Komponente austauschen muss.

Und Kabel natürlich. Seit ich bei AliExpress diese Kabel (28AWG) gefunden habe:

<img width="378" height="328" alt="Bildschirmfoto 2025-11-26 um 00 38 09" src="https://github.com/user-attachments/assets/b3c3de4b-8e97-40b7-a8c6-ac5c51454712" />

... kommt mit nichts anderes mehr unter den Lötkolben. Vorteil: sie sind mit Silikon ummantelt. Das kann man mit den Fingernägeln abisolieren und es ist sehr hitzefest. Sprich: selbst bei mehrmaligem An- und Ablöten schmilzt die Ummantelung nicht. Absolut empfehlenswert.

## Gehäuse:

Das Sensorgehäuse ist das teuerste Bauteil. Ich habe eine Ersatzgehäuse für einen TFA-Dostmann Wettersensor genommen - das war der billigste (ca. 12€)

<img width="487" height="763" alt="Bildschirmfoto 2025-11-26 um 00 40 56" src="https://github.com/user-attachments/assets/34cf8915-a757-4c94-9ede-cce506911928" />

Das Oberteil ist über ein Bajonett mit dem Boden verbunden. Innen ist eine kleine senkrechte Halterung für den Dostmann-Sensor. Dort habe ich die Platinen angebracht. 

# Zusammenbau

## Schaltplan:

Der Schaltplan zeigt die Verdrahtung der Komponenten:

<img width="861" height="679" alt="Schaltplan 1" src="https://github.com/user-attachments/assets/7745213f-59f9-431c-a1eb-a1574eac3435" />

Wichtig sind hierbei die Brücken am BME280: CSB->GND und SDO->VCC. Damit wird den einzelnen Sensoren der richtige Registerplatz im Speicher zugewiesen. Da bei diesem Projekt kein weiterer Sensor eingesetzt wird ist das nicht zwingend nötig. Nutzen noch weitere Endgeräte den I2C-Bus kann es aber zu Adresskonflikten kommen. Ich habe es hier gemacht um ganz sicher zu gehen, dass die Treiber die Sensoren am richtigen Standardspeicherplatz (x77 und x79) finden.

## Aufbau

Bei der Konstruktion muss darauf geachtet werden, dass eine möglicherweise entstehende Wärmeentwicklung des Buck-Konverters nicht den Temperatursensor beeinträchtigt. Deshalb ist der Konverter ganz oben auf der langen Platine angebracht. Der BME280 dagegen sitzt auf der Rückseite des Halters ganz unten - direkt über einem Lufteinlass. Alle Bauteile wurden auf Steckplätze gesetzt, sodaß man sie auch entnehmen kann - bis auf den BME280. Das liegt am mangelnden Platz. Auf einem Steckplatz gesetzt war es nicht möglich das Gehäuse zu schließen, denn er stand zu weit nach aussen. Aus praktischen Gründen habe ich auf beiden Platinen JST-Stecker angebracht und ein vieradriges Kabel zwischen Platine und Sensor verlegt (+, GND, SCL und SDA).

Die Abschirmung der Elektronik gegen die Umwelteinflüsse gestaltet sich schwierig. Ich habe eine Papprolle (Toilettenpapier) verengt und um das lange Board gelegt. Papier ist bekanntermaßen hygroskopisch und ich versuche damit die Belastung der Elektronik durch Feuchtigkeit zu vermindern. Den BME280 kann man nicht wirklich schützen. Das winzige Loch im Sensor darf nicht abgedeckt werden. Vielleicht werde ich doch noch ein Versiegelungsspray benutzen - aber das ist sehr teuer.

![Mittel (IMG_6247)](https://github.com/user-attachments/assets/cec7bfee-f5df-4560-80a9-87a20de4840e)
![Mittel (IMG_6248)](https://github.com/user-attachments/assets/6b4cb2c1-536a-458c-95b7-3e5f04fd82b7)
![Mittel (IMG_6249)](https://github.com/user-attachments/assets/6614e224-4c92-4c73-a65a-9dd624d52169)
![Mittel (IMG_6250)](https://github.com/user-attachments/assets/2d7494e5-c202-4100-836f-e1f234b5c7f6)

## Viel Spaß

... mit der neuen Gartenlampe

https://github.com/user-attachments/assets/e7925cdc-a86e-41e4-bb13-2b98c36f8a21

***

# Quick Links
- [[Home]] - Über den Wettersensor
- [[Hardware]] — Aufbau, Zusammenspiel der Komponenten
- [[Software]] — Programmierung
- [[System]] — Integration in das Smarthome-System (Homeassistant)


