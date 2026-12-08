---
url: /pl/mod/advise/man.md
---
# x advise man

Zarządzanie plikami advise jso dla x-cmd/advise i bash/zsh-completion

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x advise man ls](#x-advise-man-ls) | Wyświetl listę poleceń uzupełniania obsługiwanych przez bieżące x-cmd/advise i completion |
| [x advise man update](#x-advise-man-update) | Sprawdź aktualizacje pakietu x-cmd/advise i completion |
| [x advise man rm](#x-advise-man-rm) | Usuń pliki uzupełniania wskazane w x-cmd/advise lub bash/zsh-completion |
| [x advise man which](#x-advise-man-which) | Zwraca ścieżkę pliku uzupełniania wskazanego w x-cmd/advise lub bash/zsh-completion |
| [x advise man load](#x-advise-man-load) | Wczytaj uzupełnianie poleceń przy użyciu x-cmd/advise lub bash/zsh-completion |


### x advise man ls

Wyświetl listę poleceń uzupełniania obsługiwanych przez bieżące x-cmd/advise i completion



::: warning
Jeśli BASH_VERSION jest mniejszy niż 4.2, nie można używać bash-completion
:::


- **Użycie**:

```sh
x advise man ls
```

### x advise man update

Sprawdź aktualizacje pakietu x-cmd/advise i completion


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x advise man update x-cmd](#x-advise-man-update-x-cmd) | Wymuszona aktualizacja pobiera pakiet x-cmd/advise |
| [x advise man update completion](#x-advise-man-update-completion) | Wymuszona aktualizacja pobiera pakiet bash/zsh-completion |
| [x advise man update all](#x-advise-man-update-all) | Wymuszona aktualizacja pobiera pakiety x-cmd/advise i bash/zsh-completion |


### x advise man update x-cmd

Wymuszona aktualizacja pobiera pakiet x-cmd/advise


- **Użycie**:

```sh
x advise man update x-cmd
```

### x advise man update completion

Wymuszona aktualizacja pobiera pakiet bash/zsh-completion


- **Użycie**:

```sh
x advise man update completion
```

### x advise man update all

Wymuszona aktualizacja pobiera pakiety x-cmd/advise i bash/zsh-completion


- **Użycie**:

```sh
x advise man update all
```

### x advise man rm

Usuń pliki uzupełniania wskazane w x-cmd/advise lub bash/zsh-completion


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x advise man rm x-cmd](#x-advise-man-rm-x-cmd) | Usuń plik uzupełniania wskazany w x-cmd/advise |
| [x advise man rm completion](#x-advise-man-rm-completion) | Usuń plik uzupełniania wskazany w bash/zsh-completion |


### x advise man rm x-cmd

Usuń plik uzupełniania wskazany w x-cmd/advise


- **Użycie**:

```sh
x advise man rm x-cmd <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Plik uzupełniania x-cmd/advise |


### x advise man rm completion

Usuń plik uzupełniania wskazany w bash/zsh-completion


- **Użycie**:

```sh
x advise man rm completion <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Plik uzupełniania bash/zsh-completion |


### x advise man which

Zwraca ścieżkę pliku uzupełniania wskazanego w x-cmd/advise lub bash/zsh-completion



::: warning
Jeśli BASH_VERSION jest mniejszy niż 4.2, nie można używać bash-completion
:::


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x advise man which x-cmd](#x-advise-man-which-x-cmd) | Zwraca ścieżkę pliku uzupełniania wskazanego w x-cmd/advise |
| [x advise man which completion](#x-advise-man-which-completion) | Zwraca ścieżkę pliku uzupełniania wskazanego w bash/zsh-completion |


### x advise man which x-cmd

Zwraca ścieżkę pliku uzupełniania wskazanego w x-cmd/advise



::: tip
Użyj `x advise man ls x-cmd`, aby zobaczyć, które polecenia advise mają uzupełnianie
:::


- **Użycie**:

```sh
x advise man which x-cmd <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Plik uzupełniania x-cmd/advise |


### x advise man which completion

Zwraca ścieżkę pliku uzupełniania wskazanego w bash/zsh-completion



::: tip
Użyj `x advise man ls completion`, aby zobaczyć, które polecenia bash/zsh-completion mają uzupełnianie
:::


- **Użycie**:

```sh
x advise man which completion <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Plik uzupełniania bash/zsh-completion |


### x advise man load

Wczytaj uzupełnianie poleceń przy użyciu x-cmd/advise lub bash/zsh-completion



::: warning
Jeśli BASH_VERSION jest mniejszy niż 4.2, nie można używać bash-completion
:::


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x advise man load x-cmd](#x-advise-man-load-x-cmd) | Wczytaj uzupełnianie poleceń przy użyciu x-cmd/advise |
| [x advise man load completion](#x-advise-man-load-completion) | Wczytaj uzupełnianie poleceń przy użyciu bash/zsh-completion |
| [x advise man load all](#x-advise-man-load-all) | Wczytaj uzupełnianie poleceń przy użyciu x-cmd/advise i bash/zsh-completion |


### x advise man load x-cmd

Wczytaj uzupełnianie poleceń przy użyciu x-cmd/advise


- **Użycie**:

```sh
x advise man load x-cmd <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | Plik uzupełniania x-cmd/advise |


### x advise man load completion

Wczytaj uzupełnianie poleceń przy użyciu bash/zsh-completion


- **Użycie**:

```sh
x advise man load completion
```

### x advise man load all

Wczytaj uzupełnianie poleceń przy użyciu x-cmd/advise i bash/zsh-completion


- **Użycie**:

```sh
x advise man load all
```