# MyIPConfig
## Create the script anywhere and later move it to the proper directory.

```
nano myipconfig
```

NOTE: In Linux, the .sh extension is not required.

and paste the code:

```bash
#!/bin/bash

echo "Ubuntu IP Configuration"
echo "-------------------------"

for iface in $(ip -o link show | awk -F': ' '{print $2}'); do
    # Now includes the loopback interface too
    echo ""
    echo "$iface:"

    ip_addr=$(ip -4 addr show "$iface" | grep -oP '(?<=inet\s)\d+(\.\d+){3}')
    prefix=$(ip -4 addr show "$iface" | grep -oP '(?<=inet\s)\d+(\.\d+){3}/\d+' | cut -d/ -f2)
    mac=$(cat /sys/class/net/$iface/address 2>/dev/null)
    gateway=$(ip route | grep default | grep "$iface" | awk '{print $3}')

    echo "   IPv4 Address . . . . . . . . . . : ${ip_addr:-N/A}"
    echo "   Subnet Prefix Length . . . . . . : ${prefix:-N/A}"
    echo "   Default Gateway . . . . . . . .  : ${gateway:-N/A}"
    echo "   Physical Address . . . . . . . . : ${mac:-N/A}"
done
```

## make the script executable

```
chmod +x myipconfig
```

## To make it possible to use your own command from anywhere, we should put it into a directory where Linux searches for commands:

### To show all directories included in $PATH:

```
echo $PATH | tr ':' '\n'
```

But we can also create a new directory and then add it to $PATH in the system.

### For personal commands (recommended):

```
mkdir -p ~/.local/bin
```

### So, copy the script to this directory:

```
cp myipconfig ~/.local/bin/
```

### Check if the script was copied:

```
ls ~/.local/bin/
```

### If ~/.local/bin is not in $PATH, then add this to ~/.bashrc

```
export PATH="$HOME/.local/bin:$PATH"
```

and you can check if the path ~/.local/bin/ is added to $PATH:

```
echo $PATH | tr ':' '\n'
```

### The last thing is to reload ~/.bashrc

```
source ~/.bashrc
```

and test if the script is working anywhere:

```
myipconfig
```

## Example Output

```
Ubuntu IP Configuration
-------------------------

lo:
   IPv4 Address . . . . . . . . . . : 127.0.0.1
   Subnet Prefix Length . . . . . . : 8
   Default Gateway . . . . . . . .  : N/A
   Physical Address . . . . . . . . : 00:00:00:00:00:00

eth0:
   IPv4 Address . . . . . . . . . . : 192.168.1.100
   Subnet Prefix Length . . . . . . : 24
   Default Gateway . . . . . . . .  : 192.168.1.1
   Physical Address . . . . . . . . : aa:bb:cc:dd:ee:ff

wlan0:
   IPv4 Address . . . . . . . . . . : 10.0.0.50
   Subnet Prefix Length . . . . . . : 24
   Default Gateway . . . . . . . .  : 10.0.0.1
   Physical Address . . . . . . . . : 11:22:33:44:55:66
```