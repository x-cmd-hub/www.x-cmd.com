---
url: /de/mod/mac/name.md
---
# x mac name

Gerätenamen verwalten

## Beispiele

Aktuelle Namensinformationen des macOS-Geräts abrufen

```sh
x mac name get
```

Gerätenamen auf "MyMac" festlegen

```sh
x mac name set MyMac
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac name get](#x-mac-name-get) | Aktuelle Hostnamen-Informationen abrufen, einschließlich Computername, Hostname und lokaler Hostname |
| [x mac name set](#x-mac-name-set) | Namen des macOS-Geräts festlegen, angewendet auf Computername, Hostname, lokalen Hostname und NetBIOS-Name |


### x mac name get

Aktuelle Hostnamen-Informationen abrufen, einschließlich Computername, Hostname und lokaler Hostname


- **Verwendung**:

```sh
x mac name get
```

### x mac name set

Namen des macOS-Geräts festlegen, angewendet auf Computername, Hostname, lokalen Hostname und NetBIOS-Name


- **Verwendung**:

```sh
x mac name set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der festzulegende neue Name |
