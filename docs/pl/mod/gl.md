---
url: /pl/mod/gl.md
---
# x gl

Zarządzanie pracą w GitLabie z wiersza poleceń


::: tip Pobierz token dostępu GitLab: https://gitlab.com/-/profile/personal_access_tokens
- W trybie interaktywnym użyj `x gl --init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x gl --cfg token=<token>`, aby dodać token dostępu.
:::


## Użycie

```sh
x gl [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Ścieżka do pliku konfiguracji używana przez bieżące polecenie |
| `--profile` &lt;name&gt; |  | Nazwa profilu konfiguracji używana przez bieżące polecenie |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--cur` | Zarządzanie wartościami domyślnymi bieżącej sesji |
| `--cfg` | Zarządzanie konfiguracją gl |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl repo](/pl/mod/gl/repo.md) | Zarządzanie repozytoriami |
| [x gl issue](/pl/mod/gl/issue.md) | Zarządzanie zgłoszeniami |
| [x gl user](/pl/mod/gl/user.md) | Zarządzanie użytkownikami |
| [x gl group](/pl/mod/gl/group.md) | Zarządzanie grupami |
| [x gl deploy](/pl/mod/gl/deploy.md) | Zarządzanie wdrożeniami |
| [x gl snippet](/pl/mod/gl/snippet.md) | Zarządzanie fragmentami kodu |
| [x gl subgroup](/pl/mod/gl/subgroup.md) | Zarządzanie podgrupami |
| [x gl avatar](/pl/mod/gl/avatar.md) | Zarządzanie książką adresową użytkowników |
| [x gl codeurl](/pl/mod/gl/codeurl.md) | Pobierz źródłowy URL GitLab |
| [x gl init](/pl/mod/gl/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x gl cl](/pl/mod/gl/cl.md) | skrót dla `x gl repo clone` |
| [x gl ddgo](/pl/mod/gl/ddgo.md) | Przeszukaj informacje związane z GitLab za pomocą DuckDuckGo |
| [x gl mr](/pl/mod/gl/mr.md) | skrót dla `x gl repo mr` |
