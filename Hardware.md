# Zusammenbau:

## Schaltplan:

Der Schaltplan zeigt die Verdrahtung der Komponenten:

<img width="861" height="679" alt="Schaltplan 1" src="https://github.com/user-attachments/assets/7745213f-59f9-431c-a1eb-a1574eac3435" />

Wichtig sind hierbei die Brücken am BME280: CSB->GND und SDO->VCC. Damit wird den einzelnen Sensoren der richtige Registerplatz zugewiesen. Da hier kein weiterer Sensor eingesetzt wird ist das nicht zwingend nötig. Nutzen noch weitere Endgeräte den I2C-Bus kann es zu Adressekonflikten kommen. Ich habe es hier gemacht um ganz sicher zu gehen, dass die Treiber die Sensoren am richtigen Ort finden.
