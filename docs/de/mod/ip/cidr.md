---
url: /de/mod/ip/cidr.md
---
# x ip cidr

Informationen zu CIDR anzeigen

## Beispiele

Die klassenbezogenen Informationen und CIDR-Informationen für das Netzwerk 192.168.1.0/24 anzeigen.

```sh
x ip cidr 192.168.1.0/24
```

Die klassenbezogenen Informationen und CIDR-Informationen für das Netzwerk 192.168.1.0/24 anzeigen.

```sh
x ip 192.168.1.0/24
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ip cidr ls](#x-ip-cidr-ls) | Veranschaulichung der Verwendung der in RFC 3330 definierten Adressblöcke |
| [x ip cidr info](#x-ip-cidr-info) | Anzeige der Klassifizierungsattribute der IP-Adresse zusammen mit ihrer Subnetzadresse und der Anzahl der IPs in diesem Subnetz. |


### x ip cidr ls

Veranschaulichung der Verwendung der in RFC 3330 definierten Adressblöcke


- **Beispiele**:

Die in RFC 3330 definierten Adressblöcke und ihre Zwecke wurden in einer interaktiven Tabellenanwendung angezeigt.

```sh
x ip cidr ls
```

Die in RFC 3330 definierten Adressblöcke und ihre Verwendung werden in eine Pipe eingespeist (automatische Ausgabe im TSV-Format), dann werden mit awk die Spalten 1 und 3 ausgegeben.

```sh
x ip cidr ls | awk -F '\t' '{ print $1, $3 }'
```

Die in RFC 3330 definierten Adressblöcke und ihre Zwecke wurden im CSV-Format angezeigt.

```sh
x ip cidr ls --csv
```

- **Verwendung**:

```sh
x ip cidr ls
```

### x ip cidr info

Anzeige der Klassifizierungsattribute der IP-Adresse zusammen mit ihrer Subnetzadresse und der Anzahl der IPs in diesem Subnetz.


- **Verwendung**:

```sh
x ip cidr info
```