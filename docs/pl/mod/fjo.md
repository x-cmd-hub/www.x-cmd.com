---
url: /pl/mod/fjo.md
---
# x fjo

Zarządzanie pracą forgejo z wiersza poleceń


::: tip W środowisku interaktywnym użyj `x fjo init`, aby zainicjować konfigurację, która zostanie zapisana lokalnie
Można także wykonać polecenie `x fjo --cfg token=<token>`, aby dodać token dostępu
:::


## Użycie

```sh
x fjo [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Ścieżka pliku konfiguracyjnego używanego przez bieżące polecenie |
| `--profile` &lt;name&gt; |  | Nazwa profilu konfiguracji używanego przez bieżące polecenie |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--cur` | Zarządzanie wartościami domyślnymi bieżącej sesji |
| `--cfg` | Zarządzanie konfiguracją fjo |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x fjo repo](/pl/mod/fjo/repo.md) | Zarządzanie repozytoriami |
| [x fjo issue](/pl/mod/fjo/issue.md) | Zarządzanie zgłoszeniami repozytorium |
| [x fjo user](/pl/mod/fjo/user.md) | Zarządzanie użytkownikami |
| [x fjo org](/pl/mod/fjo/org.md) | Zarządzanie organizacjami |
| [x fjo team](/pl/mod/fjo/team.md) | Zarządzanie zespołami |
| [x fjo notification](/pl/mod/fjo/notification.md) | Zarządzanie powiadomieniami |
| [x fjo avatar](/pl/mod/fjo/avatar.md) | Zarządzanie książką adresową użytkownika |
| [x fjo init](/pl/mod/fjo/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x fjo cl](/pl/mod/fjo/cl.md) | skrót dla `x fjo repo clone` |
| [x fjo pr](/pl/mod/fjo/pr.md) | Zarządzanie pull request repozytorium |
