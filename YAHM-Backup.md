Beschreibung folgt


```
YAHM Backup & Restore Script

Usage Example: 

./yahm-backup [FLAG] COMMAND
./yahm-backup -n mycccu backup_full

Flags:
-n          - LXC container name.
-f          - Force operation (no halt on errors).
-v          - Verbose output 
-d          - Backup/Restore file

Commands:
full_backup   - Create a full backup from the LXC container
full_restore  - Restore full backup from the LXC container
data_backup   - Backup CCU2 data/configuration
data_restore  - Restore CCU2 data/configuration
```