---
url: /pl/mod/cb.md
---
# x cb

Twój towarzysz wiersza poleceń dla Codeberg.


::: tip Pobierz token dostępu Codeberg: https://codeberg.org/user/settings/applications
- W środowisku interaktywnym użyj `x cb init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x cb --cfg token=<token>`, aby dodać token dostępu.
:::


## Użycie

```sh
x cb [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Ścieżka do pliku konfiguracyjnego używanego przez bieżące polecenie |
| `--profile` &lt;name&gt; |  | Nazwa profilu konfiguracji używanego przez bieżące polecenie |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--cur` | Zarządzanie wartościami domyślnymi bieżącej sesji |
| `--cfg` | Zarządzanie konfiguracją cb |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cb ddgo](/pl/mod/cb/ddgo.md) | Szukaj w Duckduckgo informacji o codeberg.org za pomocą słów kluczowych |
| [x cb repo](/pl/mod/cb/repo.md) | Zarządzanie repozytoriami |
| [x cb issue](/pl/mod/cb/issue.md) | Zarządzanie zgłoszeniami repozytorium |
| [x cb user](/pl/mod/cb/user.md) | Zarządzanie użytkownikami |
| [x cb org](/pl/mod/cb/org.md) | Zarządzanie organizacjami |
| [x cb team](/pl/mod/cb/team.md) | Zarządzanie zespołami |
| [x cb notification](/pl/mod/cb/notification.md) | Zarządzanie powiadomieniami |
| [x cb codeurl](/pl/mod/cb/codeurl.md) | Pobierz adres URL źródła Codeberg |
| [x cb avatar](/pl/mod/cb/avatar.md) | Zarządzanie książką adresową użytkowników |
| [x cb init](/pl/mod/cb/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x cb cl](/pl/mod/cb/cl.md) | skrót dla `x cb repo clone` |
| [x cb pr](/pl/mod/cb/pr.md) | Zarządzanie pull request repozytorium |
