# Die Raspberry-Pi-Kamera

## Hardware
Die Kamera hat eine native Auflösung von 2592 x 2464. Weiter unten befindet sich ein Link zur Tabelle, in der alle Auflösungen der Kamera aufgelistet werden. Die maximale Belichtungszeit liegt bei 10sec, die maximale Framerate bei 90. In der Realität sind diese Werte allerdings deutlich niedriger, insbesondere wenn die Bilder nicht mehr nur auf der GPU verarbeitet werden, sondern auch auf dem ARM Chip.

## Parameter
Es folgt eine Auflistung der Parameter der PiCamera-Klasse des picamera-Moduls.

### Grundlegende
**brightness**: Die Helligkeit des Bildes. Die Werte müssen ganzzahlig sein und zwischen 0 und 100 liegen.

**contrast**: Der Kontrast des Bildes. Werte von -100 bis 100 sind möglich, wobei 0 default ist.

**saturation**: Die Sättigung, also die Berücksichtigung der Farbwerte. -100 bedeutet schwarz/weiß, 100 enthält die größte Farbvielfalt.

### Weißabgleich
(engl. auto-white-balance)

**awb_mode**: Der Modus für den automatischen Weißabgleich. Standardmäßig steht diese Einstellung auf _auto_, welche versucht, den besten Wert automatisch zu ermitteln. Mögliche andere Werte sind: _off_, _sunlight_, _cloudy_, _shade_, _tungsten_, _fluorescent_, _incandescent_, _flash_, _horizon_.

**awb_gains**: Hat nur einen Einfluss, wenn _awb_mode_ auf ‚off‘ steht. Dann kann ein Tupel mit rot/blau-Werten spezifiziert werden. Laut Doku liegen typische Werte zwischen 0 und 8 (Gleitkommazahlen).

**drc_strength**: Die variable Kompression der Bildwerte. Normalerweise auf ‚off‘, kann aber auch ‚low‘, ‚medium‘ oder ‚high‘ sein. In diesem Fall beeinflusst/überschreibt es die _awb_mode_ und _awb_gains_ Werte.

## Links
* [Tabelle der verschiedenen Kamera-Modi](https://picamera.readthedocs.io/en/release-1.13/fov.html#sensor-modes)
* [Forenbeitrag zur Deaktivierung der automatischen Anpassung](https://www.raspberrypi.org/forums/viewtopic.php?f=43&t=65163)