---
url: /pl/mod/moonshot.md
---
# x moonshot

Korzystaj z usług AI oferowanych przez Moonshot, duży model Moonshot nazywa się Kimi


::: tip
- Uzyskaj klucz API Moonshot: https://platform.moonshot.cn/console/api-keys
- W środowisku interaktywnym użyj `x moonshot init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Możesz także uruchomić `x moonshot --cfg apikey=<apikey>`, aby dodać klucz dostępu.
:::


## Przykłady

Przetłumacz zawartość pliku na chiński

```sh
x moonshot chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Przetłumacz zawartość pliku na chiński (przy użyciu aliasu)

```sh
@kimi --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Oblicz liczbę zużytych tokenów

```sh
x moonshot chat request --count --file ./abstract.cn.md "Translate to chinese"
```

Wypisz wszystkie modele

```sh
x moonshot model ls
```
## Wprowadzenie



Moduł Moonshot to narzędzie wiersza poleceń dla modelu Moonshot Kimi, sterowane przez x-cmd, działające przede wszystkim na posix shell, awk i curl.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x moonshot init](/pl/mod/moonshot/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x moonshot --cur](/pl/mod/moonshot/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
| [x moonshot --cfg](/pl/mod/moonshot/--cfg.md) | Zarządzanie elementami konfiguracji, takimi jak apikey itd. |
| [x moonshot chat](/pl/mod/moonshot/chat.md) | Porozmawiaj z moonshot |
| [x moonshot file](/pl/mod/moonshot/file.md) | Zarządzanie plikami |
| [x moonshot balance](/pl/mod/moonshot/balance.md) | Sprawdzenie salda konta |
| [x moonshot model](/pl/mod/moonshot/model.md) | Przeglądanie i zarządzanie modelami |
