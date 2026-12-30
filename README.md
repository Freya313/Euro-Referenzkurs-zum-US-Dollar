# Euro-Referenzkurs zum US-Dollar

## Frage
An welchen Tagen seit 1999 hat sich der Kurs ungewöhnlich stark verändert?

## Daten
Deutsche Bundesbank, Zeitreihe `BBEX3.D.USD.EUR.BB.AC.000` (Euro-Referenzkurs der EZB, 1 EUR = x USD), 01.01.1999 bis 29.12.2026, abgerufen am 30.12.2026.

## Vorgehen
1. Daten über die API der Bundesbank laden
2. Datum und Kurs umwandeln, Tage ohne Kurs entfernen
3. Prozentuale Veränderung zum vorherigen Handelstag berechnen
4. Ausreißer suchen (mehr als 4 Standardabweichungen vom Mittelwert)
5. Kurs, Veränderungen und Ausreißer visualisieren

## Ergebnis
| Schwelle (Standardabweichungen) | Ausreißer |
|---|---|
| 3 | 87 Tage |
| 4 | 17 Tage |
| 5 | 6 Tage |

Die 17 Ausreißer treten gehäuft auf, besonders 2008.

## Grenzen
- Die Schwelle ist selbst gewählt.
- Die Standardabweichung wird über den gesamten Zeitraum berechnet. Ruhige und turbulente Phasen werden nicht getrennt beurteilt.
- Die Analyse belegt keine Ursachen.

## Ausführen
`Euro_Referenzkurs_zum_US_Dollar.ipynb` in Google Colab oder Jupyter öffnen und alle Zellen ausführen. Benötigt werden `pandas` und `matplotlib`.

## Hinweis
Übungsprojekt, erstellt mit Anleitung durch eine KI (Claude).
