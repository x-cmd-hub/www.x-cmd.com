---
url: /pl/mod/mac/ntp.md
---
# x mac ntp

Zarządzaj ustawieniami Network Time Protocol (NTP)

## Przykłady

Pokaż bieżący stan NTP

```sh
x mac ntp status
```

Włącz synchronizację czasu sieciowego, aby system automatycznie synchronizował czas

```sh
x mac ntp enable
```

Ustaw serwer NTP na time.asia.apple.com

```sh
x mac ntp set time.asia.apple.com
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac ntp status](#x-mac-ntp-status) | Pokaż bieżący stan NTP, w tym czy jest włączony i jaki serwer czasu jest skonfigurowany |
| [x mac ntp enable](#x-mac-ntp-enable) | Włącz synchronizację czasu sieciowego, aby system automatycznie synchronizował czas |
| [x mac ntp disable](#x-mac-ntp-disable) | Wyłącz synchronizację czasu sieciowego i zatrzymaj automatyczne aktualizacje czasu |
| [x mac ntp set](#x-mac-ntp-set) | Ustaw adres serwera NTP |


### x mac ntp status

Pokaż bieżący stan NTP, w tym czy jest włączony i jaki serwer czasu jest skonfigurowany


- **Użycie**:

```sh
x mac ntp status
```

### x mac ntp enable

Włącz synchronizację czasu sieciowego, aby system automatycznie synchronizował czas


- **Użycie**:

```sh
x mac ntp enable
```

### x mac ntp disable

Wyłącz synchronizację czasu sieciowego i zatrzymaj automatyczne aktualizacje czasu


- **Użycie**:

```sh
x mac ntp disable
```

### x mac ntp set

Ustaw adres serwera NTP


- **Użycie**:

```sh
x mac ntp set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | adres serwera NTP |
