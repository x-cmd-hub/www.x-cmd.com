---
url: /pl/mod/shodan/scan.md
---
# x shodan scan

Zarządzanie skanowaniem

## Przykłady

Pobierz listę wszystkich utworzonych skanów z interaktywnym interfejsem

```sh
x shodan scan ls
```

Pobierz listę wszystkich utworzonych skanów w tabeli terminala

```sh
x shodan scan ll
```

Pobierz informacje o skanie na podstawie podanego identyfikatora.

```sh
x shodan scan info <scan ID>
```

Wypisz wszystkie porty, które Shodan skanuje w Internecie

```sh
x shodan scan port
```

Wypisz wszystkie protokoły używalne podczas skanowania internetu na żądanie za pośrednictwem Shodan

```sh
x shodan scan protocol
```

Pobierz informacje o portach dla adresów IP 8.8.8.8 i 1.1.1.1 na portach 53/dns-udp i 443/https

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Przeskanuj internet dla portu 443 i protokołu https za pomocą Shodan

```sh
x shodan scan add --protocol https --port 443
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan scan ls](#x-shodan-scan-ls) | Pobierz listę wszystkich utworzonych skanów z interaktywnym interfejsem |
| [x shodan scan ll](#x-shodan-scan-ll) | Pobierz listę wszystkich utworzonych skanów w tabeli terminala |
| [x shodan scan port](#x-shodan-scan-port) | Wypisz wszystkie porty, które Shodan skanuje w Internecie |
| [x shodan scan protocol](#x-shodan-scan-protocol) | Wypisz wszystkie protokoły używalne podczas skanowania internetu na żądanie za pośrednictwem Shodan |
| [x shodan scan info](#x-shodan-scan-info) | Pobierz informacje o skanie na podstawie podanego identyfikatora. |
| [x shodan scan create](#x-shodan-scan-create) | Poproś Shodan o przeskanowanie adresu IP lub bloku sieci |
| [x shodan scan add](#x-shodan-scan-add) | Przeskanuj internet w poszukiwaniu określonego portu i protokołu za pomocą Shodan |


### x shodan scan ls

Pobierz listę wszystkich utworzonych skanów z interaktywnym interfejsem


- **Użycie**:

```sh
x shodan scan ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyświetl surowe dane w formacie JSON |
| `--csv` | Wyświetl surowe dane w formacie CSV |
| `--app` | Wyświetl dane z interaktywnym interfejsem |


### x shodan scan ll

Pobierz listę wszystkich utworzonych skanów w tabeli terminala


- **Użycie**:

```sh
x shodan scan ll
```

### x shodan scan port

Wypisz wszystkie porty, które Shodan skanuje w Internecie


- **Użycie**:

```sh
x shodan scan port
```

### x shodan scan protocol

Wypisz wszystkie protokoły używalne podczas skanowania internetu na żądanie za pośrednictwem Shodan


- **Użycie**:

```sh
x shodan scan protocol
```

### x shodan scan info

Pobierz informacje o skanie na podstawie podanego identyfikatora.


- **Użycie**:

```sh
x shodan scan info
```

### x shodan scan create

Poproś Shodan o przeskanowanie adresu IP lub bloku sieci


- **Użycie**:

```sh
x shodan scan create <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | Podaj adres IP |


### x shodan scan add

Przeskanuj internet w poszukiwaniu określonego portu i protokołu za pomocą Shodan


- **Użycie**:

```sh
x shodan scan add [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--protocol` |  | Nazwa protokołu, który ma być użyty do odpytywania portu |
| `--port` |  | Port, dla którego Shodan ma przeskanować internet. |
