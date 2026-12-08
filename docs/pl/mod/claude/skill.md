---
url: /pl/mod/claude/skill.md
---
# x claude skill

Zarządzaj Skill dla Claude

## Przykłady

Wypisz dostępne szablony skill

```sh
x claude skill ll
```

Wypisz skille w katalogach użytkownika i projektu

```sh
x claude skill ls
```

Dodaj skill docx od anthropics do środowiska bieżącego projektu

```sh
x claude skill add anthropics/docx
```

Włącz umiejętność docx od anthropics w globalnym środowisku użytkownika

```sh
x claude skill use anthropics/docx
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claude skill info](#x-claude-skill-info) | Pokaż informacje indeksowe wskazanego Skill |
| [x claude skill ll](#x-claude-skill-ll) | Wypisz dostępne szablony skill |
| [x claude skill ls](#x-claude-skill-ls) | Wypisz wszystkie umiejętności dostępne w zakresie użytkownika i projektu |
| [x claude skill add](#x-claude-skill-add) | Dodaj Skill do użytkownika lub projektu |
| [x claude skill rm](#x-claude-skill-rm) | Usuń skill od użytkownika lub z projektu |
| [x claude skill use](#x-claude-skill-use) | Włącz wskazany Skill w globalnym środowisku użytkownika, odpowiednik add --global |
| [x claude skill unuse](#x-claude-skill-unuse) | Wyłącz wskazaną Skill w globalnym środowisku użytkownika, odpowiednik rm --global |
| [x claude skill suggest](#x-claude-skill-suggest) | Wygeneruj listę zalecanych Skill na podstawie plików kontekstu bieżącego projektu. |


### x claude skill info

Pokaż informacje indeksowe wskazanego Skill


- **Użycie**:

```sh
x claude skill info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Określ ID Skill |


### x claude skill ll

Wypisz dostępne szablony skill


- **Użycie**:

```sh
x claude skill ll
```

### x claude skill ls

Wypisz wszystkie umiejętności dostępne w zakresie użytkownika i projektu


- **Użycie**:

```sh
x claude skill ls
```

### x claude skill add

Dodaj Skill do użytkownika lub projektu


- **Użycie**:

```sh
x claude skill add [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID Skill do dodania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--global`, `-g` | Dodaj Skill do globalnego środowiska użytkownika |


### x claude skill rm

Usuń skill od użytkownika lub z projektu


- **Użycie**:

```sh
x claude skill rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID umiejętności do usunięcia |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--global`, `-g` | Usuń skill z globalnego środowiska użytkownika |


### x claude skill use

Włącz wskazany Skill w globalnym środowisku użytkownika, odpowiednik add --global


- **Użycie**:

```sh
x claude skill use <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID Skill do dodania |


### x claude skill unuse

Wyłącz wskazaną Skill w globalnym środowisku użytkownika, odpowiednik rm --global


- **Użycie**:

```sh
x claude skill unuse <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID umiejętności do usunięcia |


### x claude skill suggest

Wygeneruj listę zalecanych Skill na podstawie plików kontekstu bieżącego projektu.


- **Użycie**:

```sh
x claude skill suggest
```