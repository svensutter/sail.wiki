Eine Schaltung mit wenigen Komponenten, könnte folgendermassen aussehen:

* 1 Transistor-Schalter aus dem RC-Modellbau
* 1 Logik-Element (OR)

Der Transistor-Schalter würde parallel an den Empfänger-Output für den Segelservo angeschlossen werden. Dieser würde schalten, sobald dort ein anderes Signal als die engste Segelstellung anliegt.

Damit schaltet der Transistor einen Stromkreis (z. B. gespeist durch Powerbank), woran wiederum ein Logikbaustein mit OR-Funktion angeschlossen ist. Denn der Transistor gibt ja nur zwei Zustände aus: Spannung oder nicht.

Der OR-Baustein schaltet dann entweder die beiden Steuerleitungen zwischen Raspberry und Servos durch, oder die vom Empfänger. Fazit: Immer wenn der Segelsteuerknüppel nicht in 0-Stellung ist, kann mit Fernbedienung gearbeitet werden, sonst übernimmt Raspberry.

Evtl. ist ein Baustein zu finden, der bereits alleine in der Lage ist, um 4 Verbindungen zu schalten, sonst müsste man einfach mit mehreren Bausteinen arbeiten. Bezugsquellen: Conrad oder Distrelec.

Alternativ könnte mit Relais (Öffner, Schliesser) gearbeitet werden, ist aber elektronisch nicht nötig.