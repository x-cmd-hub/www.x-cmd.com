---
url: /pl/mod/pixi.md
---
# x pixi

Pixi to wieloplatformowy, wielojęzyczny menedżer pakietów i narzędzie do obsługi przepływów pracy oparte na ekosystemie conda. Jego oficjalna strona to https://prefix.dev/

Ten moduł najpierw próbuje użyć dowolnej dostępnej instalacji PixiJS w bieżącym środowisku. Jeśli żadna nie zostanie znaleziona, automatycznie uruchamia `x pixi --install`, aby ją zainstalować i aktywować.

Ten moduł jest przede wszystkim zaprojektowany tak, aby optymalizować wrażenia użytkownika podczas instalowania i używania Pixi, na przykład przez korzystanie z lustra Pixi na Codebergu, co poprawia pobieranie dla użytkowników w Chinach.

Ponadto wprowadza polecenie `la` do interaktywnego wyszukiwania i podglądania instalowalnych pakietów Pixi oraz oferuje polecenia w stylu x-cmd, takie jak `use` i `unuse`, do zarządzania pakietami globalnymi w środowisku bieżącego użytkownika.

## Przykłady

Instalowanie powłoki fish i jq w środowisku użytkownika. Równoważne `pixi global install fish jq`

```sh
x pixi use fish jq
```

Wypisuje pakiety i zależności w środowisku użytkownika.

```sh
x pixi use ls
```

Używa interaktywnej aplikacji do wyszukiwania wszystkich dostępnych pakietów

```sh
x pixi
```

Globalnie instaluje polecenie yq za pomocą pixi

```sh
x pixi g install yq
```

Aktywuje pixi w bieżącym środowisku użytkownika.

```sh
x pixi --activate
```

Aktywuje pixi w bieżącym środowisku użytkownika.

```sh
x pixi --deactivate
```

Instaluje pixi (domyślnie najnowsza wersja)

```sh
x pixi --upgrade
```

Instaluje pixi (domyślnie najnowsza wersja)

```sh
x pixi --install
```
## Wprowadzenie



Moduł `x pixi` to rozszerzone narzędzie dla poleceń pixi, zaimplementowane przez zespół x-cmd w posix shell. Optymalizuje sposób instalowania i używania poleceń pixi w następujący sposób:
1. Zapewnia autouzupełnianie dla advise. Użytkownikom w Chinach oferujemy też zlokalizowaną wersję advise.
2. Użytkownikom w Chinach, ze względu na problemy z dostępem do GitHuba, udostępniamy mirror na platformie Codeberg, aby szybciej pobierać i instalować pixi.
3. Zapewnia wyszukiwanie w dokumentacji. Obsługuje wyszukiwanie treści dokumentacji na stronie pixi.sh z poziomu wiersza poleceń, dzięki czemu szybko znajdziesz potrzebną dokumentację poleceń pixi.
4. Zapewnia polecenie `la`. W środowisku interaktywnym używa `fzf` jako interfejsu, pomagając ci szybko znaleźć potrzebne oprogramowanie i podejrzeć jego informacje.



## prefix-dev/pixi



[`pixi`](https://github.com/prefix-dev/pixi) to narzędzie do zarządzania pakietami i przepływami pracy, napisane w Rust przez [zespół prefix-dev](https://github.com/prefix-dev). Potrafi pobierać i instalować różne narzędzia programistyczne (takie jak Python, Git, Vim, jq) oraz zarządzać środowiskami projektu, zależnościami, zadaniami i nie tylko.



Zbudowany na ekosystemie Conda, `pixi` jest zgodny zarówno z ekosystemem Conda, jak i PyPI. W porównaniu z Conda `pixi` jest kompilowany do jednego pliku wykonywalnego, co daje szybsze rozwiązywanie zależności i instalowanie pakietów, mniejsze zużycie pamięci oraz bardziej kompleksowe możliwości zarządzania projektem. To świetny wybór dla użytkowników Conda szukających lekkiego i wydajnego rozwiązania.

## Użycie

```sh
x pixi [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | rozszerza podpolecenie lub opcje `pixi` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pixi unuse](/pl/mod/pixi/unuse.md) | Odinstalowanie pakietu oprogramowania w środowisku użytkownika. Równoważne `x pixi use rm` lub `pixi global uninstall`. |
| [x pixi use](/pl/mod/pixi/use.md) | Zarządzanie pakietami oprogramowania w środowisku użytkownika. Domyślnie jest równoważne uruchomieniu `x pixi use add <pkg> [pkg...]` lub `pixi global install <pkg> [pkg...]`. |
| [x pixi --install](/pl/mod/pixi/--install.md) | Zainstaluj określoną wersję pixi |
| [x pixi --uninstall](/pl/mod/pixi/--uninstall.md) | Odinstaluje pixi i usuwa powiązane dane (katalog .pixi w katalogu HOME). |
| [x pixi --activate](/pl/mod/pixi/--activate.md) | Aktywuje pixi, dzięki czemu globalnie zainstalowane oprogramowanie można uruchamiać bezpośrednio |
| [x pixi --deactivate](/pl/mod/pixi/--deactivate.md) | Gdy pixi jest dezaktywowane, nowo uruchomiona powłoka nie załaduje automatycznie zmiennych środowiskowych pixi, takich jak PATH. Oznacza to, że oprogramowanie zainstalowane globalnie przez pixi będzie niedostępne. |
| [x pixi --upgrade](/pl/mod/pixi/--upgrade.md) | Aktualizuje pixi do najnowszej wersji. |
| [x pixi la](/pl/mod/pixi/la.md) | Wypisuje pakiety obsługiwane przez pixi |
| [x pixi ddgo](/pl/mod/pixi/ddgo.md) | Przeszukuje witrynę pixi.sh w poszukiwaniu wskazanej treści |
| [x pixi --](/pl/mod/pixi/--.md) | Uruchamia polecenie pixi bezpośrednio |
