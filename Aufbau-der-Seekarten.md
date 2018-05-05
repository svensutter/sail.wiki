Seekarten werden als Textfiles abgelegt unter /lakemaps/seename.txt

## Aufbau
* Nach "Navigable:" kommen alle Punkte, die das Hauptpolygon bilden, also den fahrbaren Bereich im See. Dies ist genau 1 Polygon, weder mehr noch weniger.
* Falls es innerhalb dieses Polygons nicht fahrbare Bereiche gibt (z. B. Floss), wird dazu ein oder mehrere neue Polygone aufgelistet, die jeweils mit "Exclude" eingeleitet werden, dann kommt eine Bezeichnung und dann ein Doppelpunkt, also z. B.: "Exclude Insel:"
* Sollte es keine Excludes geben, einfach weglassen.
* Bojen werden genau gleich eingeleitet wie die Excludes, einfach mit "Buoy".
* Auch da: Wenn es keine Bojen braucht, einfach weglassen.