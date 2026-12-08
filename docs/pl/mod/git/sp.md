---
url: /pl/mod/git/sp.md
---
# x git sp

Głównie w celu optymalizacji dostępu do Bitbucket, Codeberg, GitHub i GitLab w Chinach, w tym konfiguracji krótkich nazw i proxy

## Przykłady

Skonfiguruj proxy http, https i socks5 dla github, gitlab, codeberg i bitbucket pod adresem localhost:9999；To najczęstszy scenariusz

```sh
x git sp setup localhost:9999

```

Pokaż stan konfiguracji bieżącego dostawcy usług

```sh
x git sp status

```

Wyczyść zawartość setup

```sh
x git sp cleanup
```

Skonfiguruj krótkie nazwy i proxy przez HTTP/SSH

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x git sp setup](#x-git-sp-setup) | Zainicjuj krótkie nazwy dostawców usług i ustaw proxy |
| [x git sp cleanup](#x-git-sp-cleanup) | Wyczyść zawartość setup |
| [x git sp status](#x-git-sp-status) | Pokaż stan konfiguracji bieżącego dostawcy usług |


### x git sp setup

Zainicjuj krótkie nazwy dostawców usług i ustaw proxy


- **Przykłady**:

Skonfiguruj proxy http, https i socks5 dla github, gitlab, codeberg i bitbucket pod adresem localhost:9999；To najczęstszy scenariusz

```sh
x git sp setup localhost:9999

```

Skonfiguruj krótkie nazwy i proxy przez HTTP/SSH

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

- **Użycie**:

```sh
x git sp setup [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--http` |  | Skonfiguruj proxy za pomocą protokołu http |
| `--ssh` |  | Skonfiguruj proxy za pomocą protokołu SSH |
| `--proxy` |  | Skonfiguruj proxy za pomocą protokołów http i SSH |


### x git sp cleanup

Wyczyść zawartość setup


- **Użycie**:

```sh
x git sp cleanup
```

### x git sp status

Pokaż stan konfiguracji bieżącego dostawcy usług


- **Użycie**:

```sh
x git sp status
```