---
url: /pl/mod/claude/attribution.md
---
# x claude attribution

Zarządzaj konfiguracją atrybucji treści generowanych przez AI

## Przykłady

Ustaw domyślną wiadomość o atrybucji AI

```sh
x claude attr use
```

Ustaw domyślną atrybucję na wskazaną wiadomość Co-Authored-By

```sh
x claude attr use --msg "Co-Authored-By: deepseek <noreply@x-cmd.com>"
```

Ustaw globalnie komunikat atrybucji AI

```sh
x claude attr use -g
```

Pokaż bieżącą konfigurację atrybucji

```sh
x claude attr cat
```

Wyświetl globalną konfigurację autorstwa

```sh
x claude attr cat -g
```

Usuń konfigurację przypisania

```sh
x claude attr rm
```

Usuń globalną konfigurację atrybucji

```sh
x claude attr rm -g
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claude attribution use](#x-claude-attribution-use) | Ustaw komunikat atrybucji commita |
| [x claude attribution rm](#x-claude-attribution-rm) | Usuń konfigurację atrybucji commita |
| [x claude attribution cat](#x-claude-attribution-cat) | Wyświetl bieżący plik konfiguracji autorstwa |


### x claude attribution use

Ustaw komunikat atrybucji commita


- **Użycie**:

```sh
x claude attribution|attr use|set [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--co`, `--co-author` |  | Określ nazwę współautora |
| `--msg` |  |  |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-g`, `--global` | Ustaw atrybucję w globalnym środowisku użytkownika |


### x claude attribution rm

Usuń konfigurację atrybucji commita


- **Użycie**:

```sh
x claude attribution|attr rm [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-g`, `--global` | Usuń atrybucję z globalnego środowiska użytkownika |


### x claude attribution cat

Wyświetl bieżący plik konfiguracji autorstwa


- **Użycie**:

```sh
x claude attribution|attr cat [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-g`, `--global` | Wyświetl przypisanie z globalnego środowiska użytkownika |
