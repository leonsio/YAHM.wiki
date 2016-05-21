# Übersicht aktuell bekannter Probleme und Lösungen

### Fehlermeldung: VirtualDevices und HmIP-RF nicht erreichbar
**Problem** Nach dem Start der GUI kommt nach einiger Zeit die Fehlermeldung dass VirtualDevices bzw. HmIP-RF Dienst nicht erreichbar wäre.

**Lösung**
Diese Dienste wurde in der Firmware ab 2.17.x mit der Unterstützung von Homematic-IP eingefügt, welche von YAHM zum aktuellen Zeitpunkt nicht unterstützt wird. Deswegen ist es notwendig den Dienst Homematic-IP im YAHM zu deaktivieren.

```
sudo yahm-module -f -m homematic-ip disable
```

### "Allgemeine Einstellungen" lässt sich nicht öffnen
**Problem** 
Beim Klick auf die Seite allgemeine Einstellungen wird das Hintergrund ausgegraut, es öffnet sich jedoch kein Dialog.

**Lösung**
Dieser Fehler kommt, beim fehlerhaften Download der HMServer.jar Datei im Zuge von der Deaktivierung der Homematic-IP Funktion. Diese Datei befindet sich im Ordner /opt/HMServer und muss ca 9.2 MB groß sein. Die aktuelle Version befindet sich im [OCCU Repository](https://github.com/eq-3/occu/blob/master/HMserver/opt/HMServer/HMServer.jar) (bzw. [Download-Link](https://github.com/eq-3/occu/raw/master/HMserver/opt/HMServer/HMServer.jar))


### Funkmodul funktioniert nicht unter CCU2
**Problem** 
Das Funkmodul funktioniert nach der Installation nicht, bzw. lässt sich nicht bedienen. Es kommt Fehlermeldung BidCos-RF nicht erreichbar.

**Lösung**
Im Zuge der Installation von dem Funkmodul (in CCU2 oder als Fake-GW) wird die serielle Konsole von Raspberry Pi abgeschaltet. Es kann jedoch zu Problemen kommen, wenn die serielle Konsole vorher per **raspi-config* abgeschaltet wurde.

### Quickinstall bricht ab, wo fine ich die Logs?
Alle Logs die im Zuge von **quickinstall** generiert werden, befinden sich unter _**/var/log/yahm/**_ Verzeichnis, getrennt nach dem jeweiligen Gebiet.

### Wo finde ich die Boot Logs/Meldungen
Alle Boot-Logs befinden sich im _**/var/log/yahm/**_ Verzeichnis in der Datei {NAME}_console.log. wobei {NAME} für den Namen des Containers steht (-n Flag)

### Nach apt-get upgrade funktioniert Funkmodul nicht mehr und /dev/ttyAMA0 ist verschwunden
in /boot/config folgenden Eintrag hinzufügen, bzw. anpassen **enable_uart=1**