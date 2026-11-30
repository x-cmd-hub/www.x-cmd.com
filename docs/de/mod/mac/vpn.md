---
url: /de/mod/mac/vpn.md
---
# x mac vpn

VPN-Verbindungen verwalten

## Beispiele

Alle verfügbaren VPN-Verbindungen auflisten

```sh
x mac vpn ls
```

Die VPN-Verbindung MyVPN starten

```sh
x mac vpn start MyVPN
```

Die VPN-Verbindung MyVPN beenden

```sh
x mac vpn stop MyVPN
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac vpn ls](#x-mac-vpn-ls) | Verfügbare VPN-Verbindungen auflisten |
| [x mac vpn status](#x-mac-vpn-status) | Status einer angegebenen VPN-Verbindung prüfen |
| [x mac vpn show](#x-mac-vpn-show) | Konfiguration einer angegebenen VPN-Verbindung anzeigen |
| [x mac vpn start](#x-mac-vpn-start) | Eine angegebene VPN-Verbindung starten |
| [x mac vpn stop](#x-mac-vpn-stop) | Eine angegebene VPN-Verbindung beenden |


### x mac vpn ls

Verfügbare VPN-Verbindungen auflisten


- **Verwendung**:

```sh
x mac vpn ls
```

### x mac vpn status

Status einer angegebenen VPN-Verbindung prüfen


- **Verwendung**:

```sh
x mac vpn status <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | VPN-Name |


### x mac vpn show

Konfiguration einer angegebenen VPN-Verbindung anzeigen


- **Verwendung**:

```sh
x mac vpn show <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | VPN-Name |


### x mac vpn start

Eine angegebene VPN-Verbindung starten


- **Verwendung**:

```sh
x mac vpn start <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | VPN-Name |


### x mac vpn stop

Eine angegebene VPN-Verbindung beenden


- **Verwendung**:

```sh
x mac vpn stop <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | VPN-Name |
