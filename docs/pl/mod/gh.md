---
url: /pl/mod/gh.md
---
# x gh

Zarządzaj pracą w GitHubie z wiersza poleceń


::: tip Uzyskanie tokenu dostępu GitHub: https://github.com/settings/tokens
- W środowisku interaktywnym można użyć `x gh init` do zainicjowania konfiguracji. Konfiguracja zostanie zapisana lokalnie.
- Można też uruchomić polecenie `x gh --cfg token=<token>`, aby dodać token dostępu
:::


## Przykłady

Pobierz informacje o bieżącym użytkowniku

```sh
x gh user info
```

Interaktywny interfejs do wyświetlania repozytoriów bieżącego użytkownika

```sh
x gh repo app
```
## Wprowadzenie



Moduł gh to lekki i wydajny sposób zarządzania przepływami pracy w GitHubie, opracowany przez zespół x-cmd poprzez opakowanie modułu GitHub CLI przy użyciu Shella i AWK oraz wykorzystanie API GitHuba.


- Jako jeden z modułów w ekosystemie x-cmd, moduł gh oferuje funkcje gotowe do użycia i przyjazne autouzupełnianie w wierszu poleceń.
- Projekt poleceń modułu gh jest zgodny z zasadami x-cmd CLI, dzięki czemu współgra z innymi narzędziami x-cmd CLI.
- Dzięki wykorzystaniu systemu TUI x-cmd zapewnia spójny i przyjazny interfejs interaktywny w wierszu poleceń.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo](/pl/mod/gh/repo.md) | zarządzanie repozytoriami |
| [x gh issue](/pl/mod/gh/issue.md) | zarządzanie zgłoszeniami w repozytorium |
| [x gh pr](/pl/mod/gh/pr.md) | zarządzanie pull request w repozytorium |
| [x gh action](/pl/mod/gh/action.md) | zarządzanie GitHub Actions |
| [x gh readme](/pl/mod/gh/readme.md) | Pobierz readme |
| [x gh codeurl](/pl/mod/gh/codeurl.md) | Pobierz adres URL źródła GitHub |
| [x gh anyrun](/pl/mod/gh/anyrun.md) | Uruchamianie skryptów bez serwera przez GitHub Actions |
| [x gh package](/pl/mod/gh/package.md) | zarządzanie GitHub Packages |
| [x gh secret](/pl/mod/gh/secret.md) | zarządzanie GitHub Secrets |
| [x gh user](/pl/mod/gh/user.md) | zarządzanie użytkownikami |
| [x gh org](/pl/mod/gh/org.md) | zarządzanie organizacjami |
| [x gh team](/pl/mod/gh/team.md) | zarządzanie zespołami |
| [x gh ddgo](/pl/mod/gh/ddgo.md) | Szukaj informacji związanych z GitHubem za pomocą DuckDuckGo |
| [x gh ddgoai](/pl/mod/gh/ddgoai.md) | Szukaj i streszczaj informacje związane z GitHubem za pomocą DuckDuckGo i modułu AI |
| [x gh browse](/pl/mod/gh/browse.md) | Otwórz źródła GitHub w przeglądarce internetowej |
| [x gh avatar](/pl/mod/gh/avatar.md) | zarządzanie książką adresową użytkowników |
| [x gh init](/pl/mod/gh/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x gh wf](/pl/mod/gh/wf.md) | skrót dla `x gh action workflow` |
| [x gh run](/pl/mod/gh/run.md) | skrót dla `x gh action run` |
| [x gh art](/pl/mod/gh/art.md) | skrót dla `x gh action artifact` |
| [x gh notification](/pl/mod/gh/notification.md) | zarządzanie powiadomieniami |
| [x gh cl](/pl/mod/gh/cl.md) | skrót dla `x gh repo clone` |
| [x gh search](/pl/mod/gh/search.md) | szukaj repozytoriów i tematów |
