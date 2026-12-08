---
url: /pl/mod/gemini/cli.md
---
# x gemini cli

Korzystanie z oficjalnie wydanej przez Google Gemini CLI


::: tip
Gemini CLI: https://github.com/google-gemini/gemini-cli
:::


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gemini cli skill](#x-gemini-cli-skill) | Zarządzanie mechanizmem umiejętności w Gemini CLI na poziomie użytkownika |


### x gemini cli skill

Zarządzanie mechanizmem umiejętności w Gemini CLI na poziomie użytkownika


- **Przykłady**:

Włącz skill docx od anthropics w globalnym środowisku użytkownika

```sh
x gemini cli skill use anthropics/docx
```

Wyłącz skill docx od anthropics w globalnym środowisku użytkownika

```sh
x gemini cli skill unuse anthropics/docx
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gemini cli skill info](#x-gemini-cli-skill-info) | Pokaż informacje o indeksie wskazanego skillu |
| [x gemini cli skill ll](#x-gemini-cli-skill-ll) | Wypisz dostępne szablony skillów |
| [x gemini cli skill ls](#x-gemini-cli-skill-ls) | Lista aktywowanych skillów |
| [x gemini cli skill add](#x-gemini-cli-skill-add) | Dodaj skill do użytkownika lub projektu |
| [x gemini cli skill rm](#x-gemini-cli-skill-rm) | Usuń skill od użytkownika lub projektu |
| [x gemini cli skill use](#x-gemini-cli-skill-use) | Włącz wskazany skill w globalnym środowisku użytkownika |
| [x gemini cli skill unuse](#x-gemini-cli-skill-unuse) | Wyłącz wskazany skill w globalnym środowisku użytkownika |
| [x gemini cli skill suggest](#x-gemini-cli-skill-suggest) | Wygeneruj listę zalecanych skillów na podstawie plików kontekstu bieżącego projektu. |


### x gemini cli skill info

Pokaż informacje o indeksie wskazanego skillu


- **Użycie**:

```sh
x gemini cli skill info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Określ ID skillu |


### x gemini cli skill ll

Wypisz dostępne szablony skillów


- **Użycie**:

```sh
x gemini cli skill ll
```

### x gemini cli skill ls

Lista aktywowanych skillów


- **Użycie**:

```sh
x gemini cli skill ls
```

### x gemini cli skill add

Dodaj skill do użytkownika lub projektu


- **Użycie**:

```sh
x gemini cli skill add [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID skillu do dodania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--global`, `-g` | Dodaj skill do globalnego środowiska użytkownika |


### x gemini cli skill rm

Usuń skill od użytkownika lub projektu


- **Użycie**:

```sh
x gemini cli skill rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID skillu do usunięcia |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--global`, `-g` | Usuń skill z globalnego środowiska użytkownika |


### x gemini cli skill use

Włącz wskazany skill w globalnym środowisku użytkownika


- **Użycie**:

```sh
x gemini cli skill use <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID skillu |


### x gemini cli skill unuse

Wyłącz wskazany skill w globalnym środowisku użytkownika


- **Użycie**:

```sh
x gemini cli skill unuse <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID skillu |


### x gemini cli skill suggest

Wygeneruj listę zalecanych skillów na podstawie plików kontekstu bieżącego projektu.


- **Użycie**:

```sh
x gemini cli skill suggest
```