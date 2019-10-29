#  Justage 

**Benötigte Zeit:** ca. 5 - 30 Minuten, je nachdem, wie viel verstellt werden muss und wie viel Erfahrung du hast

**Benötigte Werkzeuge:**

* Schlitzschraubenzieher
* Inbus-Schlüssel

----

## Wozu dienen die einzelnen Komponenten?

###  Laser 
Lichtverstärkung durch stimmulierte Emission von Strahlung → Laserlicht erfüllt bestimmte Anforderungen:

* kohärent
* monochromatisch


###  Linse 
Weitet den Laserstrahl auf, damit das Objekt nicht überbelichtet und voll beleuchtet ist. Momentan ist eine plankonvexe Linse der Brennweite 30mm in Betrieb.

###  Strahlteiler 

teilt den Strahl in 2 Laserstrahlen

1. einer geht durch Objekt hindurch
2. der andere Strahl wird nach oben auf den Spiegel abgelenkt und von dort trifft er direkt auf die Kamera 

Dadurch, dass der eine Strahl direkt durch das Objekt geht und der andere nicht, kommt es zur Interferenz der beiden Strahlen auf der Kamera, wo sie wieder aufeinander treffen.

Denn dadurch, dass die Wellen unterschiedlich lang durch das Objekt brauchen, verschieben sich die Wellenberge und Wellentäler und es kommt mit den Wellen des 2. Strahls zu destruktiver und konstruktiver Interferenz durch Überlagerung. Damit erhält man Informationen über die Höhe des Objekts.


###  Spiegel 
Der Spiegel sorgt dafür, dass der 2. Strahl auf die Kamera trifft.


###  Objekt 
Das Objekt ist die Probe, von der das 3D-Bild aufgenommen werden soll. Es wird in den dafür vorgesehenen Objektträger gelegt.


###  Objektiv 

Das Objektiv, zwischen Objekt und Kamera, vergrößert die Aufnahme, damit man auch kleine Strukturen, erkennen kann. Dieses Teil findet man auch in „normalen“ Mikroskopen.


###  Kamera + Raspberry Pi 

Auf die Kamera sollen am Ende beide Laserstrahlen treffen. Der RaspberryPi, der an die Kamera angeschlossen ist, rechnet aus dem Unterschied der Wellen vom 1. und 2. Laserstrahl unser 3D-Bild aus. Mehr dazu später.


## Justage mit Laserpointer

In jedem Schritt solltest du alle Schrauben fest anziehen. Sonst musst du immer wieder von vorne anfangen!

Als erstes wird nur die untere Schiene betrachtet. Unser Referenzstrahl über den Spiegel ignorieren wir für den Anfang.

Tipp: Deck den Spiegel einfach mit einem Stück Papier ab.

![Justages mit Laserpointer](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/justage-laserpointer/justage-01.jpg)


### Schritt 1

Der Laser sollte ungefähr gerade, parallel zum Aufbau stehen. 
Der Strahl sollte durch die Mitte des Objekts gehen (bzw. durch einen Teil des Objektes durchgehen) und in die Mitte der Kamera treffen. 

![Justages mit Laserpointer](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/justage-laserpointer/justage-02.jpg)

![Justages mit Laserpointer](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/justage-laserpointer/justage-03.jpg)


(Die Abstände der einzelnen Komponenten zueinander grob einstellen (siehe Bild): Bild Geogebra + Maßstab)


### Schritt 2

Der Strahl sollte möglichst mittig durch alle Komponenten gehen. Falls das nicht der Fall ist, solltest du deine Komponenten anpassen und erst im schlimmsten Fall den Laser

Tipp: Halte ein weißes Papier vor oder hinter die Komponenten, um zu sehen wie der Laser dieses trifft. Dadurch gefährdest du deine Augen nicht. 

![Justages mit Laserpointer](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/justage-laserpointer/justage-04.jpg)


generelle Einstellung der Komponenten:

rechts/links: Dafür brauchst du den Inbus. Indem du die Schrauben, die in der Platte der Komponentenhalterung stecken, lockerst, kannst du die Komponente nach rechts oder links bewegen.

oben/unten: Dafür musst du nur die beiden großen schwarzen Schrauben lockern. Wie du sehen kannst, befindet sich die "Stangenhalterungen" der Komponenten in einer Röhre und wird darin von den beiden Schrauben festgeklemmt. 

Tipp: Wenn du die Schrauben öffnest, halte deine Komponente fest, sonst rutscht sie nach unten weg.


### Schritt 3

Jetzt kümmern wir uns um unseren Referenzstrahl:
 
Der Abstand zwischen Strahlteiler und Objekt sollte der Dicke zweier Bleistifte entsprechen. Der Strahl, der vom Strahlteiler nach oben abgelenkt wird, sollte einigermaßen mittig auf den Spiegel treffen. 


![Justages mit Laserpointer](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/justage-laserpointer/justage-05.jpg)


![Justages mit Laserpointer](https://github.com/holmos-mikroskop/holmos/blob/master/doku-img/justage-laserpointer/justage-06.jpg)


### Schritt 4

Der Referenzstrahl sollte auf die Kamera treffen. Dafür musst du den Spiegel kippen. 

Für die grobe Einstellung kannst du die große Schraube am Spiegel öffnen und den Spiegel vorsichtig drehen. 

Für die Feineinstellung kannst du die zwei kleinen Schrauben direkt am Spiegel verwenden. Sie kippen den Spiegel leicht in verschiedene Richtungen.
