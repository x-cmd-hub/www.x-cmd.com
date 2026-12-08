---
url: /pl/start/elvish.md
---

<h1 class="visually-hidden">Elvish</h1>

## Przegląd

Elvish to nowoczesny shell napisany w Go, odpowiedni dla użytkowników, którzy chcą wykonywać złożone przetwarzanie danych i operacje interaktywne w wierszu poleceń. Zestaw narzędzi x-cmd integruje się z Elvish, aby wzbogacić jego funkcjonalność i wrażenia użytkownika.

## Instalowanie x-cmd

::::ol
:::li Z użyciem curl
```sh
curl https://get.x-cmd.com | sh
elvish
```
:::

:::li Z użyciem wget
```sh
wget -O- https://get.x-cmd.com | sh
elvish
```
:::

:::li Aktywowanie istniejącej instalacji x-cmd
Jeśli x-cmd jest już zainstalowany, ale polecenia nie są znajdowane w Elvish:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x elv --setup'
elvish
```
:::
::::

:::info Możliwe błędy podczas instalacji
Podczas instalacji możesz zobaczyć taki błąd:

```sh
sh: Cannot set tty process group (No such process)
```

Dzieje się tak, gdy używasz `sh -i` z poleceniami przekazywanymi przez potok, ponieważ `sh -i` nie może uzyskać terminala sterującego (tty) do interakcji. To normalne zachowanie shella, które nie wpływa na instalację ani działanie x-cmd. Możesz je bezpiecznie zignorować.
:::

## Zmiany wprowadzane przez `x elv --setup` w rc.elv

Po uruchomieniu `x elv --setup` wykonywane są następujące operacje:

1. Dodaje dwa moduły [x.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/x.elv) i [a.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/a.elv) do `$HOME/.config/elvish/lib`
2. Dodaje wiersz do `$HOME/.config/elvish/rc.elv`, aby włączyć te moduły przy starcie

### Kod aktywacyjny

```sh
use os; if (os:is-regular $E:HOME/.config/elvish/lib/x.elv) { use x; x:init; }     # boot up x-cmd in Elvish.
```

- Wstrzyknięcie kodu wykonuje [kod modułu elv](https://github.com/x-cmd/x-cmd/blob/4564500d90cb213e5c914d1bf05aef48159ce29d/mod/elv/lib/__setup#L57)
- Kończy się znacznikiem w postaci komentarza `# boot up x-cmd in Elvish.`
- Cel: import rozbudowanych funkcji, dodanie wpisów do PATH
- Strategia: minimalizowanie usuwania kodu z rc.elv, aby nie usunąć przypadkowo konfiguracji użytkownika

:::tip Zalecenie dotyczące konfiguracji
Jeśli instalujesz przez x-cmd narzędzia (takie jak starship czy asdf), które wymagają konfiguracji w `rc.elv`, umieść swój kod konfiguracyjny **po** kodzie aktywującym x-cmd.
:::

## Najczęściej zadawane pytania

:::details Status obsługi {open}
1. **Obsługuje instalację przez pixi i automatyczną aktywację**

2. **Obsługa aliasów z prefiksem @**
   - Aliasy zaczynające się od @ służą głównie modułom LLM (takie jak @gpt, @gemini w module chat oraz @zh, @en w module writer)
   - Ponieważ Elvish nie obsługuje aliasów z prefiksem @, aliasy modułu writer są dostarczane jako `a:en`, `a:zh`
   - Ponieważ podejście `a:` jest już używane do opakowywania modułów, writer aktywuje wszystkie aliasy językowe bezpośrednio (inne shelle włączają je na podstawie języka systemu)
   - Obecnie w Elvish nie da się wyłączyć aliasów przy starcie poleceniem `x boot alias disable [chat|writer]`

**Uwaga**: Powyższa obsługa jest obecnie w fazie beta.
:::
