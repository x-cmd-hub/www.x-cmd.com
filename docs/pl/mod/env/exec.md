---
url: /pl/mod/env/exec.md
---
# x env exec

Uruchom plik wykonywalny za pomocą wskazanej aplikacji pkg

## Przykłady

Uruchom plik helloworld.js za pomocą node v18.12.0

```sh
x env exec node=v18.12.0 -- node helloworld.js
```

## Użycie

```sh
x env exec <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku wykonywalnego |
