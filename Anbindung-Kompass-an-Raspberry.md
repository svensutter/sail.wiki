Folgende Schritte waren für Anbindung des Kompass HMC5883L notwendig:

Kabel verbinden
- „3V3“ an 3V (Pin 1)
- „GND“ an Ground (Pin 9)
- „SDA“ an GPIO02 (Pin 3, SDA1, i2c)
- „SCL“ an GPIO04 (Pin 7, SCL1, i2c)

Über grafische Shell-Config („sudo raspi-config“) i2c aktivieren.

Test der Verbindung: i2cdetect -y 1 (in shell)
Sollte „1e“ ausgeben in grosser Tabelle.

So wie wir das verstanden haben, könnte jetzt mit dem Modul smbus von Python gearbeitet werden, früher scheint dazu ein externen Modul notwendig gewesen zu sein (quick2wire). Unser Testpythonscript aus dem Internet hat aber noch nicht vernünftige Werte ausgegeben - aber Werte!