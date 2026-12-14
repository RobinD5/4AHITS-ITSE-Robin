------
# Host Discovery Teil 2
## Arbeitsbericht ITSE-Labor
## 4AHITS Robin Dicker 14.12.2026
## [Aufgabenstellung](https://www.franzmatejka.at/htl/doc/ITSI_4/itsi4-lab/01_pingscan.html)
------

## Übung 2.5 (Host Discovery mit ARP)

Auf Metasploitable ICMP Echo Requests ignorieren, durch folgende Konfiguration:

```bash
$ sudo sysctl -w net.ipv4.icmp_echo_ignore_all=1
```

![pingtest](2hostdiscovery.png)

```bash
sudo nmap -sn 192.168.1.0/24
```
![subnetscan](2hostdiscovery2.png)

Zeichne den Scan mit Wireshark auf. Welche Pakete verschickt nmap?

nmap verschickt arp Pakete (ARP Request & ARP Reply)
z.B.: Who has 192.168.1.254? Tell 192.168.1.52
      192.168.1.254 is at 1c:df:0f:ca:41:01

![wireshark](2hostdiscovery3.png)

Wiederhole den Scan ohne sudo und vergleiche die verschickten Pakete

Pakete sehen eigentlich gleich aus:

![wireshark](2hostdiscovery4.png)

Erkläre, warum nmap den Host trotz ignorierter Pings findet.

Weil der ignore Befehl nur ICMP(Ping Requests) ignoriert aber nmap benutzt ARP also antwortet Metasploitable trotzdem darauf.

<br>

------

## Übung 2.6 Alternativen


-----
### Quellen

[nmap homepage](https://nmap.org/book/nse.html) <br>
[nmap linux man page](https://linux.die.net/man/1/nmap) <br>
KI zur Recherche für Übung 2.6 Alternativen
