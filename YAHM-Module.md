Diese Komponente verwaltet die verschiedene Module von YAHM. Mit der Eingabe eines Flags **-m** wird das jeweilige Modul angegeben, gefolgt von der gewünschten Operation (enable|disable)

Für jeden installierten Modul wird ein Eintrag unter _**/var/lib/lxc/{LXC Container Name}/.modules**_ angelegt, bzw. bei der Deinstallation entfernt.

```
YAHM modules management script

Usage Example: 

./yahm-module [FLAG] COMMAND
./yahm-module -n mycccu -m module_name enable

Flags:
-n          - LXC container name.
-f          - Force operation (no halt on errors).
-v          - Verbose output 
-m          - Module name

Commands:
enable      - Enable module
disable     - Disable module
available   - Show available modules
installed   - Show installed modules
```

## available
Möglichen Parameter:<br>
**yahm-module available**

Gibt eine Liste aller vorhandenen Module an, aktuell werden folgende Module mitgeliefert:

* [pivccu-driver](https://github.com/leonsio/YAHM/wiki/YAHM-Module:-PIVCCU-Driver) - Einrichtung des Raspi-Funkmoduls innerhalb des LXC Containers
* [hm-lan-fake-gw](https://github.com/leonsio/YAHM/wiki/YAHM-Module:-HM-FAKE-LAN-GW) - Einrichtung des Raspi-Funkmoduls als Homematic Lan Gateway
* [hm-mod-rpi-pcb](https://github.com/leonsio/YAHM/wiki/YAHM-Module:-HM-MOD-RPI-PCB) - Einrichtung des Raspi-Funkmoduls innerhalb des LXC Containers (deprecated)
* [homematic-ip](https://github.com/leonsio/YAHM/wiki/YAHM-Module:-Homematic-IP) - Unterstützung für Homematic-IP (deprecated)
* [meinhomematic](https://github.com/leonsio/YAHM/wiki/YAHM-Module:-MeinHomematic) - Unterstützung für VPN bei MeinHomematic Dienst

Die weiterführenden Informationen sind bei dem jeweiligen Modul zu finden.

Für die Entwicklung eigener Module wurde ein [Modul Template](https://github.com/leonsio/YAHM/wiki/YAHM-Module:-template) zur Verfügung gestellt:

## installed
Möglichen Parameter:<br>
**yahm-module installed**

Gibt eine Liste aller installierten Module an.

## enable
Möglichen Parameter:<br>
**yahm-module -m MODULNAME -f -v enable**

Installiert das jeweilige Modul, führt _module_install()_ in der Modul-Datei aus.
Wurde die Installation ohne Fehler abgeschloßen, wird im Ordner _**/var/lib/lxc/{LXC Container Name}/.modules**_  eine leere Datei mit dem Namen des Moduls angelegt

## disable
Möglichen Parameter:<br>
**yahm-module -m MODULNAME -f -v disable**

Deinstalliert das jeweilige Modul, führt _module_remove()_ in der Modul-Datei aus.
War die Deinstallation erfolgreich, wird aus dem Ordner _**/var/lib/lxc/{LXC Container Name}/.modules**_  die leere Datei mit dem Namen des Moduls entfernt