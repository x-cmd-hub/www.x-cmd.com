---
url: /pl/mod/git.md
---
# x git

Rozszerzony moduł dla rozproszonego systemu kontroli wersji Git.

Zapewnia rozszerzone funkcje zarządzania gałęziami, konfiguracją,

częściowymi repozytoriami, operacjami synchronizacji oraz integrację

z platformami GitHub/GitLab.



**Kluczowe funkcje:**
- Szybkie klonowanie: obsługa skrótów :gh/:gt/:gl i autouzupełnianie właściciela
- Ulepszenia gałęzi: szybkie tworzenie, kopiowanie i usuwanie gałęzi
- Częściowe repozytorium: zarządzanie sparse-checkout dla dużych repozytoriów
- Operacje wsadowe: wykonywanie push/pull/track w wielu repozytoriach
- Dostawcy usług: konfiguracja proxy zoptymalizowana dla sieci chińskiej


::: tip **Skróty klonowania:**
- `x git clone :gh/user/repo` → sklonuj repozytorium z GitHuba
- `x git clone :gt/user/repo` → sklonuj repozytorium z Gitee
- `x git clone repo` → sklonuj z domyślnym właścicielem



**cl a clone:**
- `cl`: lekkie klonowanie, pomija duże pliki LFS, dobre do szybkiego przeglądania
- `clone`: pełne klonowanie ze wszystkimi opcjami, po klonowaniu automatycznie stosuje gitconfig



**Popularne skróty:**
- `x git a` = `git add .`
- `x git ac "msg"` = `git add . && git commit -m`
- `x git ss` = `git status -s`
- `x git ci` = ulepszona komenda commit
- `x git pp` = `git pull && git push`
:::


## Przykłady

Przykład: sklonuj repozytorium z GitHuba (używając skrótu :gh)

```sh
x git clone :gh/x-cmd/x-cmd
```

Przykład: sklonuj repozytorium z Gitee (używając skrótu :gt)

```sh
x git clone :gt/x-cmd/x-cmd
```

Przykład: lekkie klonowanie, pomija duże pliki LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

Przykład: pokaż stan drzewa roboczego

```sh
x git status
```

Przykład: dodaj wszystkie pliki i zatwierdź

```sh
x git a && x git ac 'fix: bug'
```

Przykład: wypisz wszystkie gałęzie

```sh
x git branch ls
```

Przykład: klonowanie rzadkie, pobiera tylko katalog najwyższego poziomu

```sh
x git part clone :gh/x-cmd/x-cmd
```

Przykład: skonfiguruj proxy dla optymalizacji sieci w Chinach

```sh
x git sp setup localhost:9999
```
## Wprowadzenie



Moduł git jest zbudowany na podstawie polecenia git i ma na celu wzbogacenie możliwości, poprawiając wrażenia użytkownika podczas pracy z gitem w wierszu poleceń.


- **Kompatybilność**: moduł git dziedziczy sposób użycia polecenia git, dzięki czemu pozostaje zgodny z natywnym systemem poleceń git.
- **Wygoda**: oferuje dodatkowe, opakowane polecenia zaprojektowane z myślą o prostocie i czytelności, a w połączeniu z funkcją autouzupełniania interaktywnego terminala pozwala łatwo wykonywać typowe, złożone operacje i pobierać informacje.

## Użycie

```sh
x git [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | rozszerza komendę `git` i jej opcje |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-C` &lt;path&gt; |  | uruchom tak, jakby git uruchomiono w podanej ścieżce |
| `-c` &lt;name=value&gt; |  | przekaż parametry konfiguracji do polecenia |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--paginate`, `-p` | przekieruj wyjście do pagera |
| `--no-pager`, `-P` | nie przekierowuj wyjścia do pagera |
| `--no-replace-objects` | nie używaj refów zastępczych do podmiany obiektów git |
| `--bare` | użyj $PWD jako repozytorium |
| `--version` | pokaż informacje o wersji |
| `--man-path` | wypisz manpath stron podręcznika tej wersji Gita i zakończ |
| `--info-path` | wypisz ścieżkę zainstalowanych plików info i zakończ |
| `--help`, `-h` | pokaż komunikat pomocy |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x git sp](/pl/mod/git/sp.md) | Głównie w celu optymalizacji dostępu do Bitbucket, Codeberg, GitHub i GitLab w Chinach, w tym konfiguracji krótkich nazw i proxy |
| [x git b](/pl/mod/git/b.md) | Ulepszony menedżer gałęzi |
| [x git cfg](/pl/mod/git/cfg.md) | menedżer konfiguracji git |
| [x git part](/pl/mod/git/part.md) | zarządzanie częściowymi repozytoriami |
| [x git si](/pl/mod/git/si.md) | zatwierdź i wypchnij |
| [x git ci](/pl/mod/git/ci.md) | zapisuj zmiany w repozytorium z opcjonalną wiadomością commita wygenerowaną przez AI |
| [x git co](/pl/mod/git/co.md) | Przełącz gałąź lub przywróć pliki drzewa roboczego |
| [x git cl](/pl/mod/git/cl.md) | Lekkie klonowanie, pomija duże pliki LFS (GIT_LFS_SKIP_SMUDGE=1) |
| [x git clone](/pl/mod/git/clone.md) | Pełne klonowanie ze wszystkimi opcjami, po klonowaniu automatycznie stosuje gitconfig |
| [x git a](/pl/mod/git/a.md) | skrót dla `git add`. Dodaje zawartość plików do indeksu |
| [x git ac](/pl/mod/git/ac.md) | skrót dla `git add . && git commit -m` |
| [x git ss](/pl/mod/git/ss.md) | skrót dla `git status -s`. Wyświetla stan drzewa roboczego w krótkim formacie |
| [x git s](/pl/mod/git/s.md) | pokaż stan drzewa roboczego (domyślna podkomenda) |
| [x git sm](/pl/mod/git/sm.md) | skrót dla `git submodule`. Inicjuje, aktualizuje lub sprawdza submodyuły |
| [x git st](/pl/mod/git/st.md) | skrót dla `git subtree`. Menedżer referencji poddrzew |
| [x git pullr](/pl/mod/git/pullr.md) | zaktualizuj repozytorium lokalne, aby pozostało zsynchronizowane ze zdalnym |
| [x git pushr](/pl/mod/git/pushr.md) | wyślij zmiany repozytorium lokalnego do wskazanego zdalnego repozytorium |
| [x git sy](/pl/mod/git/sy.md) | operacja synchronizacji git |
| [x git last](/pl/mod/git/last.md) | pokaż najnowsze informacje z dziennika |
| [x git unadd](/pl/mod/git/unadd.md) | zresetuj bieżący HEAD do wskazanego stanu |
| [x git is](/pl/mod/git/is.md) | oceń stan git |
| [x git meta](/pl/mod/git/meta.md) | pobieracz metainformacji git |
| [x git rootout](/pl/mod/git/rootout.md) | usuń wskazany plik i całą jego historię git |
| [x git track](/pl/mod/git/track.md) | śledź i połącz zdalną gałąź |
| [x git update](/pl/mod/git/update.md) | pobierz lub sklonuj zdalne repozytorium |
| [x git backup](/pl/mod/git/backup.md) | wykonaj kopię zapasową bieżącego repozytorium do innego |
| [x git all](/pl/mod/git/all.md) | operacje wsadowe git |
| [x git pupu](/pl/mod/git/pupu.md) | git pull i git push |
| [x git push](/pl/mod/git/push.md) | wyślij gałąź |
| [x git pull](/pl/mod/git/pull.md) | pobierz bieżącą gałąź |
| [x git c](/pl/mod/git/c.md) | zarządzanie współpracownikami w bieżącym repozytorium |
| [x git i](/pl/mod/git/i.md) | zarządzanie issue w bieżącym repozytorium |
| [x git pr](/pl/mod/git/pr.md) | zarządzanie PR w bieżącym repozytorium |
| [x git info](/pl/mod/git/info.md) | pokaż informacje o bieżącym repozytorium |
| [x git lz](/pl/mod/git/lz.md) | użyj interfejsu graficznego lazygit do commitowania, scalania, wypychania, przeglądania lub przełączania gałęzi |
