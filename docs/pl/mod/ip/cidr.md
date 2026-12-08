---
url: /pl/mod/ip/cidr.md
---
# x ip cidr

Wyświetlanie informacji związanych z CIDR

## Przykłady

Wyświetla informacje o klasie i CIDR dla sieci 192.168.1.0/24.

```sh
x ip cidr 192.168.1.0/24
```

Wyświetla informacje o klasie i CIDR dla sieci 192.168.1.0/24.

```sh
x ip 192.168.1.0/24
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ip cidr ls](#x-ip-cidr-ls) | Ilustruje użycie bloków adresów zdefiniowanych w RFC 3330 |
| [x ip cidr info](#x-ip-cidr-info) | Wyświetla atrybuty klasyfikacji adresu IP wraz z adresem podsieci i liczbą IP w tej podsieci. |


### x ip cidr ls

Ilustruje użycie bloków adresów zdefiniowanych w RFC 3330


- **Przykłady**:

Bloki adresów zdefiniowane w RFC 3330 i ich zastosowania zostały wyświetlone w interaktywnej aplikacji tabeli.

```sh
x ip cidr ls
```

Bloki adresów zdefiniowane w RFC 3330 i ich zastosowania trafiają do potoku (z automatycznym wyjściem w formacie TSV), następnie awk wypisuje kolumny 1 i 3.

```sh
x ip cidr ls | awk -F '\t' '{ print $1, $3 }'
```

Bloki adresów zdefiniowane w RFC 3330 i ich zastosowania zostały wyświetlone w formacie CSV.

```sh
x ip cidr ls --csv
```

- **Użycie**:

```sh
x ip cidr ls
```

### x ip cidr info

Wyświetla atrybuty klasyfikacji adresu IP wraz z adresem podsieci i liczbą IP w tej podsieci.


- **Użycie**:

```sh
x ip cidr info
```