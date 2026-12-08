---
url: /pl/mod/proxy.md
---
# x proxy

Narzędzie do ustawiania proxy

## Przykłady

Ustaw wszystkie zmienne środowiskowe związane z proxy na 127.0.0.1:7070

```sh
x proxy set 127.0.0.1:7070
```

Usuń wszystkie ustawienia proxy ze środowiska powłoki

```sh
x proxy unset
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x proxy set](/pl/mod/proxy/set.md) | Ustaw proxy w środowisku powłoki; jeśli nie podano parametru, wyświetlane są bieżące ustawienia (na przykład http_proxy, https_proxy) |
| [x proxy unset](/pl/mod/proxy/unset.md) | Usuń wszystkie ustawienia proxy ze środowiska powłoki |
| [x proxy ls](/pl/mod/proxy/ls.md) | Pokaż wszystkie zmienne środowiskowe związane z proxy |
