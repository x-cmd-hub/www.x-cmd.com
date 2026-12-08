---
url: /pl/mod/gh/action-artifact.md
---
# x gh action artifact

Zarządzanie artefaktami

## Przykłady

Wypisz artefakty repozytorium

```sh
x gh action artifact ls --repo <owner/repo>
```

Pobierz artefakt &lt;artifact_id&gt; z artefaktów repozytorium &lt;owner/repo&gt; do domyślnej ścieżki lokalnej

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

Pobierz artefakt &lt;artifact_id&gt; z artefaktów repozytorium &lt;owner/repo&gt; do bieżącej ścieżki lokalnej

```sh
x gh action artifact download --repo <owner/repo> --output . <artifact_id>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh action artifact ls](#x-gh-action-artifact-ls) | Interaktywny interfejs wyświetlania artefaktów według właściciela |
| [x gh action artifact ll](#x-gh-action-artifact-ll) | Wypisz artefakty repozytorium |
| [x gh action artifact info](#x-gh-action-artifact-info) | Pobierz szczegółowe informacje o artefaktach uruchomienia przepływu pracy |
| [x gh action artifact rm](#x-gh-action-artifact-rm) | Usuń artefakt repozytorium |
| [x gh action artifact download](#x-gh-action-artifact-download) | Pobierz artefakt z artefaktów repozytorium |


### x gh action artifact ls

Interaktywny interfejs wyświetlania artefaktów według właściciela


- **Przykłady**:

Interaktywna tabela wyświetlająca informacje o przepływie pracy

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Użycie**:

```sh
x gh action artifact ls
```

### x gh action artifact ll

Wypisz artefakty repozytorium


- **Przykłady**:

Tabela terminalowa wyświetlająca informacje o przepływie pracy

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Użycie**:

```sh
x gh action artifact ll
```

### x gh action artifact info

Pobierz szczegółowe informacje o artefaktach uruchomienia przepływu pracy


- **Przykłady**:

Pobierz szczegóły artefaktów kompilacji dla przepływu pracy o ID 1587823767 w repozytorium x-cmd/xx

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Użycie**:

```sh
x gh action artifact info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID artefaktu (uzyskaj przez `x gh action artifact ls`) |


### x gh action artifact rm

Usuń artefakt repozytorium


- **Przykłady**:

Usuń artefakty kompilacji dla przepływu pracy o ID 1587823767 w repozytorium x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Użycie**:

```sh
x gh action artifact rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID artefaktu (uzyskaj przez `x gh action artifact ls`) |


### x gh action artifact download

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
x gh action artifact download|install <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID artefaktu (uzyskaj przez `x gh action artifact ls`) |
