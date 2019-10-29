## Vorbereitung

* [Quelle der Dateien](https://github.com/holmos-frs/Auswertung-Konsole) 
* Folgende Dateien herunterladen:  [Auswertung ohne Notebook](https://github.com/holmos-frs/algo/tree/master/Auswertung%20ohne%20Notebook)

Legt das Bild, welches ihr auswerten wollt, in den selben Ordner wie die heruntergeladenen Dateien.

## Auswertung unter Linux
Öffnet ein Terminal im Ordner und gebt folgenden Befehl ein: 

```
python3 einfache-auswertung.py <Name der Bilddatei>
```

![Einfache Auswertung 001](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/doku-img/doku-img/einfache-auswertung_001.png)


## Auswertung unter Windows
Hierfür benötigt ihr [Anaconda](https://github.com/holmos-mikroskop/holmos/wiki/Installieren-von-Anaconda-zum-Anzeigen-von-Jupyter-Notebooks)

1. Öffnet die Anaconda Prompt. 
2. Navigiert zu dem Ordner in welchem das heruntergeladene Skript liegt, dies könnt ihr mithilfe der Befehle "cd .." machen, mit welchem ihr den übergeordneten Ordner kommt, "cd [name eines Ordners]" mit hilfe ihr einen Ordner öffnen könnt und "dir", welches euch alle Ordner im Verzeichnis anzeigt.
3. Gebt nun den folgenden Befehl ein 

``` 
python einfache-auswertung.py <Name der Bilddatei>
```

## Durchführen der Auswertung
Es öffnet sich ein Fenster mit der FFT des Bildes, in dem man dann mit Hilfe des Zoomes und des Mauszeigers den Mittelpunkt des Satelliten herausfinden kann. Diesen muss man sich (leider noch) notieren. Dann dieses Fenster schließen.

![Einfache Auswertung 002](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/doku-img/doku-img/einfache-auswertung_002.png)


Die notierten Koordinaten nun im Terminal eingeben.

![Einfache Auswertung 003](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/doku-img/doku-img/einfache-auswertung_003.png)

Nun noch ENTER drücken und warten, ca. eine halbe Minute. Dann erscheint die Auswertung in einem neuen Fenster.

![Einfache Auswertung 004](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/doku-img/doku-img/einfache-auswertung_004.png)

Für eine 3D Ansicht im Browser einfach ein Doppelklick im Ordner auf die index.html und der Browser öffnet sich und man kann sich mit der Maus auf dem Objekt umsehen und reinzoomen. 

* * *

Es sind gleichbedeutend:

    Berg — Tal
    Bild oben — Bild unten
    Referenzstrahl schräg von oben — schräg von unten

* * *

![Einfache Auswertung 005](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/doku-img/doku-img/einfache-auswertung_005.png)