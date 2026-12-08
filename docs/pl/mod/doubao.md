---
url: /pl/mod/doubao.md
---
# x doubao

Dostęp do dużego modelu Doubao przez platformę Volcano Ark


::: tip
- Strona oficjalna: https://www.volcengine.com/product/doubao
- Uzyskaj klucz API Doubao: https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
- W środowisku interaktywnym użyj `x doubao init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x doubao --cfg apikey=<apikey>`, aby dodać klucz dostępu.
:::


## Przykłady

Test przy użyciu modelu językowego Doubao

```sh
@doubao "What is the history of the Great Wall?"
```

Test przy użyciu modelu Doubao doubao-seed-1-8-251228

```sh
@doubao --model doubao-seed-1-8-251228 "How many Rs are there in the word strawberry?"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x doubao init](/pl/mod/doubao/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x doubao --cfg](/pl/mod/doubao/--cfg.md) | Zarządzaj elementami konfiguracji, takimi jak apikey i model |
| [x doubao --cur](/pl/mod/doubao/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
