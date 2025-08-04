# Graph-Algorithm-Visualisation

Eine Sammlung kleiner Python-Werkzeuge zur Demonstration klassischer
Graphalgorithmen.  Die Skripte sind vor allem für didaktische Zwecke gedacht
und zeigen Schritt für Schritt, wie Algorithmen zur Bestimmung kürzester
Wege oder maximaler Flüsse arbeiten.

## Inhalt

* **generischer_kürzeste Pfade_Algorithmus.pyw** – PyQt-Anwendung zur
  interaktiven Visualisierung von Kürzeste‑Pfad‑Algorithmen.  Der Benutzer
  kann einen gerichteten Graphen eingeben und die Berechnung Schritt für
  Schritt verfolgen.
* **kürzeste Pfade/** – einfache Beispielskripte zu Dijkstra, dem
  kürzeste‑Pfad‑Algorithmus für DAGs sowie weitere Varianten.
* **Fluss Algorithmen/** – Implementierungen von Ford‑Fulkerson‑Varianten
  zur Bestimmung eines maximalen Flusses.

## Voraussetzungen

Die Python-Skripte wurden mit Python 3 erstellt. Für die grafische Oberfläche
werden zusätzlich folgende Bibliotheken benötigt:

```bash
pip install PyQt5 networkx matplotlib
```

## Starten der GUI

```bash
python generischer_kürzeste\ Pfade_Algorithmus.pyw
```

Nach dem Start kann ein Graph über das Eingabefeld definiert werden. Mit den
Buttons lässt sich der Algorithmus Schritt für Schritt ausführen und der
aktuelle Zustand des Graphen wird grafisch dargestellt.

## Ausführen der Beispielskripte

Neben der GUI können die einzelnen Algorithmus-Beispiele direkt in der
Kommandozeile ausgeführt werden, z. B.:

```bash
python "kürzeste Pfade/dijkstra.py"
python "Fluss Algorithmen/markierungsalgorithmus.py"
```

Die Skripte geben ihren Fortschritt und die gefundenen Ergebnisse auf der
Konsole aus.
