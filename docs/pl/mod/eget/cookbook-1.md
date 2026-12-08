---
url: /pl/mod/eget/cookbook-1.md
---
# Najważniejsze narzędzia AI open source na rok 2026 — wszystkie instalowane przez x eget

Rok 2026, a narzędzia do programowania z AI są wszędzie. Claude Code, Codex CLI, OpenCode — dla wielu deweloperów stały się codziennym narzędziem. Same narzędzia są świetne, ale po pewnym czasie zaczynają się pojawiać kilka bolesnych punktów: tokeny spalają się za szybko, nie radzisz sobie z kilkoma agentami naraz i wciąż nie do końca wiesz, co który agent robi. Poniżej przyjrzymy się narzędziom, które adresują te konkretne problemy:

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```

## rtk: Każdy deweloper korzystający z AI powinien to zainstalować

[rtk-ai/rtk](https://github.com/rtk-ai/rtk), 68 tys. gwiazdek.

```bash
x eget use rtk
```

Najprościej ujmując: to proxy CLI — siedzi między Twoim agentem AI a powłoką i kompresuje wyjście poleceń, zanim trafi ono do modelu.

Wyobraź sobie taką sytuację: prosisz Claude Code o pomoc w debugowaniu. Wykonuje on kolejno `ls`, `cat`, `grep`, `git diff`, `cargo test`. Wyjście każdego polecenia trafia do okna kontekstu, a większość z tego to szum, którego model nie potrzebuje. rtk inteligentnie filtruje i kompresuje te wyniki. Podawana oficjalnie liczba to 60–90% oszczędności tokenów.

Z mojego własnego doświadczenia: **oszczędność tokenów jest miła, ale prawdziwą korzyścią są szybsze odpowiedzi**. Gdy okno kontekstu nie jest przepełnione, agent odpowiada wyraźnie szybciej i rzadziej „zapomina” wcześniejszego kontekstu w trakcie rozmowy. Jest to szczególnie widoczne w projektach Rustowych — dzienniki błędów z `cargo test` potrafią mieć setki wierszy, a rtk redukuje je do tego, co naprawdę istotne.

To pojedynczy binarny plik Rust o narzucie poniżej 10 ms, z regułami filtrowania dla ponad 100 poleceń. Obejmuje to praktycznie każde narzędzie CLI, po które sięgniesz podczas codziennej pracy.

## abtop: Zobacz na pierwszy rzut oka, co robią Twoi agenci

[graykode/abtop](https://github.com/graykode/abtop), ponad 3200 gwiazdek.

```bash
x eget use abtop
```

Jeśli używałeś btop albo htop, interfejs abtop będzie od razu znajomy — ten sam styl TUI, z tą różnicą, że monitoruje sesje Twoich agentów AI zamiast procesów systemowych.

Automatycznie wykrywa działające na Twojej maszynie sesje Claude Code, Codex CLI i OpenCode, a następnie wyświetla dla każdego agenta zużycie tokenów, udział pozostałego okna kontekstu, stan limitu szybkości, procesy potomne i zajęte porty — wszystko w czasie rzeczywistym.

Zainstalowałem je po raz pierwszy, gdy miałem naraz trzy okna Claude Code — jedno refaktoryzowało backend, jedno budowało frontend, a jedno poprawiało konfigurację CI. Przeskakując między nimi, szybko traciłem orientację, które czeka na wejście, które jest objęte limitem szybkości, a które już skończyło. abtop zbiera to wszystko na jeden ekran. Status agenta jest od razu czytelny: pracuje, czeka na wejście, limit szybkości, zakończony.

## herdr: tmux dla agentów AI

[ogulcancelik/herdr](https://github.com/ogulcancelik/herdr), ponad 10 tys. gwiazdek.

```bash
x eget use ogulcancelik/herdr
```

Jeśli abtop pozwala Ci _zobaczyć_ wszystkich agentów, to herdr pozwala Ci nimi _zarządzać_. To terminalowy multiplekser agentów — myśl o nim jak o tmuxie, ale dla agentów.

Każdy agent działa we własnym prawdziwym panelu terminala (a nie w emulowanym pseudo-terminalu, więc nawet pełnoekranowe TUI renderują się poprawnie), z paskiem bocznym oznaczającym status każdego agenta: 🔴 zablokowany / 🟡 pracuje / 🔵 zakończony / 🟢 bezczynny. Możesz dzielić panele, używać zakładek i obszarów roboczych oraz przeciągać myszą — dokładnie jak w tmuxie.

To, co przekonało mnie do herdr, to **trwałość sesji**. Zamknij terminal, wyłącz laptop — agenci nie giną. W tle działa serwer, do którego możesz podłączyć się z innego terminala (a nawet przez SSH z telefonu) i kontynuować dokładnie w tym samym miejscu, z zachowanym stanem wszystkich agentów. Przy długotrwałych zadaniach, takich jak wielkoskalowe refaktoryzacje, nie musisz obawiać się utraty połączenia z terminalem.

W przeciwieństwie do wielu narzędzi do zarządzania agentami, herdr nie jest aplikacją GUI. To pojedynczy binarny plik Rust (około 10 MB), bez powłoki Electron, bez ograniczeń systemowych, bez rejestracji konta i bez telemetrii. Działa w Twoim terminalu i sprawia się tak naturalnie jak tmux.

## x eget: instalowanie narzędzi AI open source

Z pewnością zauważyłeś jedno: wszystkie trzy narzędzia mają dokładnie ten sam wzorzec polecenia instalacyjnego — `x eget use`, a po nim nazwa repozytorium.

[x eget](https://x-cmd.com) robi coś prostego: pobiera gotowy binarny plik od autora z oficjalnej strony GitHub / GitLab / Codeberg Release, rozpakowuje go i umieszcza w `~/.local/bin`. Rozwiązuje to realny problem: **wiele szybko rosnących nowych narzędzi nie trafiło jeszcze do Homebrew ani apt, a czekanie na włączenie do menedżera pakietów może trwać tygodnie, a nawet miesiące**. x eget pobiera wprost z oficjalnego wydania, więc korzystasz z najnowszej wersji już w dniu premiery narzędzia.

Jeszcze jedna rzecz, którą cenię: pobieranie z GitHuba bywa boleśnie wolne w niektórych środowiskach sieciowych. Gdy pobieranie się zatrzymuje, `x eget` automatycznie przełącza się na przyspieszone hostowanie x-cmd — nie musisz sam konfigurować proxy ani mirrorów.

Na codzień wystarczą dwa polecenia:

- `x eget use <repo>` — instaluje do `~/.local/bin`
- `x eget upgrade --all` — aktualizuje wszystkie narzędzia zainstalowane przez x eget do najnowszej wersji jednym poleceniem

Najlepsze ze wszystkiego: x eget to podmoduł w zestawie narzędzi x-cmd, zaimplementowany w czystym shellu — bez sudo i bez żadnych zależności. Działa niezależnie od tego, czy jesteś na swojej maszynie, na serwerze, w kontenerze, czy w potoku CI.

## Podsumowanie

To cztery narzędzia, z którymi pracuję obecnie: rtk na oszczędność tokenów, abtop do monitorowania, herdr do zarządzania agentami i x eget do instalacji. Jeśli jeszcze ich nie próbowałeś, daj im szansę.

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```
