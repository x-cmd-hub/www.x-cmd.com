---
url: /pl/mod/mac/vpn.md
---
# x mac vpn

Zarządzaj połączeniami VPN

## Przykłady

Wypisz wszystkie dostępne połączenia VPN

```sh
x mac vpn ls
```

Uruchom połączenie VPN o nazwie MyVPN

```sh
x mac vpn start MyVPN
```

Zatrzymaj połączenie VPN o nazwie MyVPN

```sh
x mac vpn stop MyVPN
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac vpn ls](#x-mac-vpn-ls) | Wypisz dostępne połączenia VPN |
| [x mac vpn status](#x-mac-vpn-status) | Sprawdź stan wskazanego połączenia VPN |
| [x mac vpn show](#x-mac-vpn-show) | Pokaż konfigurację wskazanego połączenia VPN |
| [x mac vpn start](#x-mac-vpn-start) | Uruchom wskazane połączenie VPN |
| [x mac vpn stop](#x-mac-vpn-stop) | Zatrzymaj wskazane połączenie VPN |


### x mac vpn ls

Wypisz dostępne połączenia VPN


- **Użycie**:

```sh
x mac vpn ls
```

### x mac vpn status

Sprawdź stan wskazanego połączenia VPN


- **Użycie**:

```sh
x mac vpn status <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa VPN |


### x mac vpn show

Pokaż konfigurację wskazanego połączenia VPN


- **Użycie**:

```sh
x mac vpn show <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa VPN |


### x mac vpn start

Uruchom wskazane połączenie VPN


- **Użycie**:

```sh
x mac vpn start <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa VPN |


### x mac vpn stop

Zatrzymaj wskazane połączenie VPN


- **Użycie**:

```sh
x mac vpn stop <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa VPN |
