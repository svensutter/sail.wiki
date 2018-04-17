**SPI einrichten**
1. sudo raspi-config
2. 5) Interface Options
3. P4) SPI aktivieren

**AD-Wandler anschliessen (MPC3008)**
* Aufbau mit 5V, da Winkelaufnehmer mit 5V läuft
* VDD und VREF an 5V vom Raspi
* AGND und DGND auf Ground vom Raspi
* SPI-Schnittstelle verbinden:
- AD-Pin 10 (CS) auf GPIO 24 (CE0)
- AD-Pin 11 (DIN) auf GPIO 19 (MOSI)
- AD-Pin 12 (DOUT) auf GPIO 21 (MISO)
- AD-Pin 13 (CLK) auf GPIO 23 (SCLK)

**Winkelaufnehmer an AD-Wandler anschliessen**
* Rotes Kabel an Spannung (5V)
* Schwarzes Kabel auf Ground
* Weisses Kabel (Output: 10-90% von 5V) auf Channel 0 (AD-Pin 1)
