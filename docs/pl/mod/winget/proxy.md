---
url: /pl/mod/winget/proxy.md
---
# x winget proxy

Wyświetl lub zmień bieżący proxy używany przez winget

## Przykłady

Ustaw proxy używane przez winget

```sh
x winget proxy use http://127.0.0.1:8234
```

Ustaw tymczasowy proxy ważny tylko dla bieżącej powłoki (ma pierwszeństwo przed use)

```sh
x winget proxy try http://127.0.0.1:8234
```

## Użycie

```sh
x winget proxy
```