---
url: /pl/mod/tea.md
---
# x tea

Zarządzanie gitea z wiersza poleceń


::: tip Uzyskanie tokenu dostępu gitea: https://gitea.com/user/settings/applications
- W środowisku interaktywnym można użyć `x tea init` do zainicjowania konfiguracji. Konfiguracja zostanie zapisana lokalnie.
- Można także uruchomić polecenie `x tea --cfg token=<token>`, aby dodać token dostępu.
:::


## Użycie

```sh
x tea [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Ścieżka pliku konfiguracyjnego używanego przez bieżące polecenie |
| `--profile` &lt;name&gt; |  | Nazwa profilu konfiguracji używanego przez bieżące polecenie |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--cur` | zarządzanie wartościami domyślnymi bieżącej sesji |
| `--cfg` | zarządzanie konfiguracją tea |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tea ddgo](/pl/mod/tea/ddgo.md) | Szukaj w Duckduckgo informacji o gitea.com według słów kluczowych |
| [x tea repo](/pl/mod/tea/repo.md) | zarządzanie repozytoriami |
| [x tea issue](/pl/mod/tea/issue.md) | zarządzanie zgłoszeniami w repozytorium |
| [x tea user](/pl/mod/tea/user.md) | zarządzanie użytkownikami |
| [x tea org](/pl/mod/tea/org.md) | zarządzanie organizacjami |
| [x tea team](/pl/mod/tea/team.md) | zarządzanie zespołami |
| [x tea notification](/pl/mod/tea/notification.md) | zarządzanie powiadomieniami |
| [x tea avatar](/pl/mod/tea/avatar.md) | zarządzanie książką adresową użytkowników |
| [x tea init](/pl/mod/tea/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x tea cl](/pl/mod/tea/cl.md) | skrót dla `x tea repo clone` |
