---
url: /de/mod/webtop/image.md
---
# x webtop image

Verwaltung des webtop-Images

## Beispiele

Alle lokalen webtop-Images auflisten

```sh
x webtop img ls
```

Das Ubuntu-KDE-Image für webtop abrufen

```sh
x webtop img pull ubuntu-kde
```

Das ubuntu-kde-Image für webtop löschen

```sh
x webtop img rm ubuntu-kde
```

Dieses Skript wird verwendet, um das ubuntu-kde-Image zu verfeinern. Das verfeinerte Image wird durch das Suffix "custom" gekennzeichnet.

```sh
x webtop img refit --script <shel script> ubuntu-kde custom
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x webtop image ls](#x-webtop-image-ls) | Die webtop-Images auflisten |
| [x webtop image pull](#x-webtop-image-pull) | webtop-Image abrufen |
| [x webtop image rm](#x-webtop-image-rm) | webtop-Image entfernen |
| [x webtop image refit](#x-webtop-image-refit) | Das webtop-Image musste angepasst werden, z. B. durch Installation bestimmter Schriften |


### x webtop image ls

Die webtop-Images auflisten


- **Verwendung**:

```sh
x webtop image|img ls
```

### x webtop image pull

webtop-Image abrufen


- **Beispiele**:

Das Ubuntu-KDE-Image für webtop abrufen

```sh
x webtop image pull ubuntu-kde
```

- **Verwendung**:

```sh
x webtop image|img pull <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | webtop-Image |


### x webtop image rm

webtop-Image entfernen


- **Beispiele**:

Das ubuntu-kde-Image für webtop löschen

```sh
x webtop image rm ubuntu-kde
```

- **Verwendung**:

```sh
x webtop image|img rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | webtop-Image |


### x webtop image refit

Das webtop-Image musste angepasst werden, z. B. durch Installation bestimmter Schriften


- **Beispiele**:

Mit dem Skript agent.sh wurde das ubuntu-kde-Image angepasst und das resultierende Image mit dem Suffix "agent" gekennzeichnet

```sh
x webtop image refit --script "$___X_CMD_ROOT_MOD/webtop/lib/image/agent.sh" ubuntu-kde agent
```

- **Verwendung**:

```sh
x webtop image|img refit <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | webtop-Image |
| `#2` | Benutzerdefinierte Bezeichner |
