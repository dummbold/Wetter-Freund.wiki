🇪🇺 Welcome to the **Wetter•Freund** Wiki.

***
# Babylon

## 🇬🇧 English

This documentation was originally written in simplified German using precise terminology and a neutral, structured style.
If you like to read this Wiki in English or any other language, please consider using your browser’s translation feature.

Translations **from German** produces far better results than automatic translations **from English into German** or other european languages due to the specifications of the languages.

If you encounter issues with the translation or have suggestions for improvement, please share your experience in the discussions board. Your feedback is appreciated!

## 🇫🇷 Français

Cette documentation a été rédigée à l'origine en allemand simplifié, avec une terminologie précise et un style structuré et neutre.

Si vous lisez ce texte en français (ou dans une autre langue), nous vous recommandons d’utiliser la fonction de traduction automatique de votre navigateur. Les traductions **depuis l’allemand vers le français** donnent généralement de meilleurs résultats que les traductions **depuis l’anglais**.

Si vous rencontrez des problèmes ou avez des suggestions, n’hésitez pas à partager votre expérience sur le forum de discussion. Merci pour votre retour!

## 🇪🇸 Español

Esta documentación fue escrita originalmente en alemán simplificado, utilizando una terminología precisa y un estilo estructurado y neutro.

Si estás leyendo esto en español (u otro idioma), te recomendamos usar la función de traducción automática de tu navegador. Las traducciones **del alemán al español** suelen ofrecer mejores resultados que las traducciones **desde el inglés**.

Si encuentras problemas o tienes sugerencias, por favor comparte tu experiencia en el foro de discusión. ¡Agradecemos tus comentarios!

## 🇮🇹 Italiano

Questa documentazione è stata scritta originariamente in tedesco semplificato, utilizzando una terminologia precisa e uno stile neutro e strutturato.

Se stai leggendo questo testo in italiano (o in un'altra lingua), ti consigliamo di usare la funzione di traduzione automatica del tuo browser. Le traduzioni **dal tedesco all’italiano** tendono a produrre risultati migliori rispetto alle traduzioni **dall’inglese**.

Se riscontri problemi o hai suggerimenti, ti invitiamo a condividere la tua esperienza nel forum di discussione. Il tuo feedback è molto apprezzato!

***

# Was ist der **Wetter•Freund**?

Wer sich mit Smarthome beschäftigt und verschiedene Automatisierungen anstrebt benötigt irgendwann eine eigene Umweltsensorik. Hier ist mein erstes Projekt: ein Wettersensor.

Er misst Temperatur, Luftdruck und Luftfeuchtigkeit und errechnet daraus weitere Werte. Die Software dient in erster Linie dem Monitoring und der Administration. Deshalb ist es kein typisches "Wetter-Dashboard". Aber ich habe schon Wert darauf gelegt, dass man es gerne anschaut. Dazu ist es 100% responsiv und gut für das Smartphone-Display geeignet.

# Hardware-Bausteine:

Folgende Hardware wird benötigt:

## BME280:

Der BME280 misst Temperatur, Luftdruck und Luftfeuchtigkeit. Es gibt ihn für 3,3V und 5V. Da der ESP mit 3,3V arbeitet sollte der BME dieselbe Spannung nutzen. Es gibt auch einen BM**P**280 - ACHTUNG: Verwechslungsgefahr – dieser misst nur Temperatur und Luftdruck. Keine Luftfeuchtigkeit!

<img width="447" height="452" alt="Bildschirmfoto 2025-11-26 um 00 35 27" src="https://github.com/user-attachments/assets/ddaf8f76-96b9-4f76-a024-59761e7bd4c5" />

## ESP-02S:

Dieser ESP wurde ursprünglich für TUYA entwickelt und steckt noch in vielen älteren Tuya-Geräten (vor allem smarte Steckdosen und Lampen). Nachdem Tuya inzwischn Beken-Mikrocontroller einsetzt sind diese frei im Handel erhältlich. Sie haben einen Flash-Speicher von 1MB, wodurch man ihnen einen ordentliche Portion Code mitgeben kann!

Natürlich haben sie bauartbedingt nicht sehr viele GPIOs - aber mit fünf digitalen und einem analogen Port sind sie ideal für Sensoren.

<img width="225" height="252" alt="Bildschirmfoto 2025-11-26 um 00 33 05" src="https://github.com/user-attachments/assets/b8f239b2-a005-4a03-a8bf-5555ecb0256a" />
<img width="499" height="277" alt="ESP-02S" src="https://github.com/user-attachments/assets/b251b4ac-b912-4d51-8297-4e6cc70cc178" />

Leider haben diese Mikrocontroller einen Nachteil:

Sie sind für die senkrechte Montage auf einem Board gedacht. Meine Versuche einen entsprechenden Schlitz in eine Lochrasterplatine zu fräsen und ihn dort zu verdrahten waren nicht wirklich erfolgreich. Aber dann habe ich das hier gefunden:

![Mittel (IMG_6262)](https://github.com/user-attachments/assets/0d0e0fb3-3389-405e-9593-a91cc261354e)

Diese kleinen Breakout Boards werden für wenig Geld auf [ebay](https://www.ebay.de/itm/166160863000) verkauft. Wer den ESP-02S einsetzt sollte die unbedingt haben.

## Buck-Konverter:

Die Stromzuführung sollte immer 5V betragen. Dadurch fallen Spannungsverluste bei längeren Kabeln nicht so sehr ins Gewicht. Der Buck-Konverter direkt vor dem ESP sorgt dann für eine gleichmäßige Spannungsversorgung mit 3,3V. Die 5V Eingangsspannung sorgen zudem dafür dass er nicht zu heiß wird.

<img width="251" height="212" alt="Bildschirmfoto 2025-11-26 um 00 36 56" src="https://github.com/user-attachments/assets/b17a1d73-f6b8-435b-91ba-35ace171265e" />
<img width="251" height="212" alt="Bildschirmfoto 2025-11-26 um 00 37 06" src="https://github.com/user-attachments/assets/0113e40e-efd8-4e76-80a1-06f2c5232ce9" />

Ich nutze meistens diese kleinen Konverter, die man mit einer Lötbrücke auf die Ausgangsspannung einstellen ODER mit dem Potentiometer regulieren kann. Achtung undokumentiert: nach dem Setzen der Lötbrücke muss man die Leiterbahn-Verbindung an ADJ trennen (Cuttermesser oder Schraubendreher)! **Ohne Lötbrücke** und **mit ADJ** lässt sich die Ausgangsspannung über das Potentiometer einstellen!

## Netzteil:

Da gibt es keine Alternative: nehmt ein altes Netzteil/Ladekabel mit festem Kabel (nicht USB!) von einem alten Handy! Diese Netzteile sind nicht nur sehr gut stabilisiert, sondern sie pegeln sich selbständig auf den Verbraucher ein - sie sind ja eigentlich zum Laden der Akkus gedacht.

![Mittel (IMG_6263)](https://github.com/user-attachments/assets/43fbfbbd-e6fe-47e3-b424-89b20d85ae89)

Wenn ihr kein solches Netzteil habt: Fragt im Bekanntenkreis - oder macht einen Aushang beim Supermarkt. Ich habe von einem netten Menschen eine ganze Kiste solcher Netzteile bekommen, die er sonst weggeworfen hätte.

USB ist übrigens keine Option (ausser ihr nehmt einen anderen ESP auf einem Development-Board mit USB). Denn USB benötigt neben + und GND noch zwei Kabel zur Datenübertragung zwischen Netzteil und Verbraucher. Ohne Daten kein Strom.

## ... und ausserdem:

Man benötigt noch Lochrasterplatinen (6x28), Kabelklemmen, optional eine LED für die Illumination, optional Schraubklemmen (Terminal Block) und ebenfalls optional JST-Stecker und Buchsen im Rastermaß der Platine (2,54mm). Dazu braucht man aber eine Crimpzange! Steckerleisten können nicht schaden falls man mal eine Komponente austauschen muss.

Und Kabel natürlich. Seit ich bei AliExpress diese Kabel (28AWG) gefunden habe:

<img width="378" height="328" alt="Bildschirmfoto 2025-11-26 um 00 38 09" src="https://github.com/user-attachments/assets/b3c3de4b-8e97-40b7-a8c6-ac5c51454712" />

... kommt mit nichts anderes mehr unter den Lötkolben. Vorteil: sie sind mit Silikon ummantelt. Das kann man mit den Fingernägeln abisolieren und es ist sehr hitzefest. Sprich: selbst bei mehrmaligem An- und Ablöten schmilzt die Ummantelung nicht. Absolut empfehlenswert.

## Gehäuse:

Das Sensorgehäuse ist das teuerste Bauteil. Ich habe eine Ersatzgehäuse für einen TFA-Dostmann Wettersensor genommen - das war der billigste (ca. 12€)

<img width="487" height="763" alt="Bildschirmfoto 2025-11-26 um 00 40 56" src="https://github.com/user-attachments/assets/34cf8915-a757-4c94-9ede-cce506911928" />

Das Oberteil ist über ein Bajonett mit dem Boden verbunden. Innen ist eine kleine senkrechte Halterung für den Dostmann-Sensor. Dort habe ich die Platinen angebracht. 

# Zusammenbau:

Der Schaltplan zeigt die Verdrahtung der Komponenten:

<img width="861" height="679" alt="Schaltplan 1" src="https://github.com/user-attachments/assets/7745213f-59f9-431c-a1eb-a1574eac3435" />

Wichtig sind hierbei die Brücken am BME280: CSB->GND und SDO->VCC. Damit wird den einzelnen Sensoren der richtige Registerplatz zugewiesen. Da hier kein weiterer Sensor eingesetzt wird ist das nicht zwingend nötig. Nutzen noch weitere Endgeräte den I2C-Bus kann es zu Adressekonflikten kommen. Ich habe es hier gemacht um ganz sicher zu gehen, dass die Treiber die Sensoren am richtigen Ort finden.


