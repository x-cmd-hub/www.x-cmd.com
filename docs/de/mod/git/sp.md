---
url: /de/mod/git/sp.md
---
# x git sp

Vor allem zur Optimierung des Zugriffs auf Bitbucket, Codeberg, GitHub und GitLab in China, einschließlich der Einrichtung von Kurznamen und der Konfiguration von Proxys

## Beispiele

http-, https- und socks5-Proxys für github, gitlab, codeberg und bitbucket einrichten, Adresse localhost:9999；Dies ist das häufigste Szenario

```sh
x git sp setup localhost:9999

```

Konfigurationsstatus des aktuellen Dienstleisters anzeigen

```sh
x git sp status

```

Den Inhalt von setup löschen

```sh
x git sp cleanup
```

Kurznamen und Proxys über HTTP/SSH einrichten

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x git sp setup](#x-git-sp-setup) | Kurznamen der Dienstleister initialisieren und Proxy festlegen |
| [x git sp cleanup](#x-git-sp-cleanup) | Den Inhalt von setup löschen |
| [x git sp status](#x-git-sp-status) | Konfigurationsstatus des aktuellen Dienstleisters anzeigen |


### x git sp setup

Kurznamen der Dienstleister initialisieren und Proxy festlegen


- **Beispiele**:

http-, https- und socks5-Proxys für github, gitlab, codeberg und bitbucket einrichten, Adresse localhost:9999；Dies ist das häufigste Szenario

```sh
x git sp setup localhost:9999

```

Kurznamen und Proxys über HTTP/SSH einrichten

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

- **Verwendung**:

```sh
x git sp setup [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--http` |  | Proxy über das http-Protokoll einrichten |
| `--ssh` |  | Proxy über das SSH-Protokoll einrichten |
| `--proxy` |  | Proxy über die Protokolle http und SSH einrichten |


### x git sp cleanup

Den Inhalt von setup löschen


- **Verwendung**:

```sh
x git sp cleanup
```

### x git sp status

Konfigurationsstatus des aktuellen Dienstleisters anzeigen


- **Verwendung**:

```sh
x git sp status
```