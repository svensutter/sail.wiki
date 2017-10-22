* Objekte zuerst definieren (Klasse)
* Dann können 1 oder mehrere Instanzen davon erstellt werden
* Ein Objekt enthält Attribute (quasi Variablen) und Methoden (quasi Funktionen)
* Wichtig: mit Objekten kann dann auch das (bessere) Multithreading umgesetzt werden

Attribute werden der Instanz eig. gleich wie bei einer Variable übergeben, ohne dass diese zuvor in der Klasse definiert werden müssten. Umgekehrt kann aber auch innerhalb der Klasse eine Variable gesetzt werden und dann ebenso über Instanz.Variable abgerufen werden.
Bspw.: compass.nordwinkel = gps.nordwinkel()

Instanzen können dazu bewegt werden, etwas zu tun. Das sind dann die Methoden, was nichts anderes ist als Funktionen in der Klasse.
Bspw.: if compass.nosailzone():   usw. 
Damit würde die Instanzen überprüfen, ob der Zielpunkt direkt im Wind liegt und dementsprechend true/false zurückgeben.