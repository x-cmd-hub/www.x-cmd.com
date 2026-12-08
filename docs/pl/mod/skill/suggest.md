---
url: /pl/mod/skill/suggest.md
---
# x skill suggest

Zalecaj odpowiednie skills na podstawie kontekstu projektu


::: tip Odczytuje pliki kontekstu projektu → pobiera listę włączonych skills →
pobiera listę wszystkich dostępnych skills → AI zaleca pasujące skills.

Wymaga zainstalowania odpowiedniego agenta.
:::


## Użycie

```sh
x skill suggest [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--agent` |  | Określ typ agenta AI |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--app` | Interaktywny wybór i zastosowanie |
| `--print` | Wypisz tylko listę rekomendacji |
| `--auto` | Automatycznie zastosuj wszystkie rekomendacje |
| `--fit` | Pobierz ścieżkę pliku konfiguracji bieżącego agenta |
