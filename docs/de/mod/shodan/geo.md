---
url: /de/mod/shodan/geo.md
---
# x shodan geo

Pings oder DNS-Anfragen von Cloud-Servern in verschiedenen geografischen Regionen senden.

## Beispiele

Ping-Abfragen an die Zielhosts 8.8.8.8 von mehreren geografischen Standorten aus

```sh
x shodan geo ping 8.8.8.8
```

Ping-Abfragen an die Zielhosts 8.8.8.8 von mehreren geografischen Standorten aus

```sh
x shodan geo geoping 8.8.8.8
```

DNS-Abfragen an den Zielhost google.com von mehreren geografischen Standorten aus

```sh
x shodan geo dns google.com
```

DNS-Abfragen an den Zielhost google.com in der Cloud

```sh
x shodan geo dns1 google.com
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan geo ping](#x-shodan-geo-ping) | Ping-Zielhost von mehreren geografischen Standorten aus (Diese API funktioniert vermutlich nicht) |
| [x shodan geo geoping](#x-shodan-geo-geoping) | Ping-Zielhost von mehreren geografischen Standorten aus |
| [x shodan geo dns](#x-shodan-geo-dns) | DNS-Abfrage für den Zielhost in der Cloud ausführen |
| [x shodan geo dns1](#x-shodan-geo-dns1) | DNS-Abfrage für den Zielhost von mehreren geografischen Standorten ausführen |


### x shodan geo ping

Ping-Zielhost von mehreren geografischen Standorten aus (Diese API funktioniert vermutlich nicht)


- **Verwendung**:

```sh
x shodan geo ping <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | IP |


### x shodan geo geoping

Ping-Zielhost von mehreren geografischen Standorten aus


- **Verwendung**:

```sh
x shodan geo geoping <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | IP |


### x shodan geo dns

DNS-Abfrage für den Zielhost in der Cloud ausführen


- **Verwendung**:

```sh
x shodan geo dns <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | domain |


### x shodan geo dns1

DNS-Abfrage für den Zielhost von mehreren geografischen Standorten ausführen


- **Verwendung**:

```sh
x shodan geo dns1 <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | domain |
