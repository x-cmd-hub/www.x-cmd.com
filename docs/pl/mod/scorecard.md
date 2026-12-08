---
url: /pl/mod/scorecard.md
---
# x scorecard

OpenSSF Scorecard to projekt opracowany przez Open Source Security Foundation (OpenSSF), który automatyzuje ocenę bezpieczeństwa i zgodności z najlepszymi praktykami projektów open source.

Moduł `x scorecard` stara się zamknąć usługę API scorecard.dev w prostsze polecenia, aby pomóc programistom i użytkownikom lepiej wykorzystywać Scorecard do identyfikacji potencjalnych zagrożeń bezpieczeństwa.


::: tip
Uruchomienie `x scorecard help` wyświetla pomoc dla polecenia scorecard
:::


## Przykłady

Wyświetl OpenSSF Scorecard dla projektu github.com/ossf/scorecard

```sh
x scorecard info github.com/ossf/scorecard
```

Wyszukaj projekty open source wspierane przez OpenSSF Scorecard

```sh
x scorecard search
```

Otwórz raport OpenSSF Scorecard dla projektu github.com/ossf/scorecard

```sh
x scorecard open github.com/ossf/scorecard
```

## Użycie

```sh
x scorecard [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | rozszerza podpolecenie lub opcje `scorecard` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x scorecard info](/pl/mod/scorecard/info.md) | Wyświetl OpenSSF Scorecard dla oprogramowania open source |
| [x scorecard search](/pl/mod/scorecard/search.md) | Wyszukaj projekty open source wspierane przez OpenSSF Scorecard |
| [x scorecard open](/pl/mod/scorecard/open.md) | Otwórz raport OpenSSF Scorecard dla wskazanego projektu |
| [x scorecard update](/pl/mod/scorecard/update.md) | Zaktualizuj lokalne dane indeksu scorecard |
