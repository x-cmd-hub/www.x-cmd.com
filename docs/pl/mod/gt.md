---
url: /pl/mod/gt.md
---
# x gt

Zarządzaj pracą w Gitee z wiersza poleceń


::: tip Pobierz token dostępu Gitee: https://gitee.com/profile/personal_access_tokens
- W trybie interaktywnym użyj `x gt init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x gt --cfg token=<token>`, aby dodać token dostępu.
:::


## Przykłady

Pobierz informacje o bieżącym użytkowniku

```sh
x gt user info
```

Interaktywny interfejs do wyświetlania repozytoriów bieżącego użytkownika

```sh
x gt repo ls
```

Prześlij plik jako załącznik wydania

```sh
x gt repo release attachment upload --repo <owner>/<repo> --release_id <release_id> <file_path>
```
## Wprowadzenie



Moduł gt to lekki i wydajny sposób zarządzania przepływami pracy w Gitee, opracowany przez zespół x-cmd poprzez opakowanie modułu Gitee CLI przy użyciu Shella i AWK oraz wykorzystanie API Gitee.


- Jako jeden z modułów w ekosystemie x-cmd, moduł gt oferuje funkcje gotowe do użycia i przyjazne autouzupełnianie w wierszu poleceń.
- Projekt poleceń modułu gt jest zgodny z zasadami x-cmd CLI, dzięki czemu współgra z innymi narzędziami x-cmd CLI.
- Dzięki wykorzystaniu systemu TUI x-cmd zapewnia spójny i przyjazny interfejs interaktywny w wierszu poleceń.

## Użycie

```sh
x gt [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Ścieżka pliku konfiguracji używanego przez bieżące polecenie |
| `--profile` &lt;name&gt; |  | Nazwa profilu konfiguracji używanego przez bieżące polecenie |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--cur` | Zarządzanie wartościami domyślnymi bieżącej sesji |
| `--cfg` | Zarządzanie konfiguracją gt |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo](/pl/mod/gt/repo.md) | Zarządzanie repozytoriami |
| [x gt user](/pl/mod/gt/user.md) | Zarządzanie użytkownikami |
| [x gt org](/pl/mod/gt/org.md) | Zarządzanie organizacjami |
| [x gt enterprise](/pl/mod/gt/enterprise.md) | Zarządzanie przedsiębiorstwami |
| [x gt issue](/pl/mod/gt/issue.md) | Zarządzanie zgłoszeniami |
| [x gt pr](/pl/mod/gt/pr.md) | Zarządzanie pull requestami |
| [x gt notification](/pl/mod/gt/notification.md) | Zarządzanie powiadomieniami |
| [x gt codeurl](/pl/mod/gt/codeurl.md) | Pobierz adres URL źródła Gitee |
| [x gt avatar](/pl/mod/gt/avatar.md) | Zarządzanie książką adresową użytkownika |
| [x gt init](/pl/mod/gt/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x gt cl](/pl/mod/gt/cl.md) | Skrót dla `x gt repo clone` |
