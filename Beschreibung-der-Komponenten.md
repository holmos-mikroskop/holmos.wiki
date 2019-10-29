**Benötigte Zeit:** ca. 5 - 30 Minuten, je nachdem, wie viel verstellt werden muss und wie viel Erfahrung du hast

**Benötigte Werkzeuge:**

* Schlitzschraubenzieher
* Inbus-Schlüssel

----

## Wozu dienen die einzelnen Komponenten?

![Schematischer Aufbau](https://github.com/holmos-mikroskop/holmos/blob/master/3D-druck/Positionsnummern%20mit%20Liste.PNG?raw=true)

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

