Dieses Modul basiert auf der Arbeit von [wuffzack](http://homematic-forum.de/forum/viewtopic.php?f=18&t=27705) aus dem [Homematic-Forum](http://homematic-forum.de). Es verwandelt das [HM-MOD-RPI-PCB Raspberry Funkmodul](http://www.elv.de/homematic-funkmodul-fuer-raspberry-pi-bausatz.html) in einen HM LAN Gateway ([HM-LGW-O-TW-W-EU](http://www.elv.de/homematic-funk-lan-gateway.html)) 

Die Installation entspricht weitgehend dem [HM-MOD-RPI-PCB](https://github.com/leonsio/YAHM/wiki/YAHM-Module:-HM-MOD-RPI-PCB) Moduls. Es werden die selben Schritte zur Deaktivierung der seriellen Konsole, sowie dem Abschalten von Bluetooth bei Raspberry Pi 3 durchgeführt.

Abweichend von dem Funkmodul wird ein anderer Start/Stop Skript benötigt, welches die Software auf dem Host startet.

### Start/Stop Skript
```bash
#!/bin/sh
### BEGIN INIT INFO
# Provides:       hm-fake-lan-gw yahm
# Required-Start: udev mountkernfs $remote_fs
# Required-Stop:  
# Default-Start: S
# Default-Stop: 0 1 6
# Short-Description: Start Fake HM-LAN-GW Service
# Description: http://homematic-forum.de/forum/viewtopic.php?f=18&t=27705
### END INIT INFO

. /lib/lsb/init-functions

case "$1" in
  start)
    log_daemon_msg "Starting HM-LAN-GW Service"
    printf "Starting HM-LAN-GW Service"
    cd /opt/YAHM/share/tools/hmgw
    /opt/YAHM/share/tools/hmgw/hmlangw -n auto  > /var/log/hmlangw.log 2>&1 &
    log_end_msg 0
    ;;
  stop)
    log_daemon_msg "Stopping HM-LAN-GW Service"
    printf "Stopping HM-LAN-GW Service"
    killall -w hmlangw 
    ;;
  *)
    echo "Usage: $0 start|stop" >&2
    exit 3
    ;;
esac
```

### Seriennummer des Funkmoduls
Die Seriennummer befindet sich nach dem ersten Start in _**/opt/YAHM/share/tools/hmgw/serialnumber.txt**_.

### Einrichtung LAN Gateway in CCU2
Die Einrichtung des Fake Lang Gateways erfolgt analog zum original Homematic Lan Gateway, jedoch ohne Eingabe eines Sicherheitsschlüssel bzw. Zugriffscode.