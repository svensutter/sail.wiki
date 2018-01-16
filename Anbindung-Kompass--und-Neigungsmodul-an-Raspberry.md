Folgende Schritte waren für Anbindung des Kompass HMC5883L notwendig:

Kabel verbinden
- „3V3“ an 3V (Pin 1)
- „GND“ an Ground (Pin 9)
- „SDA“ an GPIO02 (Pin 3, SDA1, i2c)
- „SCL“ an GPIO04 (Pin 5, SCL1, i2c)

Über grafische Shell-Config („sudo raspi-config“) i2c aktivieren.

Test der Verbindung: i2cdetect -y 1 (in shell)
Sollte „1e“ ausgeben in grosser Tabelle.

2. Zusätzliche Schritte für Neigungssensor:
Kabel: Parallel verbunden zu Kompass
Ergänzung in etc/modules: i2c-bcm2708 (auf eigene Zeile)

Test der Verbindung: i2cdetect -y 1 (in shell)
nun erscheinen 2 Werte