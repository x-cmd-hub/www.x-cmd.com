---
url: /de/mod/ip.md
---
# x ip

x ip wird verwendet, um IP-Adressinformationen abzufragen, einschließlich der lokalen IP-Adresse und des Geostandsorts einer angegebenen IP-Adresse

## Beispiele

Alle IP-Adressen dieses Rechners auflisten

```sh
x ip
```

Geolokalisierung der aktuellen IP-Adresse ermitteln

```sh
x ip geolite
```

Geolokalisierung der IP-Adresse 8.8.8.8 ermitteln

```sh
x ip geolite 8.8.8.8
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ip geolite](/de/mod/ip/geolite.md) | Geolokalisierung einer IP-Adresse über die Website ipinfo.io ermitteln |
| [x ip ls](/de/mod/ip/ls.md) | Alle IP-Adressen dieses Rechners auflisten |
| [x ip info](/de/mod/ip/info.md) | Anzeige der Klassifizierungsattribute der IP-Adresse. |
| [x ip c](/de/mod/ip/c.md) | Anzeige der Informationen mit ifconfig(linux), ipconfig(windows). |
| [x ip a](/de/mod/ip/a.md) | Anzeige der Informationen mit 'ip addr' |
| [x ip cidr](/de/mod/ip/cidr.md) | Informationen zu CIDR anzeigen |
| [x ip iter](/de/mod/ip/iter.md) | Alle IPs im Subnetz durchlaufen |
| [x ip map](/de/mod/ip/map.md) | IP-Adressen mittels ICMP-Ping und tcping (Standard für Port 22, 80) ermitteln |
| [x ip tps](/de/mod/ip/tps.md) | Ports mittels paralleler TCP-Anfragen ermitteln |
