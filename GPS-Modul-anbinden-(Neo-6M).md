**anschliessen**

* VCC to Pin 1, which is 3.3v
* TX to Pin 10, which is RX (GPIO15)
* RX to Pin 8, Which is TX (GPIO14)
* Gnd to Pin 6, which is Gnd

_!! TX kommt also auf den RX des Raspi; und RX kommt auf den TX vom Raspi_
_Hintergrund: Empfänger an Sender und umgekehrt!_


**Serielle Schnittstelle aktivieren**

* über "sudo raspi-config"
* dort unter Interfaces: Verbindung der seriellen Schnittstelle auf Konsole
* deaktivieren, aber Schnittstelle grundsätzlich aktivieren.
* REBOOT


**Verbindung testen**

* Die serielle Schnittstelle ist nun via /dev/serial0 erreichbar.
* Der Datenstrom an dieser Schnittstelle kann verfolgt werden: sudo cat /dev/serial0
*   nur wenn hier ein Output kommt, steht die Verbindung
* GPSD-Dienst starten: sudo gpsd /dev/serial0 -F /var/run/gpsd.sock
* GPS-Daten anzeigen: cgps -s


**GPS bei Systemstart automatisch starten**
* Ziel: GPS-Fix wird bereits ab Systemstart gesucht
* sudo vi /etc/rc.local
* Zeile hinzufügen: gpsd /dev/serial0 -F /var/run/gpsd.sock ("sudo" wird nicht benötigt, da in diesem Skript alle Befehle per root ausgeführt werden)


**Python GPSD-Modul installieren**
* sudo pip3 install gpsd-py3
* Webseite zum Modul: https://pypi.python.org/pypi/gpsd-py3/0.2.0
* Sample Code: https://github.com/MartijnBraam/gpsd-py3/blob/master/DOCS.md