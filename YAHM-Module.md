Beschreibung folgt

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