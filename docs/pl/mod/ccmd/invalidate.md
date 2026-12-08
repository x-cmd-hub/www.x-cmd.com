---
url: /pl/mod/ccmd/invalidate.md
---
# x ccmd invalidate

Unieważnij bufor wskazanego polecenia, zostanie odtworzony przy następnym uruchomieniu

## Przykłady

Przykład: usuń bufor polecenia curl

```sh
x ccmd invalidate curl
```

Przykład: usuń bufor konkretnego polecenia z argumentami

```sh
x ccmd invalidate "curl https://api.example.com"
```

## Użycie

```sh
x ccmd invalidate|- <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Polecenie i argumenty, dla których unieważniamy bufor |
