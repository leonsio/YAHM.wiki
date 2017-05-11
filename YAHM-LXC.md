Das Skript **yahm-lxc** wird verwendet um die CCU2 Firmware in einem LXC Container unter einem Debian/Raspbian Jessie ausführen zu können.

```
YAHM LXC management script

Usage Example: 

./yahm-lxc [FLAG] COMMAND
./yahm-lxc  -n mycccu install

Flags:
-n        - LXC container name.
-f        - Force operation (no halt on errors).
-v        - Verbose output 
-d        - Path to custom CCU2 firmware file
-b	  - Build number (=version) of the CCU2-FW

Commands:
install     - Create new lxc instance with actual ccu2 image.
update      - Updates lxc instance to the actual version.
remove      - Removes lxc instance.
```

Folgende Funktionen stehen zur Verfügung:

# **install**

Möglichen Parameter:<br>
**yahm-lxc** &nbsp; -b &nbsp; VERSION &nbsp; -n &nbsp; KONTAINER_NAME &nbsp; -f &nbsp; -v &nbsp; -d &nbsp; /PFAD/ZU/FIRMWARE &nbsp; **install**

Es wird eine aktuelle Firmware der CCU2 von der Homematic Webseite runtergeladen und in das _**/var/lib/lxc/{NAME}**_ Verzeichnis installiert.

Sofern gewünscht kann auch eine ältere Firmware durch die Angabe der Version mit dem **-b** Flag ausgewählt werden. Die Auswahl möglicher Versionen befindet sich [hier](https://github.com/leonsio/CCU2-FW) und kann durch die Nennung der Versionsnummer (z.B. 2.17.16) bestimmt werden.

Ebenfalls besteht die Möglichkeit mit dem Flag **-d** eine lokale Datei anzugeben, sofern ein Download aus dem Internet nicht möglich ist. Bei einer lokalen Datei ist es zwingend notwendig die Versionsnummer mit **-b** anzugeben, damit ein passender Patch für die Version ausgewählt wird. 

Eine CCU2 Firmware ist ein TAR Archiv, welches das Dateisystem der CCU2 in Form eines UBI Images beinhaltet ([[UBI Dateisystem | http://www.linux-mtd.infradead.org/doc/ubi.html ]]). Das Image wird mit Hilfe des Tools [ubi_reader] (https://github.com/jrspruitt/ubi_reader/tree/v1_ui) extrahiert und in das jeweils notwendige Verzeichnis verschoben.
Anschließend muss die Datei entsprechend angepasst werden, damit diese in einem LXC Container lauffähig ist, es wird unter anderem die Unterstützung des Dateisystems in Form einer "internet" SD-Karte simuliert und Backup&Restore Funktionalität deaktiviert, da diese von YAHM übernommen wird.

Die Konfiguration des LXC Containers befindet sich in der Datei _**/var/lib/lxc/{NAME}/config**_, das Dateisystem der CCU2 ist unter _**/var/lib/lxc/{NAME}/root**_ zu finden.

# **update**

Möglichen Parameter:<br>
**yahm-lxc** &nbsp; -n &nbsp; KONTAINER_NAME &nbsp; -f &nbsp; -v &nbsp; -d &nbsp; /PFAD/ZU/FIRMWARE &nbsp; **update**

Es besteht die Möglichkeit mit Hilfe von YAHM ein Update auf die jeweils aktuelle Version der CCU2 durchzuführen.
Im Zuge des Update wird ein Backup der aktuellen Konfiguration (LXC und der CCU2 Daten) vorgenommen. Die vorhandene LXC Instanz wird gelöscht und anschließend eine aktuelle Version der CCU2 installiert (siehe **install**). Nach einer erfolgreichen Installation wird ein Restore Skript ausgeführt, welches die zuvor gesicherten Daten wiederherstellt.

# **remove**

Möglichen Parameter:<br>
**yahm-lxc** &nbsp; -n &nbsp; KONTAINER_NAME &nbsp; -f &nbsp; -v &nbsp; **remove**

Diese Funktion entfernt das LXC Container restlos von dem Dateisystem, ein Backup wird _**NICHT**_ vorgenommen