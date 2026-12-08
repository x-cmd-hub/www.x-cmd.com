---
url: /pl/mod/mistral.md
---
# x mistral

Korzystaj z usług AI oferowanych przez Mistral


::: tip
- Uzyskaj klucz API mistral: mistral: https://console.mistral.ai/api-keys/
- W środowisku interaktywnym użyj `x mistral init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x mistral --cfg apikey=<apikey>`, aby dodać klucz API.
:::


## Przykłady

Przetłumacz zawartość pliku na chiński

```sh
x mistral chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Przetłumacz zawartość pliku na chiński（używając aliasu）

```sh
@mistral --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Wypisz wszystkie modele

```sh
x mistral model ls
```
## Wprowadzenie

Moduł Mistral to klient wiersza poleceń dla dużych modeli Mistral, sterowany przez x-cmd, działający przede wszystkim na posix shell, awk i curl.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mistral init](/pl/mod/mistral/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x mistral --cur](/pl/mod/mistral/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
| [x mistral --cfg](/pl/mod/mistral/--cfg.md) | Zarządzanie pozycjami konfiguracji, takimi jak apikey itp. |
| [x mistral chat](/pl/mod/mistral/chat.md) | Rozmawiaj z mistral |
| [x mistral model](/pl/mod/mistral/model.md) | Przeglądanie i zarządzanie modelami |
