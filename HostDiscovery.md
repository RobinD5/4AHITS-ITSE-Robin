------
# Host Discovery
## Arbeitsbericht ITSE-Labor
## 4AHITS Robin Dicker 30.11.2026
------


# Übung (host discovery)

Beide VMs zu Bridged mode setzen:

![Bridged](hostdiscovery.png)
<br>

------

## pings 2.1

- kali ip: 192.168.1.51
- meta ip: 192.168.1.52
<br>
ping -c (Anzahl der Pings)

ping -i (wie viele Sekunden bis zu nächsten Ping)

![ping](hostdiscovery2.png)
<br>

### Cheatsheet

- -c Anzahl der Ping-Pakete festlegen

- -i Zeitintervall zwischen Paketen festlegen

- -s Größe der Datenpakete festlegen

- -W Zeitlimit für eine Antwort festlegen

- -4 IPv4 verwenden

- -6 IPv6 verwenden

- -t TTL (Time To Live) festlegen


Welches Protokol benutzt ping?

Ping benutzt das ICMP-Protokoll (Internet Control Message Protocol) – beziehungsweise ICMPv6 bei IPv6 und als Nachrichtentyp eine Echo Request (Anfrage) und Echo Reply (Antwort).

------

## ping skript 2.2

```bash
#!/bin/bash

for i in {1..254}
do
    if ping -c 1 -W 1 192.168.1.$i >/dev/null 2>&1; then
        echo "192.168.1.$i ist erreichbar"
    fi
done
```

![pingskript](hostdiscovery3.png)

-----

##  ping skript Erweiterungen 2.3 

```bash
#!/bin/bash

time {
    for i in {1..254}
    do
        (
            if ping -c 1 -W 1 192.168.1.$i > /dev/null 2>&1; then
                echo "Host aktiv: 192.168.1.$i"
            fi
        ) &
    done

    wait
}
```

![pingskripterw](hostdiscovery4.png)

-----

## host discovery 2.4

Grundlegende Anwendungen nmap

- Nmap (Network Mapper) ist ein Opensource Programm zur schnellen Untersuchung von Netzwerken. Es wird verwendet, um aktive Geräte in einem Netzwerk zu finden und Informationen über diese Geräte zu sammeln. Bei Host Discovery sucht Nmap nach allen erreichbaren Geräten innerhalb eines bestimmten IP-Adressbereichs.

Ermittle alle aktiven Hosts im Subnetz

![nmaptest](hostdiscovery5.png)

Nmap liefert dass 4 aktive Hosts gefunden wurden und deren MAC-Adressen sowie Hersteller und wie lange der scan dauerte
Nmap kennt den Hersteller anhand der MAC-Adresse weil die ersten 3 Bytes von der MAC-Adresse dienen als Herstellerkennung.

-----
### Quellen

[Linux man page - ping](https://linux.die.net/man/8/ping) <br>
[Linux Thread zu pingchecks](https://www.linuxquestions.org/questions/linux-newbie-8/check-if-ping-is-successful-4175605959/#google_vignette) <br>
[nmap homepage](https://nmap.org/book/nse.html) <br>
[nmap linux man page](https://linux.die.net/man/1/nmap) <br>
KI für Recherche zu Befehlen wie: time , &
