## Installation:
Bitte beachten Sie die Hinweise bzw. verfügbaren [Module](https://github.com/leonsio/YAHM/wiki/YAHM-Module#available) wie z.B. [Das Raspberry Pi Funkmodul](https://github.com/leonsio/YAHM/wiki/YAHM-Module:-HM-MOD-RPI-PCB). Die Module müssen nach der Installation manuell aktiviert werden.

### Automatisiert: 
Es wird automatisch ein aktuelles CCU2 Image installiert und das Netzwerk konfiguriert. Diese Installation ist für wenig erfahrene Benutzer auf einem frischen minimalen Debian/Raspbian empfehlenswert.  Die frisch installierte CCU2 wird eine IP per DHCP abrufen, diese kann durch **sudo yahm-ctl info** nach dem Start des Kontainers angezeigt werden.

```
wget -nv -O- https://raw.githubusercontent.com/leonsio/YAHM/master/yahm-init | sudo -E  bash -s quickinstall -
```

### Angepasst:

Mit dieser Methode wird lediglich die aktuelle YAHM Version runtergeladen und unter **/opt/YAHM/bin** installiert, anschließend muss mit Hilfe von YAHM ein [LXC Kontainer](https://github.com/leonsio/YAHM/wiki/YAHM-LXC) angelegt und das [Netzwerk](https://github.com/leonsio/YAHM/wiki/YAHM-Netzwerk) konfiguriert werden.

```
wget -nv -O- https://raw.githubusercontent.com/leonsio/YAHM/master/yahm-init | sudo -E  bash -
```

Folgende Schritte sind mindestens notwendig um ein CCU2 Image innerhalb von YAHM zu installieren:

```
sudo yahm-lxc install
sudo yahm-network -w create_bridge
sudo yahm-network attach_bridge
```

Anschließend kann mit **sudo yahm-ctl start** das Kontainer gestartet werden