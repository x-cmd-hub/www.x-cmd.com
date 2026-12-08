---
url: /pl/mod/shodan/geo.md
---
# x shodan geo

Wysyłanie pingów lub zapytań DNS z serwerów chmurowych w różnych regionach geograficznych.

## Przykłady

Zapytania ping do hostów docelowych 8.8.8.8 z wielu lokalizacji geograficznych

```sh
x shodan geo ping 8.8.8.8
```

Zapytania ping do hostów docelowych 8.8.8.8 z wielu lokalizacji geograficznych

```sh
x shodan geo geoping 8.8.8.8
```

Zapytania DNS do hosta docelowego google.com z wielu lokalizacji geograficznych

```sh
x shodan geo dns google.com
```

Zapytania DNS do hosta docelowego google.com w chmurze

```sh
x shodan geo dns1 google.com
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan geo ping](#x-shodan-geo-ping) | Ping hosta docelowego z wielu lokalizacji geograficznych (to API prawdopodobnie nie działa) |
| [x shodan geo geoping](#x-shodan-geo-geoping) | Ping hosta docelowego z wielu lokalizacji geograficznych |
| [x shodan geo dns](#x-shodan-geo-dns) | Uruchom zapytanie DNS dla hosta docelowego w chmurze |
| [x shodan geo dns1](#x-shodan-geo-dns1) | Uruchom zapytanie DNS dla hosta docelowego z wielu lokalizacji geograficznych |


### x shodan geo ping

Ping hosta docelowego z wielu lokalizacji geograficznych (to API prawdopodobnie nie działa)


- **Użycie**:

```sh
x shodan geo ping <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | IP |


### x shodan geo geoping

Ping hosta docelowego z wielu lokalizacji geograficznych


- **Użycie**:

```sh
x shodan geo geoping <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | IP |


### x shodan geo dns

Uruchom zapytanie DNS dla hosta docelowego w chmurze


- **Użycie**:

```sh
x shodan geo dns <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | domena |


### x shodan geo dns1

Uruchom zapytanie DNS dla hosta docelowego z wielu lokalizacji geograficznych


- **Użycie**:

```sh
x shodan geo dns1 <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | domena |
