Es besteht die Möglichkeit die CCU2 Daten zu YAHM zu migrieren, folgende Schritte sind hierfür notwendig.

1. Backup innerhalb der CCU2 anlegen
2. CCU2 runterfahen/abschalten
3. YAHM installieren und konfigurieren (entweder mit init-Skript oder "manuell")
4. Sofern gewünscht/vorhanden Raspberry Pi Funkmodul aktivieren: **yahm-module -m hm-mod-rpi-pcb enable**
5. CCU2 Backup unter YAHM einspielen
6. Homematic-IP deaktivieren: **yahm-module -f -m homematic-ip disable**
7. Sofern LAN Gateways verwendet werden,wird empfohlen unter **EINSTELLUNGEN - SYSTEMSTEUERUNG - LAN GATEWAY**  die Zuordnung der Geräte zu überprüfen

Anschließend sollte alle Geräte unter der Kontrolle von YAHM funktionieren. 

Diese Anleitung/Reihenfolge ist analog auf LXCCU übertragbar