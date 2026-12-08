---
url: /pl/mod/mac/re.md
---
# x mac re

Interfejs wiersza poleceń do zarządzania przypomnieniami Apple


::: tip
Jeśli przy pierwszym uruchomieniu wystąpią problemy z uprawnieniami, przejdź do [Ustawienia systemowe] &gt; [Prywatność i bezpieczeństwo] &gt; [Automatyzacja] i zezwól aplikacji terminala (np. Terminal, iTerm, x, Alfred) na dostęp do aplikacji Przypomnienia.
:::


## Przykłady

Dodaj przypomnienie o tytule "Buy milk" 25 czerwca 2025 o 18:00

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

Oznacz przypomnienie o tytule "Buy milk" jako wykonane

```sh
x mac re comp "Buy milk"
```

Zaktualizuj przypomnienie "Buy milk" do "Buy milk,egg" i zmień czas na 25 czerwca 2025 o 19:00

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

Wypisz wszystkie przypomnienia

```sh
x mac re ls
```

Pobierz szczegółowe informacje o przypomnieniu o nazwie "Buy milk"

```sh
x mac re get "Buy milk"
```

Usuń przypomnienie o tytule "Buy milk"

```sh
x mac re rm "Buy milk"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac re ls](#x-mac-re-ls) | Wyświetl wszystkie przypomnienia |
| [x mac re add](#x-mac-re-add) | Dodaj nowe przypomnienie |
| [x mac re comp](#x-mac-re-comp) | Oznacz konkretne przypomnienie jako ukończone |
| [x mac re rm](#x-mac-re-rm) | Usuń konkretne przypomnienie |
| [x mac re update](#x-mac-re-update) | Zaktualizuj tytuł lub godzinę przypomnienia |
| [x mac re get](#x-mac-re-get) | Pobierz szczegółowe informacje o konkretnym przypomnieniu |


### x mac re ls

Wyświetl wszystkie przypomnienia


- **Użycie**:

```sh
x mac re ls
```

### x mac re add

Dodaj nowe przypomnienie


- **Przykłady**:

Dodaj przypomnienie o tytule "Buy milk" 25 czerwca 2025 o 18:00

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

- **Użycie**:

```sh
x mac re add <#1> <#2> <#3>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Tytuł przypomnienia |
| `#2` | Data (np. 2025-06-24) |
| `#3` | Godzina (np. 09:30) |


### x mac re comp

Oznacz konkretne przypomnienie jako ukończone


- **Przykłady**:

Oznacz przypomnienie o tytule "Buy milk" jako ukończone

```sh
x mac re comp "Buy milk"
```

- **Użycie**:

```sh
x mac re comp|complete <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Tytuł przypomnienia |


### x mac re rm

Usuń konkretne przypomnienie


- **Przykłady**:

Usuń przypomnienie o tytule "Buy milk"

```sh
x mac re rm "Buy milk"
```

- **Użycie**:

```sh
x mac re rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Tytuł przypomnienia |


### x mac re update

Zaktualizuj tytuł lub godzinę przypomnienia


- **Przykłady**:

Zaktualizuj przypomnienie "Buy milk" na "Buy milk,egg" i zmień godzinę na 25 czerwca 2025 o 19:00

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

- **Użycie**:

```sh
x mac re update <#1> <#2> <#3>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Oryginalny tytuł przypomnienia |
| `#2` | Nowy tytuł przypomnienia |
| `#3` | Data i godzina (np. 2025-06-24 20:30) |


### x mac re get

Pobierz szczegółowe informacje o konkretnym przypomnieniu


- **Przykłady**:

Pobierz szczegółowe informacje o przypomnieniu o nazwie "Buy milk"

```sh
x mac re get "Buy milk"
```

- **Użycie**:

```sh
x mac re get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Tytuł przypomnienia |
