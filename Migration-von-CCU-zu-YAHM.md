# Migration von CCU1/2 zu YAHM
Es besteht die Möglichkeit die CCU2 Daten zu YAHM zu migrieren, folgende Schritte sind hierfür notwendig.

1. Backup innerhalb der CCU2 anlegen
2. CCU2 runterfahen/abschalten
3. YAHM installieren und konfigurieren (entweder mit "quickinstall" oder "manuell")
4. Sofern gewünscht/vorhanden Raspberry Pi Funkmodul aktivieren: **sudo yahm-module -m hm-mod-rpi-pcb enable**
5. CCU2 Backup unter YAHM einspielen
6. Homematic-IP deaktivieren: **sudo yahm-module -f -m homematic-ip disable**
7. Sofern LAN Gateways verwendet werden,wird empfohlen unter **EINSTELLUNGEN - SYSTEMSTEUERUNG - LAN GATEWAY**  die Zuordnung der Geräte zu überprüfen

Anschließend sollte alle Geräte unter der Kontrolle von YAHM funktionieren. 

# Migration von LXCCU zu YAHM
**Die Migration von LXCCU zu YAHM setzt voraus, dass LXCCU und YAHM auf dem selben System laufen. Sofern die Anwendungen auf unterschiedlichen Systemen laufen, bitte befolgen Sie die Schritte der Migration von CCU2->YAHM.**


1. Erstellen Sie Backup innerhalb der LXCCU (CCU2 GUI)
2. Fahren Sie LXCCU runter **lxc-stop -n lxccu** und stellen Sie sicher dass diese nicht automatisch gestartet wird. (alternativ entfernen Sie /var/lib/lxc/lxccu Verzeichnis)
3. Debian auf Jessie aktualisieren (apt-get update && apt-get dist-upgrade)
4. Bitte wählen Sie **manuelle/angepasste** Installation von YAHM
5. Installieren ausschließlich LXC Kontainer mit **sudo yahm-lxc install**
6. Fügen Sie die LXCCU Bridge bei YAHM hinzu **sudo yahm-network -b lxccubr0 attach_bridge**
7. Bitte befolgen Sie die oben genannten Schritte ab dem Schritt: **4.** der CCU2->YAHM Migration

Anschließend sollte alle Geräte unter der Kontrolle von YAHM funktionieren. 

# Migration von RaspberryMatic zu YAHM
Sofern Sie das gleiche Funkmodul zuvor unter RaspberryMatic verwendet haben, ist es **zwingend **erforderlich die Homematic-IP Unterstützung zu aktivieren.