# Übersicht aktuell bekannter Probleme und Lösungen

### "Allgemeine Einstellungen" lässt sich nicht öffnen
**Problem** 
Beim Klick auf die Seite allgemeine Einstellungen wird das Hintergrund ausgegraut, es öffnet sich jedoch kein Dialog.

**Lösung**
Dieser Fehler kommt, beim fehlerhaften Download der HMServer.jar Datei im Zuge von der Deaktivierung der Homematic-IP Funktion. Diese Datei befindet sich im Ordner /opt/HMServer und muss ca 9.2 MB groß sein. Die aktuelle Version befindet sich im [OCCU Repository](https://github.com/eq-3/occu/blob/master/HMserver/opt/HMServer/HMServer.jar) (bzw. [Download-Link](https://github.com/eq-3/occu/raw/master/HMserver/opt/HMServer/HMServer.jar)


### Funkmodul funktioniert nicht unter CCU2
**Problem** 
Das Funkmodul funktioniert nach der Installation nicht, bzw. lässt sich nicht bedienen. Es kommt Fehlermeldung BidCos-RF nicht erreichbar.

**Lösung*
Im Zuge der Installation von dem Funkmodul (in CCU2 oder als Fake-GW) wird die serielle Konsole von Raspberry Pi abgeschaltet. Es kann jedoch zu Problemen kommen, wenn die serielle Konsole vorher per **raspi-config* abgeschaltet wurde.