---
url: /pl/mod/claude/session.md
---
# x claude session

Zarządzaj lokalnymi sesjami Claude Code

## Przykłady

Uruchom aplikację FZF, aby interaktywnie przeglądać i zarządzać sesjami lokalnymi (alias `x claude sess fz`)

```sh
x claude sess
```

Wypisz sesje wszystkich projektów w formacie TSV

```sh
x claude sess ls -a -t
```

Wyświetl podgląd usunięcia sesji bez jejego faktycznego usuwania

```sh
x claude sess rm --dry-run <sessionId>
```

Usuń kilka wskazanych sesji lokalnych

```sh
x claude sess rm <sessionId-1> <sessionId-n>
```

Wyświetl podgląd sesji w zwięzłej, czytelnej formie

```sh
x claude sess preview <sessionId>
```

Wyodrębnij zawartość wskazanej sesji do katalogu domyślnego

```sh
x claude sess extract --session <sessionId>
```

Wyodrębnij zawartość określonej sesji do katalogu ./out

```sh
x claude sess extract --session <sessionId> --output ./out
```

Wyeksportuj dane sesji bieżącego projektu

```sh
x claude sess export
```

Wyeksportuj dane sesji bieżącego projektu do pliku backup.tar.gz

```sh
x claude sess export -p . -o backup.tar.gz
```

Wyeksportuj dane sesji bieżącego projektu i wyślij je do hub

```sh
x claude sess export -o -
```

Zaimportuj dane sesji z backup.tar.gz do bieżącego projektu

```sh
x claude sess import backup.tar.gz
```

Zaimportuj dane sesji z backup.tar.gz do wskazanego projektu

```sh
x claude sess import -p /path/to/project backup.tar.gz
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claude session fz](#x-claude-session-fz) | Uruchom aplikację FZF, aby interaktywnie przeglądać i zarządzać sesjami lokalnymi |
| [x claude session ls](#x-claude-session-ls) | Wypisz lokalnie zapisane sesje |
| [x claude session rm](#x-claude-session-rm) | Usuń wskazane sesje lokalne |
| [x claude session cat](#x-claude-session-cat) | Wypisz dane rozmowy z określonej sesji |
| [x claude session preview](#x-claude-session-preview) | Wyświetl podgląd sesji w zwięzłej, czytelnej formie |
| [x claude session extract](#x-claude-session-extract) | Wyodrębnij zawartość sesji do ustrukturyzowanego katalogu |
| [x claude session export](#x-claude-session-export) | Wyeksportuj dane sesji projektu do pliku kopii zapasowej |
| [x claude session import](#x-claude-session-import) | Zaimportuj dane sesji z pliku kopii zapasowej do projektu |


### x claude session fz

Uruchom aplikację FZF, aby interaktywnie przeglądać i zarządzać sesjami lokalnymi


- **Użycie**:

```sh
x claude session|sess fz
```

### x claude session ls

Wypisz lokalnie zapisane sesje


- **Użycie**:

```sh
x claude session|sess ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--all`, `-a` | Wypisz sesje ze wszystkich projektów |
| `--project`, `-p` | Wypisz tylko sesje bieżącego projektu |
| `--csv`, `-c` | Wypisz wyniki w formacie CSV |
| `--tsv`, `-t` | Wyświetl wyniki w formacie TSV |
| `--json`, `-j` | Wypisz wyniki w formacie JSON |


### x claude session rm

Usuń wskazane sesje lokalne


- **Użycie**:

```sh
x claude session|sess rm [FLAGS] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | ID sesji |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--forced`, `-f` | Wymuś usunięcie bez potwierdzenia |
| `--dry-run` | Pokaż, co zostanie usunięte, bez wykonywania żadnych usunięć |


### x claude session cat

Wypisz dane rozmowy z określonej sesji


- **Użycie**:

```sh
x claude session|sess cat [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID sesji |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--full` | Wyświetl całą rozmowę |
| `--part` | Wyświetlaj tylko pierwszą i ostatnią interakcję |
| `--csv`, `-c` | Wypisz wyniki w formacie CSV |
| `--tsv`, `-t` | Wyświetl wyniki w formacie TSV |
| `--json`, `-j` | Wypisz wyniki w formacie JSON |


### x claude session preview

Wyświetl podgląd sesji w zwięzłej, czytelnej formie


- **Użycie**:

```sh
x claude session|sess preview [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID sesji |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--full` | Podgląd całej rozmowy |
| `--part` | Pokaż tylko pierwszą i ostatnią interakcję |


### x claude session extract

Wyodrębnij zawartość sesji do ustrukturyzowanego katalogu


- **Użycie**:

```sh
x claude session|sess extract [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--session` |  | Określ identyfikator sesji |
| `--output` |  | Określ ścieżkę katalogu wyjściowego (opcjonalnie) |


### x claude session export

Wyeksportuj dane sesji projektu do pliku kopii zapasowej


- **Użycie**:

```sh
x claude session|sess export [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Określ ścieżkę projektu do eksportu |
| `-o`, `--output` |  | Określ ścieżkę pliku wyjściowego, użyj "-" aby przesłać do hub |


### x claude session import

Zaimportuj dane sesji z pliku kopii zapasowej do projektu


- **Użycie**:

```sh
x claude session|sess import [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku kopii zapasowej |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Określ ścieżkę projektu, do którego zaimportować |
| `-i`, `--input` |  | Określ ścieżkę wejściowego pliku kopii zapasowej |
