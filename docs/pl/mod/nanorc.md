---
url: /pl/mod/nanorc.md
---
# x nanorc

Jednoklikowe ustawienie podświetlania składni nano (126 typów plików) i zalecanych ustawień. Szybkie włączanie, aktualizowanie lub usuwanie


::: tip Aliasy poleceń do szybkiego wprowadzania:
- `x nanorc teardown` -&gt; `x nanorc tdown`
- `x nanorc status` -&gt; `x nanorc cat`
:::


## Przykłady

Skonfiguruj edytor nano z podświetlaniem składni

```sh
x nanorc setup
```

Usuń konfigurację nano

```sh
x nanorc tdown
```

Wypisz zainstalowane pliki składni

```sh
x nanorc ls
```

Zaktualizuj pliki składni do najnowszej wersji

```sh
x nanorc update
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x nanorc setup](#x-nanorc-setup) | Skonfiguruj podświetlanie składni i konfigurację nano |
| [x nanorc tdown](#x-nanorc-tdown) | Usuń konfigurację nano i pliki podświetlania składni |
| [x nanorc update](#x-nanorc-update) | Zaktualizuj pliki podświetlania składni nano do najnowszej wersji |
| [x nanorc ls](#x-nanorc-ls) | Wypisz zainstalowane pliki podświetlania składni nano |
| [x nanorc status](#x-nanorc-status) | Pokaż stan i zawartość konfiguracji nano |


### x nanorc setup

Skonfiguruj podświetlanie składni i konfigurację nano


- **Przykłady**:

Pobierz i skonfiguruj pliki podświetlania składni nano

```sh
x nanorc setup
```

- **Użycie**:

```sh
x nanorc setup
```

### x nanorc tdown

Usuń konfigurację nano i pliki podświetlania składni


- **Przykłady**:

Wyczyść wszystkie pliki konfiguracji nano zainstalowane przez setup

```sh
x nanorc tdown
```

- **Użycie**:

```sh
x nanorc tdown|teardown
```

### x nanorc update

Zaktualizuj pliki podświetlania składni nano do najnowszej wersji


- **Przykłady**:

Pobierz najnowsze pliki podświetlania składni

```sh
x nanorc update
```

- **Użycie**:

```sh
x nanorc update
```

### x nanorc ls

Wypisz zainstalowane pliki podświetlania składni nano


- **Przykłady**:

Pokaż wszystkie zainstalowane pliki nanorc

```sh
x nanorc ls
```

- **Użycie**:

```sh
x nanorc ls
```

### x nanorc status

Pokaż stan i zawartość konfiguracji nano


- **Przykłady**:

Pokaż stan ~/.nanorc i czy styl x-cmd jest włączony

```sh
x nanorc status
```

- **Użycie**:

```sh
x nanorc status
```