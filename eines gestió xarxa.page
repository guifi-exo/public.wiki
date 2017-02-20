# Bàsiques

xarxa 

- ping [CLI] - comprova disponibilitat i latència punt a punt

- mtr [CLI] - comprova disponibilitat i latència de tot el camí

- ssh [CLI] - accés remot

- nmap [CLI] - comprova estat dels ports a l'objectiu

# Monitors

- cacti [WebGUI]

- nagios [WebGUI]

# Configuradors

- ansible [CLI] i semaphore [WebGUI]

# Misc - Scripts

## Llorenç, canvi de canal de la xarxa

```bash
#!/bin/sh

dir="/etc/config"
from="124"
to="132"

for f in "wireless" "qmp"
do
    f="$dir/$f"
    if [ ! -f "$f" ] ; then
	echo "$f?"
	exit 1
    fi
    echo "canviant $f"
    mv $f ${f}.back
    cat ${f}.back | sed "s/\(channel  *.\)$from/\1$to/" > $f
    echo "Fitxers: $f, ${f}.back"
done

```
