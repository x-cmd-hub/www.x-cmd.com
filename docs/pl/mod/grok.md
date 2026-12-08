---
url: /pl/mod/grok.md
---
# x grok

Użyj modelu grok od xAI


::: tip
- Pobierz klucz API xAI: https://console.x.ai/team/default/api-keys
- W środowisku interaktywnym użyj `x grok init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Możesz też uruchomić polecenie `x grok --cfg apikey=<apikey>`, aby dodać klucz dostępu
- Ten moduł jest wciąż na etapie eksperymentu publicznego. W razie problemów śmiało zgłaszaj sprawę w issue
:::


## Przykłady

Test użycia modelu grok od xAI

```sh
@grok "What is the history of the Great Wall?"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x grok init](/pl/mod/grok/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x grok --cfg](/pl/mod/grok/--cfg.md) | Zarządzaj elementami konfiguracji, takimi jak apikey i model |
| [x grok --cur](/pl/mod/grok/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
| [x grok model](/pl/mod/grok/model.md) | Przeglądanie i zarządzanie modelami |
