Ab dem Release der CCU2 Firmware Version 2.15.x wurde in der CCU2 die Unterstützung für Homematic-IP Produktlinie eingebaut. Hierfür waren erhebliche Änderungen an der Funkschnittstelle der CCU2 in Form eine [Dual-Stacks](https://raw.githubusercontent.com/eq-3/occu/master/KernelDrivers/Dual_Protocol_Linux_Drivers.pdf) notwendig.
Diese Änderungen wurden zum Einem in Form zusätzlicher Kernel Module implementiert, die mehrere weitere Geräte im DEVFS der CCU2 (mxs_auart_raw.0, eq3loop) anlegen. Zum Anderen wurde die Software, insbesondere die Unterstützung der virtuellen Gruppen für Homematic-IP angepasst (HMServer -> HMIPServer).

Für die Unterstützung von Homematic-IP müssen diese Kernel-Module auf dem Rapsbian neu kompiliert werden, was aktuell nur bedingt erfolgreich verläuft. (Siehe [issue #33 eq-3/occu](https://github.com/eq-3/occu/issues/33))

**Sobald diese Probleme behoben sind, wird die Unterstützung für Homematic-IP nachgereicht**

