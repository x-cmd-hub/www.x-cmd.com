---
url: /pl/mod/sd.md
---
# x sd

sd (search & displace) to narzędzie do wyszukiwania i zamieniania tekstu, które używa powszechnej składni wyrażeń regularnych, podobnie jak sed, ale skupia się na operacjach zamiany, dzięki czemu jest bardziej intuicyjne i czytelne.

Ten moduł głównie wykorzystuje fzf, aby interaktywnie podglądać zmiany w treści tekstu, umożliwiając dynamiczne obserwowanie efektów zmian wyrażeń. Dodaje także możliwość użycia sd bezpośrednio, bez instalacji.

W oknie podglądu fzf możesz użyć skrótu `ctrl-s`, aby wykorzystać diff i zobaczyć różnice kontekstowe w treści tekstu.

## Przykłady

Interaktywnie wyświetl efekty wyszukiwania i zamieniania tekstu wyrażeniem

```sh
x sd <test.txt
```

Podgląd zmian wprowadzonych w pliku test.txt za pomocą fzf

```sh
x sd --fzfapp test.txt
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x sd --fzfapp](/pl/mod/sd/--fzfapp.md) | Użycie fzf do udostępnienia interaktywnej aplikacji dla sd |
| [x sd --cmd](/pl/mod/sd/--cmd.md) | Bezpośrednie uruchomienie polecenia sd |
