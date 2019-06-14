![Screenshot GUI Fourier](https://github.com/holmos-mikroskop/holmos/blob/master/screenshot-gui-qt-fourier.png)

[https://github.com/holmos-frs/gui-qt|gui-qt](https://github.com/holmos-frs/gui-qt|gui-qt), der die Rohbilder auf dem Raspberry Pi mit der Kamera aufnimmt und über HTTP verfügbar macht, und gui-qt, das die Bilder dort abholt und die Phaseninformation zurückrechnet.

gui-qt kann ohne Probleme auch auf einem anderen Rechner ausgeführt werden, bei der Bildübertragung über LAN ist allerdings zu bedenken dass die Rohbilder etwa 30 MB groß sind, weshalb eine Echtzeitauswertung in diesem Fall eher unmöglich bleibt.
