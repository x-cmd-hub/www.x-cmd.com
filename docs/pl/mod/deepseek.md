---
url: /pl/mod/deepseek.md
---
# x deepseek

Używaj modelu AI DeepSeek


::: tip
- Pobierz klucz API DeepSeek: https://platform.deepseek.com/api-keys
- W środowisku interaktywnym użyj `x deepseek init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x deepseek --cfg apikey=<apikey>`, aby dodać klucz dostępu.
:::


## Przykłady

Przetestuj użycie modelu DeepSeek V3

```sh
@ds "What is the history of the Great Wall?"
```

Przetestuj użycie modelu rozumowania DeepSeek

```sh
@ds --model deepseek-reasoner "How many Rs are there in the word strawberry?"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x deepseek init](/pl/mod/deepseek/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x deepseek --cfg](/pl/mod/deepseek/--cfg.md) | Zarządzanie elementami konfiguracji, takimi jak apikey i model |
| [x deepseek --cur](/pl/mod/deepseek/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
| [x deepseek b](/pl/mod/deepseek/b.md) | Pobierz aktualne saldo użytkownika |
