---
url: /pl/mod/clawhub/skill.md
---
# x clawhub skill

Zarządzanie umiejętnościami (szukaj/pobierz/opublikuj/usuń/przenieś)

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x clawhub skill explore](#x-clawhub-skill-explore) | Przeglądaj najnowsze umiejętności |
| [x clawhub skill search](#x-clawhub-skill-search) | Przeszukaj marketplace umiejętności ClawHub |
| [x clawhub skill get](#x-clawhub-skill-get) | Pokaż szczegóły umiejętności |
| [x clawhub skill versions](#x-clawhub-skill-versions) | Wypisz wszystkie wersje umiejętności |
| [x clawhub skill version](#x-clawhub-skill-version) | Pokaż szczegóły konkretnej wersji |
| [x clawhub skill scan](#x-clawhub-skill-scan) | Pobierz wyniki skanowania bezpieczeństwa umiejętności |
| [x clawhub skill file](#x-clawhub-skill-file) | Pobierz plik z umiejętności |
| [x clawhub skill moderate](#x-clawhub-skill-moderate) | Pobierz status moderacji umiejętności |
| [x clawhub skill publish](#x-clawhub-skill-publish) | Opublikuj pakiet umiejętności (wymagane logowanie) |
| [x clawhub skill delete](#x-clawhub-skill-delete) | Usuń/przywróć umiejętność (wymagane logowanie) |
| [x clawhub skill rename](#x-clawhub-skill-rename) | Zmień nazwę slug umiejętności (wymagane logowanie) |
| [x clawhub skill merge](#x-clawhub-skill-merge) | Scal dwie umiejętności (wymagane logowanie) |
| [x clawhub skill transfer](#x-clawhub-skill-transfer) | Zarządzanie przeniesieniem własności umiejętności (wymagane logowanie) |


### x clawhub skill explore

Przeglądaj najnowsze umiejętności


- **Użycie**:

```sh
x clawhub skill explore [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--limit`, `-n` | Liczba wyników (1-200, domyślnie: 25) |
| `--sort` | Kolejność sortowania (domyślnie: newest) |
| `--cursor` | Kursor paginacji |
| `--non-suspicious-only` | Zwracaj tylko sprawdzone umiejętności |
| `--json` | Wyjście w formacie JSON |


### x clawhub skill search

Przeszukaj marketplace umiejętności ClawHub


- **Użycie**:

```sh
x clawhub skill search [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Zapytanie wyszukiwania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--highlighted-only` | Zwracaj tylko wyróżnione/zalecane umiejętności |
| `--non-suspicious-only` | Zwracaj tylko sprawdzone umiejętności |


### x clawhub skill get

Pokaż szczegóły umiejętności


- **Użycie**:

```sh
x clawhub skill get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |


### x clawhub skill versions

Wypisz wszystkie wersje umiejętności


- **Użycie**:

```sh
x clawhub skill versions [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--limit`, `-n` | Elementów na stronę |
| `--cursor` | Kursor paginacji |


### x clawhub skill version

Pokaż szczegóły konkretnej wersji


- **Użycie**:

```sh
x clawhub skill version <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |
| `#2` | Ciąg wersji |


### x clawhub skill scan

Pobierz wyniki skanowania bezpieczeństwa umiejętności


- **Użycie**:

```sh
x clawhub skill scan [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--version` | Określ wersję |
| `--tag` | Określ tag |


### x clawhub skill file

Pobierz plik z umiejętności


- **Użycie**:

```sh
x clawhub skill file [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--filepath` | Ścieżka do pliku |
| `--version` | Określ wersję |
| `--tag` | Określ tag |


### x clawhub skill moderate

Pobierz status moderacji umiejętności


- **Użycie**:

```sh
x clawhub skill moderate <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |


### x clawhub skill publish

Opublikuj pakiet umiejętności (wymagane logowanie)


- **Użycie**:

```sh
x clawhub skill publish [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--slug` | Slug umiejętności |
| `--version` | Ciąg wersji |
| `--archive` | Ścieżka do pliku archiwum |


### x clawhub skill delete

Usuń/przywróć umiejętność (wymagane logowanie)


- **Użycie**:

```sh
x clawhub skill delete|undelete <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |


### x clawhub skill rename

Zmień nazwę slug umiejętności (wymagane logowanie)


- **Użycie**:

```sh
x clawhub skill rename <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Bieżący slug |
| `#2` | Nowy slug |


### x clawhub skill merge

Scal dwie umiejętności (wymagane logowanie)


- **Użycie**:

```sh
x clawhub skill merge <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Docelowy slug umiejętności |
| `#2` | Źródłowy slug umiejętności |


### x clawhub skill transfer

Zarządzanie przeniesieniem własności umiejętności (wymagane logowanie)


- **Przykłady**:

Rozpocznij przenoszenie umiejętności

```sh
x clawhub skill transfer init my-skill target-user
```

Zaakceptuj przenoszenie umiejętności

```sh
x clawhub skill transfer accept my-skill
```

Pokaż przychodzące przenoszenia

```sh
x clawhub skill transfer incoming
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x clawhub skill transfer init](#x-clawhub-skill-transfer-init) | Rozpocznij przenoszenie własności umiejętności |
| [x clawhub skill transfer accept](#x-clawhub-skill-transfer-accept) | Zaakceptuj przenoszenie umiejętności |
| [x clawhub skill transfer reject](#x-clawhub-skill-transfer-reject) | Odrzuć przenoszenie umiejętności |
| [x clawhub skill transfer cancel](#x-clawhub-skill-transfer-cancel) | Anuluj przenoszenie umiejętności |
| [x clawhub skill transfer incoming](#x-clawhub-skill-transfer-incoming) | Wypisz przychodzące przenoszenia |
| [x clawhub skill transfer outgoing](#x-clawhub-skill-transfer-outgoing) | Wypisz wychodzące przenoszenia |


### x clawhub skill transfer init

Rozpocznij przenoszenie własności umiejętności


- **Użycie**:

```sh
x clawhub skill transfer init|start <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |
| `#2` | Docelowa nazwa użytkownika |


### x clawhub skill transfer accept

Zaakceptuj przenoszenie umiejętności


- **Użycie**:

```sh
x clawhub skill transfer accept <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |


### x clawhub skill transfer reject

Odrzuć przenoszenie umiejętności


- **Użycie**:

```sh
x clawhub skill transfer reject <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |


### x clawhub skill transfer cancel

Anuluj przenoszenie umiejętności


- **Użycie**:

```sh
x clawhub skill transfer cancel <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug umiejętności |


### x clawhub skill transfer incoming

Wypisz przychodzące przenoszenia


- **Użycie**:

```sh
x clawhub skill transfer incoming
```

### x clawhub skill transfer outgoing

Wypisz wychodzące przenoszenia


- **Użycie**:

```sh
x clawhub skill transfer outgoing
```