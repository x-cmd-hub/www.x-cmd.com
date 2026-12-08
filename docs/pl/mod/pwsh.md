---
url: /pl/mod/pwsh.md
---
# x pwsh

Wywoływanie programu PowerShell z terminali WSL2 lub Git Bash, zapewniające kompleksowe możliwości zarządzania systemem, procesami i dyskami w systemie Windows

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pwsh --repl](#x-pwsh-repl) | Wejdź w tryb interaktywny PowerShell |
| [x pwsh computer](#x-pwsh-computer) | Zmiana stanu komputera |
| [x pwsh disk](#x-pwsh-disk) | Zarządzanie dyskami |
| [x pwsh ip](#x-pwsh-ip) | Zarządzanie adresami IP |
| [x pwsh log](#x-pwsh-log) | Zarządzanie dziennikami systemowymi |
| [x pwsh perf](#x-pwsh-perf) | Zarządzanie wydajnością |
| [x pwsh part](#x-pwsh-part) | Zarządzanie partycjami dysków |
| [x pwsh path](#x-pwsh-path) | Zarządzanie ścieżkami systemowymi |
| [x pwsh ps](#x-pwsh-ps) | Zarządzanie procesami systemowymi |
| [x pwsh service](#x-pwsh-service) | Zarządzanie usługami systemowymi w tle |
| [x pwsh kill](#x-pwsh-kill) | Zatrzymaj jeden lub więcej działających procesów |
| [x pwsh lsof](#x-pwsh-lsof) | Pobierz informacje o komputerze |
| [x pwsh admin](#x-pwsh-admin) | Użyj tożsamości administratora |
| [x pwsh setup](#x-pwsh-setup) | Wstrzyknąć x-cmd do środowiska PowerShell, można używać tylko w środowisku Git Bash |


### x pwsh --repl

Wejdź w tryb interaktywny PowerShell


- **Użycie**:

```sh
x pwsh --repl
```

### x pwsh computer

Zmiana stanu komputera


- **Użycie**:

```sh
x pwsh computer
```

### x pwsh disk

Zarządzanie dyskami


- **Użycie**:

```sh
x pwsh disk
```

### x pwsh ip

Zarządzanie adresami IP


- **Użycie**:

```sh
x pwsh ip [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-c`, `--csv` | Wyświetl informacje o danych adresów IP w formacie danych CSV |
| `-j`, `--json` | Wyświetl informacje o danych adresów IP w formacie danych JSON |
| `-l`, `--list` | Wyświetl informacje o danych adresów IP w formacie listy |


### x pwsh log

Zarządzanie dziennikami systemowymi


- **Użycie**:

```sh
x pwsh log
```

### x pwsh perf

Zarządzanie wydajnością


- **Użycie**:

```sh
x pwsh perf
```

### x pwsh part

Zarządzanie partycjami dysków


- **Użycie**:

```sh
x pwsh part
```

### x pwsh path

Zarządzanie ścieżkami systemowymi


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x pwsh path import](#x-pwsh-path-import) | Importuj informacje o ścieżkach podsystemu WSL2 |
| [x pwsh path ls](#x-pwsh-path-ls) | Wyświetl listę informacji o danych partycji dysków |
| [x pwsh path gitbash](#x-pwsh-path-gitbash) | Pobierz ścieżkę do bash.exe w Git Bash |


### x pwsh path import

Importuj informacje o ścieżkach podsystemu WSL2


- **Użycie**:

```sh
x pwsh path import|import2wsl
```

### x pwsh path ls

Wyświetl listę informacji o danych partycji dysków


- **Użycie**:

```sh
x pwsh path ls
```

### x pwsh path gitbash

Pobierz ścieżkę do bash.exe w Git Bash


- **Użycie**:

```sh
x pwsh path gitbash [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--unix` | Wyświetl ścieżkę w stylu Unixa |
| `--windows` | Wyświetl ścieżkę w stylu Windows (domyślnie) |


### x pwsh ps

Zarządzanie procesami systemowymi


- **Użycie**:

```sh
x pwsh ps
```

### x pwsh service

Zarządzanie usługami systemowymi w tle


- **Użycie**:

```sh
x pwsh service
```

### x pwsh kill

Zatrzymaj jeden lub więcej działających procesów


- **Użycie**:

```sh
x pwsh kill
```

### x pwsh lsof

Pobierz informacje o komputerze


- **Użycie**:

```sh
x pwsh lsof
```

### x pwsh admin

Użyj tożsamości administratora


- **Użycie**:

```sh
x pwsh admin
```

### x pwsh setup

Wstrzyknąć x-cmd do środowiska PowerShell, można używać tylko w środowisku Git Bash


- **Użycie**:

```sh
x pwsh setup|--setup
```