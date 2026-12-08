---
url: /pl/mod/claude/usage.md
---
# x claude usage

Przeanalizuj zużycie tokenów i koszty

## Przykłady

Pokaż zużycie tokenów i koszty z ostatnich 7 dni

```sh
x claude usage
```

Pokaż zużycie tokenów i koszty od 2025-12-25 do teraz

```sh
x claude usage daily --start 2025-12-25
```

Pokaż zużycie tokenów i koszty pogrupowane według projektów

```sh
x claude usage projects
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claude usage daily](#x-claude-usage-daily) | Dzienne zużycie tokenów i koszty |
| [x claude usage monthly](#x-claude-usage-monthly) | Miesięczne zużycie tokenów i koszty |
| [x claude usage projects](#x-claude-usage-projects) | Zużycie tokenów i koszty według projektów |


### x claude usage daily

Dzienne zużycie tokenów i koszty


- **Użycie**:

```sh
x claude usage daily [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--start` |  | Data rozpoczęcia |
| `--end` |  | Data zakończenia |


### x claude usage monthly

Miesięczne zużycie tokenów i koszty


- **Użycie**:

```sh
x claude usage monthly [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--start` |  | Miesiąc początkowy |
| `--end` |  | Miesiec końcowy |


### x claude usage projects

Zużycie tokenów i koszty według projektów


- **Użycie**:

```sh
x claude usage projects
```