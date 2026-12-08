---
url: /pl/mod/gh/art.md
---
# x gh art

skrót dla `x gh action artifact`

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh art ls](#x-gh-art-ls) | Interaktywny interfejs wyświetlania artefaktów według właściciela |
| [x gh art ll](#x-gh-art-ll) | Wypisz artefakty repozytorium |
| [x gh art info](#x-gh-art-info) | Pobierz szczegółowe informacje o artefaktach uruchomienia przepływu pracy |
| [x gh art rm](#x-gh-art-rm) | Usuń artefakt repozytorium |
| [x gh art download](#x-gh-art-download) | Pobierz artefakt z artefaktów repozytorium |


### x gh art ls

Interaktywny interfejs wyświetlania artefaktów według właściciela


- **Przykłady**:

Interaktywna tabela wyświetlająca informacje o przepływie pracy

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Użycie**:

```sh
x gh art ls
```

### x gh art ll

Wypisz artefakty repozytorium


- **Przykłady**:

Tabela terminalowa wyświetlająca informacje o przepływie pracy

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Użycie**:

```sh
x gh art ll
```

### x gh art info

Pobierz szczegółowe informacje o artefaktach uruchomienia przepływu pracy


- **Przykłady**:

Pobierz szczegóły artefaktów kompilacji dla przepływu pracy o ID 1587823767 w repozytorium x-cmd/xx

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Użycie**:

```sh
x gh art info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID artefaktu (uzyskaj przez `x gh action artifact ls`) |


### x gh art rm

Usuń artefakt repozytorium


- **Przykłady**:

Usuń artefakty kompilacji dla przepływu pracy o ID 1587823767 w repozytorium x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Użycie**:

```sh
x gh art rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID artefaktu (uzyskaj przez `x gh action artifact ls`) |


### x gh art download

Pobierz artefakt z artefaktów repozytorium


- **Przykłady**:

Pobierz artefakty kompilacji uruchomienia przepływu pracy 1587823767 z repozytorium x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

Pobierz artefakty kompilacji dla przepływu pracy o ID 1587823767 z repozytorium `x-cmd/xx` do bieżącego katalogu

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **Użycie**:

```sh
x gh art download|install <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID artefaktu (uzyskaj przez `x gh action artifact ls`) |
