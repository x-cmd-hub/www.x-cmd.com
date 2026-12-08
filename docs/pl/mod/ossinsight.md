---
url: /pl/mod/ossinsight.md
---
# x ossinsight

CLI ossinsight


::: tip OSSInsight dostarcza informacji o projektach open source na GitHubie.
Baza API: https://api.ossinsight.io/v1
- Użyj `x ossinsight trend ls`, aby pobrać popularne repozytoria
- Użyj `x ossinsight collection ls`, aby wypisać kolekcje
- Użyj `x ossinsight stargazer ls <repo>`, aby pobrać statystyki gwiazdek
:::


## Przykłady

Wypisz wszystkie kolekcje (domyślna tabela interaktywna)

```sh
x ossinsight collection ls
```

Wypisz popularne kolekcje

```sh
x ossinsight collection hot
```

Pobierz ranking repozytoriów kolekcji

```sh
x ossinsight collection ranking <id> --type stars
```

Wypisz repozytoria kolekcji

```sh
x ossinsight collection repos <id>
```

Wypisz popularne repozytoria (domyślna tabela interaktywna)

```sh
x ossinsight trend ls
```

Pobierz popularne repozytoria za 7 dni

```sh
x ossinsight trend ls --period 7d
```

Filtruj według języka Python

```sh
x ossinsight trend ls --language python
```

Pobierz listę gwiazdek repozytorium

```sh
x ossinsight stargazer ls <owner/repo>
```

Pobierz rozkład gwiazdek według krajów

```sh
x ossinsight stargazer countries <owner/repo>
```

Pobierz trend historii gwiazdek

```sh
x ossinsight stargazer history <owner/repo>
```

Pobierz rozkład gwiazdek według organizacji

```sh
x ossinsight stargazer orgs <owner/repo>
```

Wypisz autorów issues

```sh
x ossinsight issue ls <owner/repo>
```

Pobierz rozkład autorów issues według krajów

```sh
x ossinsight issue countries <owner/repo>
```

Pobierz historię tworzenia issues

```sh
x ossinsight issue history <owner/repo>
```

Pobierz rozkład autorów issues według organizacji

```sh
x ossinsight issue orgs <owner/repo>
```

Wypisz autorów PR

```sh
x ossinsight pr ls <owner/repo>
```

Pobierz rozkład autorów PR według krajów

```sh
x ossinsight pr countries <owner/repo>
```

Pobierz historię tworzenia PR

```sh
x ossinsight pr history <owner/repo>
```

Pobierz rozkład autorów PR według organizacji

```sh
x ossinsight pr orgs <owner/repo>
```

Pokaż bieżącą konfigurację

```sh
x ossinsight cfg ls
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ossinsight cfg](/pl/mod/ossinsight/cfg.md) | Zarządzanie konfiguracją modułu ossinsight |
| [x ossinsight collection](/pl/mod/ossinsight/collection.md) | Pobierz dane kolekcji |
| [x ossinsight trend](/pl/mod/ossinsight/trend.md) | Pobierz popularne repozytoria |
| [x ossinsight stargazer](/pl/mod/ossinsight/stargazer.md) | Pobierz dane gwiazdek repozytorium |
| [x ossinsight issue](/pl/mod/ossinsight/issue.md) | Pobierz dane autorów issues repozytorium |
| [x ossinsight pr](/pl/mod/ossinsight/pr.md) | Pobierz dane autorów PR repozytorium |
