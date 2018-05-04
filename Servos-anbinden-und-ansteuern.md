DAS IST NOCH UNGETESTET, NUR INFOS AUS NETZ.

# Segel-Servo
* Der Segel-Servo (b1226) macht insgesamt 8 Umdrehungen.
* Wird genau gleich angesteuert wie jeder andere Servo. Der Unterschied ist nur, dass ein normaler Servo mit derselben Ansteuerung sich von 0-180 Grad dreht, und der Segelsensor eben über 8 Umdrehungen.

# Ansteuerung (gilt für alle Servos)
* Puls (3.3-5V, also GPIO) von 1-2ms: 1ms Endposition, 2ms anderes Ende, 1,5ms Mitte.
* Der Puls wird alle 50ms wiederholt.
* Die Spannungsversorgung (6V) läuft nicht über den Raspi, da dieser ja keine 6V hat.