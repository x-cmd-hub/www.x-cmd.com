---
url: /pl/mod/gh/anyrun.md
---
# x gh anyrun

Uruchamianie skryptów bez serwera przez GitHub Actions


::: info Pierwszy krok (raz dla każdego repozytorium): `x gh anyrun init -r <owner/repo>`
Wysyła workflow do repozytorium; należy to zrobić przed pierwszym uruchomieniem `run`.
:::

::: info Skrypty lokalne są uruchamiane na podstawie rozszerzenia: `.sh` → bash, `.py` → python3, `.js`/`.ts` → bun.
Przed poleceniami w tekście użyj `--`. `run` czeka i wypisuje `output.log`; `wait` używaj tylko z Run ID.

Po zaktualizowaniu szablonu workflow uruchom ponownie `init`.
:::

::: tip Przydaje się przy zadaniach jednorazowych, sprawdzaniu sieci wychodzącej lub skryptach, których nie chcesz uruchamiać lokalnie.
Runner to ubuntu-latest z bash, python3 i bun; wszystko inne zainstaluj wewnątrz skryptu.
:::


## Przykłady

Przykład: jednorazowa konfiguracja workflow dla repozytorium

```sh
x gh anyrun init -r <owner/repo>
```

Przykład: uruchom wbudowane polecenie powłoki i wypisz wynik

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Przykład: uruchomienie potoku na czystym runnerze Ubuntu

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Przykład: wgrać i uruchomić lokalny skrypt powłoki

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Przykład: uruchomienie lokalnego skryptu Python za pomocą python3

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Przykład: uruchomienie lokalnego pliku TypeScript za pomocą bun

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Scenariusz: uruchomienie przy użyciu workflow z gałęzi dev

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

Scenariusz: oczekiwanie na odłączone uruchomienie i wypisanie wyniku

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh anyrun init](#x-gh-anyrun-init) | Zainicjuj przepływ pracy anyrun w repozytorium |
| [x gh anyrun run](#x-gh-anyrun-run) | Uruchom skrypt na GitHub Actions |
| [x gh anyrun wait](#x-gh-anyrun-wait) | Poczekaj na zakończenie uruchomienia przepływu pracy |


### x gh anyrun init

Zainicjuj przepływ pracy anyrun w repozytorium



::: info Wysyła `.github/workflows/x-cmd-gh-anyrun.yml` do docelowego repozytorium.
Każde repozytorium wymaga tego tylko raz; po zaktualizowaniu szablonu workflow w x-cmd uruchom ponownie `init`.
:::


- **Przykłady**:

Przykład: jednorazowa konfiguracja repozytorium

```sh
x gh anyrun init -r <owner/repo>
```

Przykład: wgraj przepływ pracy do wskazanej gałęzi

```sh
x gh anyrun init -r <owner/repo> --branch dev
```

Scenariusz: ponowne wysłanie po zaktualizowaniu szablonu workflow anyrun

```sh
x gh anyrun init -r <owner/repo> --message "ci: refresh anyrun workflow"
```

- **Użycie**:

```sh
x gh anyrun init
```

### x gh anyrun run

Uruchom skrypt na GitHub Actions



::: info Pierwszy krok (raz na repozytorium): `x gh anyrun init -r <owner/repo>`
Wymagane przed pierwszym uruchomieniem `run` w tym repozytorium.
:::

::: info Skrypty lokalne są uruchamiane według rozszerzenia: `.sh` → bash, `.py` → python3, `.js`/`.mjs`/`.cjs`/`.ts` → bun.
Przed poleceniami wbudowanymi użyj `--`. `run` czeka i wypisuje `output.log`.
:::

::: tip Polecenia wbudowane są zapisywane na runnerze jako `inline-command.sh` i wykonywane przez bash.
Jeśli automatyczne oczekiwanie się nie powiedzie, zanotuj wypisany Run ID i użyj `x gh anyrun wait -r <owner/repo> <run_id>`.
:::

::: tip
Runner to ubuntu-latest z bash, python3 i bun; wszystko inne instaluj wewnątrz swojego skryptu.
:::


- **Przykłady**:

Przykład: uruchom wbudowane polecenie powłoki

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Przykład: wbudowane polecenie ze spacjami w cudzysłowie (zachowane od początku do końca)

```sh
x gh anyrun run -r <owner/repo> -- 'echo "hello   world"'
```

Przykład: uruchom potok na czystym runnerze Ubuntu

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Przykład: wyślij i uruchom lokalny skrypt powłoki

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Przykład: uruchom lokalny skrypt Pythona za pomocą python3

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Przykład: uruchom lokalny plik TypeScript za pomocą bun

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Przykład: uruchom lokalny plik JavaScript ESM za pomocą bun

```sh
x gh anyrun run -r <owner/repo> ./tool.mjs
```

Scenariusz: użyć przepływu pracy z gałęzi dev (po init w tej gałęzi)

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

- **Użycie**:

```sh
x gh anyrun run <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | Wbudowane polecenie lub ścieżka do lokalnego skryptu. Użyj `--`, aby oddzielić opcje od polecenia |


### x gh anyrun wait

Poczekaj na zakończenie uruchomienia przepływu pracy



::: info Odpytuje stan uruchomienia co 10 sekund do zakończenia, następnie pobiera `x-cmd-gh-anyrun-output`
i wypisuje `output.log`. `run` już czeka automatycznie; `wait` użyj dla uruchomienia odłączonego.
:::


- **Przykłady**:

Przykład: poczekaj na uruchomienie i wypisz wynik

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

Scenariusz: wypisz uruchomienia anyrun, aby znaleźć Run ID

```sh
x gh action run ll -r <owner/repo> --workflow x-cmd-gh-anyrun.yml
```

- **Użycie**:

```sh
x gh anyrun wait <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator uruchomienia (wypisywany przez `x gh anyrun run` lub pobierany przez `x gh action run ll`) |
