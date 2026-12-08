---
url: /pl/mod/eget.md
---
# x eget

Pobiera i instaluje gotowe binaria z wydań GitHub/GitLab/Codeberg (na wzorze zyedidia/eget); `x eget use <name>` instaluje w ~/.local/bin jednym krokiem, a dla znanych projektów krótka nazwa (np. `x eget use jq`) jest automatycznie uzupełniana do repozytorium źródłowego przez bazę x install; obsługuje GHPROXY dla przyspieszania pobierania z GitHuba; przy wolnych pobraniach automatycznie przekierowuje przez hosting eget z x-cmd (działa także w regionie Chin).


::: tip
Czysta implementacja w shellu, w 100% zgodna z CLI zyedidia/eget (nieaktywne). Licencja MIT.
:::

::: tip
Zalecane: `x eget use [owner/]<repo>` — pobiera z oficjalnego wydania i instaluje w ~/.local/bin (x-cmd automatycznie dodaje ~/.local/bin do PATH).
:::

::: tip Uzupełnianie po krótkiej nazwie (np. `x eget use jq` → jqlang/jq) obsługuje baza x install.
Baza istnieje wyłącznie po to, by wygodnie mapować popularne nazwy projektów na ich repozytoria źródłowe — **nie jest to rekomendacja ani kontrola bezpieczeństwa** samych projektów. Przed instalacją oceniaj zaufanie.

Zob. https://x-cmd.com/install lub uruchom `x i`, aby przeglądać interaktywnie.

Jeśli jesteś autorem projektu i chcesz go dodać do bazy, zob. https://x-cmd.com/install/submit.
:::

::: tip Obsługa wielu platform: GitHub, GitLab, Codeberg. Użyj krótkich nazw gh:/gl:/cb:.
Np. x eget gl:owner/repo pobiera z GitLaba. Gitee nie jest obsługiwane (wymaga logowania).
:::

::: tip
x eget pobiera bezpośrednio z repozytorium autora — wszystkie wersje są dostępne na żądanie. x pkg to starannie wybierany stabilny kanał x-cmd, dostarczający wyłącznie zweryfikowane wydania.
:::

::: tip
Deweloperzy pakują i publikują wydania zgodnie z konwencją nazewnictwa, a użytkownicy natychmiast pobierają przez x eget i natychmiast uruchamiają przez x eget snap.
:::

::: tip Gdy pobieranie napotyka problemy z prędkością (szczególnie w regionie Chin), x-cmd automatycznie
przekierowuje je przez własne hostingowanie eget, aby dokończyć pobieranie — to funkcja, a nie ustawienie, nic nie trzeba konfigurować, więc `x eget`

działa w każdej sieci. Powód przełączenia jest podany w logu (np. `stalled (connection too slow)`);

wyłączasz przez --no-mirror.
:::

::: tip Niezależnie od tego, czy używasz własnego ghproxy, czy hostingu eget z x-cmd powyżej, przekierowywane jest tylko pobieranie assetu —
api.github.com zawsze pozostaje bezpośrednie. Pobrania z GitHuba są domyślnie weryfikowane algorytmem SHA-256, przy czym digest jest

pobierany wprost z api.github.com i nigdy przez żadne hostowanie, więc suma kontrolna pozostaje wiarygodna i

może zweryfikować hostowany asset, gwarantując integralność i bezpieczeństwo pobierania. API wydań GitLab / Codeberg

nie mają pola digest, więc te linki po cichu pomijają weryfikację; wyłącz to przez --no-verify.
:::

::: tip Jak unika się limitów zapytań na api.github.com (60 req/hr bez uwierzytelnienia). Łańcuch tokenów: `EGET_GITHUB_TOKEN` → `GITHUB_TOKEN`
→ `GH_TOKEN` → `gh auth token` — użytkownicy ze skonfigurowanym CLI `gh` automatycznie otrzymują limit 5000/hr dla zalogowanych, bez eksportu zmiennych środowiskowych.

Jeśli nie ma tokenu (lub uwierzytelnianie nadal jest ograniczane), pobieramy przez zrzucanie HTML strony wydań GitHuba

(`expanded_assets/<tag>`), aby uzyskać linki do assetów — ta ścieżka jest praktycznie nietłumiona. W praktyce rzadko trafiasz na limit.

W scenariuszach CI / zgodności ustaw `EGET_NO_GH_AUTH_TOKEN=1`, aby wyłączyć automatyczne wyszukiwanie `gh auth token` — respektowane są tylko jawne zmienne środowiskowe.
:::

::: info Zmienna środowiskowa `___X_CMD_GHPROXY_ENDPOINT`: kieruje wolne pobieranie z GitHuba przez proxy. Dotyczy tylko pobierania assetów z github.com — api.github.com i inne forge (gitlab / codeberg) pozostają nietknięte.
Automatycznie rozpoznawane są dwie postacie endpointu:
  - prefix:  `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com"`         =&gt; https://your-proxy.example.com/https://github.com/...
  - replace: `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com/github.com"` =&gt; https://your-proxy.example.com/github.com/...

Końcowe ukośniki są normalizowane. Po ustawieniu działa zarówno dla `x eget`, jak i `x eget snap`; log pobierania wypisuje `Using GHPROXY: ...`.
:::


## Przykłady

Instaluj do ~/.local/bin (zalecane)

```sh
x eget use fzf
```

Usuń binarium zainstalowane przez use

```sh
x eget unuse fzf
```

Pobierz i uruchom natychmiast, bez instalacji w PATH (jak npx)

```sh
x eget snap fzf -- --version
```

Przeglądaj wszystkie pakiety instalowalne przez eget z indeksu x install (~800+)

```sh
x eget ls
```

Wypisz wszystkie wydania repozytorium

```sh
x eget ls fzf
```

Oryginalne eget: pobierz domyślny plik binarny do bieżącego katalogu

```sh
x eget BurntSushi/ripgrep
```

Oryginalne eget: pobierz do wskazanego katalogu

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

Oryginalne eget: pobierz konkretną wersję

```sh
x eget --tag v2.42.1 cli/cli
```

Oryginalne eget: pobieranie międzyplatformowe

```sh
x eget --system linux/amd64 cli/cli
```

Oryginalne eget: pobierz przez URL

```sh
x eget https://github.com/x-cmd-build/rumdl/releases/tag/0.1.25
```

Oryginalne eget: pobierz z GitLaba po krótkiej nazwie

```sh
x eget gl:owner/repo
```

Odczytaj JSON wydania z potoku i oznacz każdy asset jego etykietą fit

```sh
< release.json x eget classify --tsv
```

Prześlij JSON assetów bezpośrednio do classify; otrzymaj listę fit z dołączonymi sha256/sig

```sh
x eget asset owner/repo --json | x eget classify --json
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x eget download](/pl/mod/eget/download.md) | Pobierz i zainstaluj plik binarny — domyślne zachowanie; podpolecenie można pominąć (`x eget <repo>`) |
| [x eget snap](/pl/mod/eget/snap.md) | Pobierz i uruchom natychmiast bez instalacji w PATH; jak npx |
| [x eget use](/pl/mod/eget/use.md) | Zainstaluj plik binarny do ~/.local/bin |
| [x eget unuse](/pl/mod/eget/unuse.md) | Usuń plik binarny zainstalowany przez use |
| [x eget usels](/pl/mod/eget/usels.md) | Wypisz wszystkie wpisy zainstalowane przez use (owner/repo i nazwa binarki), TSV z nagłówkiem |
| [x eget upgrade](/pl/mod/eget/upgrade.md) | Zaktualizuj pliki binarne zainstalowane przez use do najnowszego wydania (pamięć podręczna snap oznacza, że powtarzane 'use' nie aktualizuje automatycznie) |
| [x eget which](/pl/mod/eget/which.md) | Znajdź pełną ścieżkę binarki z pamięci podręcznej snap (bez rozpakowywania, bez pobierania — zwraca tylko ścieżkę z cache) |
| [x eget ls](/pl/mod/eget/ls.md) | Bez argumentów wypisuje wszystkie pakiety instalowalne przez eget z bazy x install; z repozytorium wypisuje jego wydania lub artefakty konkretnego wydania |
| [x eget fit](/pl/mod/eget/fit.md) | Kierowanie do najlepszego assetu dla każdego slotu (platform/* + runtime/*) |
| [x eget assetfit](/pl/mod/eget/assetfit.md) | Widok dla każdego assetu — oznacza każdy asset etykietą fit |
| [x eget lsasset](/pl/mod/eget/lsasset.md) | Wypisuje assety wydania jako jednolity JSON (bez potoku wyboru assetów) |
| [x eget resolve](/pl/mod/eget/resolve.md) | Znajdź najlepiej pasujący asset bez pobierania |
| [x eget lsassetmap](/pl/mod/eget/lsassetmap.md) | Wypisuje najlepszego kandydata dla każdej platformy jako TSV (niezależna diagnostyka — nie zmienia wyboru pobierania) |
| [x eget extract](/pl/mod/eget/extract.md) | Wyodrębnij plik binarny z lokalnego archiwum |
| [x eget cache](/pl/mod/eget/cache.md) | Zunifikowane zarządzanie pamięciami podręcznymi eget (archiwa surowe + rozpakowane binaria snap) |
| [x eget rate](/pl/mod/eget/rate.md) | Pokaż limit zapytań API GitHub |
| [x eget html](/pl/mod/eget/html.md) | Zeskanuj HTML strony wydań GitHuba, aby uzyskać informacje o wydaniu (gdy API jest ograniczone) |
| [x eget detect-test](/pl/mod/eget/detect-test.md) | Uruchom algorytm scoringu z szczegółowym wyjściem, bez pobierania |
| [x eget detect-scoring2](/pl/mod/eget/detect-scoring2.md) | Uruchom BISCORING (dwukierunkowe scoring międzyplatformowe) — liczy tylko zasoby zaprojektowane dla platformy docelowej i odrzuca fallbacki z twardym konfliktem |
| [x eget detect-orig](/pl/mod/eget/detect-orig.md) | Uruchom oryginalny algorytm dopasowania tier (w stylu zyedidia/eget), bez pobierania |
| [x eget parse](/pl/mod/eget/parse.md) | Odczytuje surowy JSON wydania ze stdin i wypisuje po jednym wierszu dla każdego assetu (operator tylko ze stdin) |
| [x eget classify](/pl/mod/eget/classify.md) | Odczytuje JSON wydania ze stdin i oznacza każdy asset jego dopasowaniem (fit) (operator tylko ze stdin) |
