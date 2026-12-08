---
url: /pl/mod/codex/skill.md
---
# x codex skill

Zarządzaj mechanizmem skill na poziomie użytkownika w Codex

## Przykłady

Włącz skill docx od anthropics w globalnym środowisku użytkownika

```sh
x codex skill use anthropics/docx
```

Wyłącz skill docx od anthropics w globalnym środowisku użytkownika

```sh
x codex skill unuse anthropics/docx
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x codex skill info](#x-codex-skill-info) | Pokaż informacje o indeksie wskazanego Skillu |
| [x codex skill ll](#x-codex-skill-ll) | Wypisz dostępne szablony skill |
| [x codex skill ls](#x-codex-skill-ls) | Lista aktywowanych skill |
| [x codex skill add](#x-codex-skill-add) | Dodaj skill do użytkownika lub projektu |
| [x codex skill rm](#x-codex-skill-rm) | Usuń skill od użytkownika lub z projektu |
| [x codex skill use](#x-codex-skill-use) | Włącz wskazany Skill w globalnym środowisku użytkownika |
| [x codex skill unuse](#x-codex-skill-unuse) | Wyłącz wskazany Skill w globalnym środowisku użytkownika |
| [x codex skill suggest](#x-codex-skill-suggest) | Wygeneruj listę zalecanych skill na podstawie plików kontekstu bieżącego projektu. |


### x codex skill info

Pokaż informacje o indeksie wskazanego Skillu


- **Użycie**:

```sh
x codex skill info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Określ ID Skillu |


### x codex skill ll

Wypisz dostępne szablony skill


- **Użycie**:

```sh
x codex skill ll
```

### x codex skill ls

Lista aktywowanych skill


- **Użycie**:

```sh
x codex skill ls
```

### x codex skill add

Dodaj skill do użytkownika lub projektu


- **Użycie**:

```sh
x codex skill add [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID Skillu do dodania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--global`, `-g` | Dodaj skill do globalnego środowiska użytkownika |


### x codex skill rm

Usuń skill od użytkownika lub z projektu


- **Użycie**:

```sh
x codex skill rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID Skillu do usunięcia |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--global`, `-g` | Usuń skill ze środowiska globalnego użytkownika |


### x codex skill use

Włącz wskazany Skill w globalnym środowisku użytkownika


- **Użycie**:

```sh
x codex skill use <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID Skillu |


### x codex skill unuse

Wyłącz wskazany Skill w globalnym środowisku użytkownika


- **Użycie**:

```sh
x codex skill unuse <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID Skillu |


### x codex skill suggest

Wygeneruj listę zalecanych skill na podstawie plików kontekstu bieżącego projektu.


- **Użycie**:

```sh
x codex skill suggest
```