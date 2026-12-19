# Configuration relevée
- Interfaces : WAN 172.20.10.3, LAN 10.1.1.1/24, OPT1 192.168.30.1/24
- Règles WAN : aucune
- Règles LAN : Anti-Lockout, Default allow LAN to any (IPv4 et IPv6)
- Règles OPT1 : Allow DMZ outbound, Allow DMZ to Internet, Allow ICMP from DMZ
- NAT : Port Forward vide, 1:1 vide, Outbound en mode automatique
- Snort : GPLv2 Community + Emerging Threats Open, mise à jour quotidienne
- Snort sur LAN (em1) et OPT1, mode IPS Legacy, blocage sur la source
- Logs : rotation 512000 octets, 7 fichiers, syslog distant désactivé