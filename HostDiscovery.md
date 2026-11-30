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




### Quellen

[Linux man page - ping](https://linux.die.net/man/8/ping) <br>
