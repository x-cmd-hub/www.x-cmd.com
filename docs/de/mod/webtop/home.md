---
url: /de/mod/webtop/home.md
---
# x webtop home

Verwaltung der HOME-Verzeichniszuordnung für den webtop-Container

## Beispiele

Zeigen Sie den zugeordneten Pfad für das HOME-Verzeichnis des webtop-Containers

```sh
x webtop home get
```

Zum HOME-Verzeichnis wechseln, das dem Container x-webtop-40000 zugeordnet ist

```sh
x webtop home cd x-webtop-40000
```

HOME-Verzeichniszuordnung des Containers x-webtop-40000 löschen

```sh
x webtop home rm x-webtop-40000
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x webtop home get](#x-webtop-home-get) | Zeigen Sie den zugeordneten Pfad für das HOME-Verzeichnis des webtop-Containers |
| [x webtop home cd](#x-webtop-home-cd) | Zum HOME-Verzeichnis wechseln, das dem webtop-Container zugeordnet ist |
| [x webtop home ls](#x-webtop-home-ls) | Das HOME-Verzeichnis prüfen, das dem webtop-Container zugeordnet ist (Interaktive Apps sind standardmäßig aktiviert) |
| [x webtop home rm](#x-webtop-home-rm) | HOME-Verzeichniszuordnung vom webtop-Container entfernen |


### x webtop home get

Zeigen Sie den zugeordneten Pfad für das HOME-Verzeichnis des webtop-Containers


- **Verwendung**:

```sh
x webtop home get
```

### x webtop home cd

Zum HOME-Verzeichnis wechseln, das dem webtop-Container zugeordnet ist


- **Verwendung**:

```sh
x webtop home cd <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webtop-Container |


### x webtop home ls

Das HOME-Verzeichnis prüfen, das dem webtop-Container zugeordnet ist (Interaktive Apps sind standardmäßig aktiviert)


- **Verwendung**:

```sh
x webtop home ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--app` | Interaktive App aktivieren |
| `--raw` | Originaldaten anzeigen |


### x webtop home rm

HOME-Verzeichniszuordnung vom webtop-Container entfernen


- **Verwendung**:

```sh
x webtop home rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webtop-Container |
