---
url: /pl/mod/ccmd/which.md
---
# x ccmd which

Pokaż ścieżkę pliku bufora dla wskazanego polecenia

## Przykłady

Przykład: pokaż ścieżkę bufora polecenia curl

```sh
x ccmd which curl
```

Przykład: pokaż ścieżkę bufora polecenia z argumentami

```sh
x ccmd which "curl https://api.example.com"
```

## Użycie

```sh
x ccmd which <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Polecenie i argumenty, dla których sprawdzana jest ścieżka bufora |
