### basics
```sh
modprobe <driver module>; ifconfig wlan0; iwlist;
iwconfig wlan0 essid <whatever> key <whatever>
dhclient wlan0
```

### wpa_supplicant
* `butch install wpa_supplicant`
* add your profiles to `/etc/wpa_supplicant.conf`

#### lightweight auto-connect
`wpa_supplicant` ships almost everything to automatically connect to the first available hotspot and get a static IP or do DHCP. You just need to glue it together with the following scripts.
* add this line to your `/etc/wpa_supplicant.conf`:
```
ctrl_interface=/run/wpa_supplicant
```

* Create `/local/bin/wpa_cli_action.sh`:
```shell
#!/bin/sh
if [ "$2" == "CONNECTED" ]; then
    dhclient "$1"
    # cp /etc/resolv.conf /mnt/some-chroot/etc/resolv.conf
    # ESSID=$(iwconfig wlan0 | grep 'ESSID:' | cut -d '"' -f 2)
    # ... (add your hacks here, eg. static IPs depending on the network etc.)
fi
```

* Create `/local/bin/wifi-auto.sh`:
```shell
#!/bin/sh
wpa_supplicant -B -Dwext -iwlan0 -c /etc/wpa_supplicant.conf
wpa_cli -B -p/run/wpa_supplicant -a /local/bin/wpa_cli_action.sh
```
* `chmod +x /local/bin/wpa_cli_action.sh /local/bin/wifi-auto.sh`
* execute `wifi-auto.sh` and check if DHCP works
* add `/local/bin/wifi-auto.sh` to your `/etc/rc.local`, somewhere after the line that puts your link up (eg. `ip link set wlan0 up` - test this first!)