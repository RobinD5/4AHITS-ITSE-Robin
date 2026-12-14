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

Wiederhole den Scan ohne sudo und vergleiche die verschickten Pakete:

Pakete sehen eigentlich gleich aus:

![wireshark](2hostdiscovery4.png)

Erkläre, warum nmap den Host trotz ignorierter Pings findet:

Weil der ignore Befehl nur ICMP(Ping Requests) ignoriert aber nmap benutzt ARP also antwortet Metasploitable trotzdem darauf.

<br>

------

## Übung 2.6 (Alternativen)

| **Tool** | **Was macht es?** | **Grundlage** |
|---|---|---|
| `arp-scan` | Findet Geräte im lokalen Netzwerk. | ARP |
| `netdiscover` | Erkennt aktive Netzwerkgeräte. | ARP |
| `fping` | Prüft mehrere Hosts gleichzeitig. | ICMP |
| `arping` | Prüft eine bestimmte IP-Adresse. | ARP |
| `ip neigh` | Zeigt bekannte Nachbargeräte an. | ARP-Tabelle |

### Unterschiede ARP & ICMP:

ARP:
Es wird verwendet, um zu einer IP-Adresse die zugehörige MAC-Adresse herauszufinden (ARP Request -> ARP Reply).
Wenn die befragte IP antwortet weiß der Host also, dass das Ziel im Netzwerk ist.

ICMP:
Wird z.B. für ping verwendet sendet eine Echo Request -> Echo Reply
Kann scheitern wenn der Rechner pings blockiert

-----

## Übung 2.7 (Firewall)

Es gibt mehrere Wege wie eine Firewall gegen DDoS Angriffe vorgeht.
- Rate Limiting (Druchsatzbegrenzung) eine Firewall erlaubt nur eine begrenzte ANzahl an ICMP-Paketen pro Sekunde
- Übergroße Pakete filtern damit Overflow oder Abstürze verhindert werden
- ICMP-Requests blockieren sodass das Gerät garnicht antworten muss wenn es die pings garnicht bekommt

-----
### Quellen

[nmap homepage](https://nmap.org/book/nse.html) <br>
[nmap linux man page](https://linux.die.net/man/1/nmap) <br>
[arp linux man page](https://man7.org/linux/man-pages/man8/arp.8.html) <br>
[icmp linux man page](https://man7.org/linux/man-pages/man7/icmp.7.html) <br>
[Cloudflare Firewall DDoS Abwehr](https://www.cloudflare.com/de-de/learning/ddos/ping-icmp-flood-ddos-attack/) <br>
KI zur Recherche für Übung 2.6 Alternativen (aber auch man pages benutzt)

