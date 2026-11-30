---
url: /de/mod/skill/dir.md
---
# x skill dir

Angegebene Skill-Verzeichnisse zusammenfassen und auflisten

## Beispiele

Beispiel: Skills im angegebenen Verzeichnis auflisten

```sh
x skill dir ls --ws /path/to/test
```

Beispiel: Informationen zum Skill-Verzeichnis des Arbeitsbereichs zusammenfassen

```sh
x skill dir sum --ws /path/to/test
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x skill dir ls](#x-skill-dir-ls) | Skills im angegebenen Verzeichnis auflisten |
| [x skill dir sum](#x-skill-dir-sum) | Informationen zum Skill-Verzeichnis zusammenfassen |


### x skill dir ls

Skills im angegebenen Verzeichnis auflisten


- **Beispiele**:

Beispiel: Skills im angegebenen Verzeichnis auflisten

```sh
x skill dir ls --ws /path/to/test
```

- **Verwendung**:

```sh
x skill dir ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ws` | Verzeichnispfad |


### x skill dir sum

Informationen zum Skill-Verzeichnis zusammenfassen


- **Beispiele**:

Beispiel: Informationen zum Skill-Verzeichnis des Arbeitsbereichs zusammenfassen

```sh
x skill dir sum --ws /path/to/test
```

- **Verwendung**:

```sh
x skill dir sum [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ws` | Verzeichnispfad |
