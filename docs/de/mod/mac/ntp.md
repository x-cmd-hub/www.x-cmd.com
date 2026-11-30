---
url: /de/mod/mac/ntp.md
---
# x mac ntp

Einstellungen des Network Time Protocol (NTP) verwalten

## Beispiele

Aktuellen NTP-Status anzeigen

```sh
x mac ntp status
```

Netzwerkzeit-Synchronisierung aktivieren, damit das System die Zeit automatisch synchronisiert

```sh
x mac ntp enable
```

NTP-Server auf time.asia.apple.com setzen

```sh
x mac ntp set time.asia.apple.com
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac ntp status](#x-mac-ntp-status) | Aktuellen NTP-Status anzeigen, einschließlich, ob er aktiviert ist und welcher Zeitserver konfiguriert ist |
| [x mac ntp enable](#x-mac-ntp-enable) | Netzwerkzeit-Synchronisierung aktivieren, damit das System die Zeit automatisch synchronisiert |
| [x mac ntp disable](#x-mac-ntp-disable) | Netzwerkzeit-Synchronisierung deaktivieren und automatische Zeitaktualisierungen stoppen |
| [x mac ntp set](#x-mac-ntp-set) | NTP-Serveradresse festlegen |


### x mac ntp status

Aktuellen NTP-Status anzeigen, einschließlich, ob er aktiviert ist und welcher Zeitserver konfiguriert ist


- **Verwendung**:

```sh
x mac ntp status
```

### x mac ntp enable

Netzwerkzeit-Synchronisierung aktivieren, damit das System die Zeit automatisch synchronisiert


- **Verwendung**:

```sh
x mac ntp enable
```

### x mac ntp disable

Netzwerkzeit-Synchronisierung deaktivieren und automatische Zeitaktualisierungen stoppen


- **Verwendung**:

```sh
x mac ntp disable
```

### x mac ntp set

NTP-Serveradresse festlegen


- **Verwendung**:

```sh
x mac ntp set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | NTP-Serveradresse |
