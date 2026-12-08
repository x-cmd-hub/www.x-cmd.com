---
url: /pl/start/nushell.md
---

<h1 class="visually-hidden">Nushell</h1>

## Przegląd

Nushell to shell oparty na Rust, który oferuje nowoczesny interfejs użytkownika i potężne możliwości przetwarzania danych. Zestaw narzędzi x-cmd integruje się z Nushell, aby wzbogacić jego funkcjonalność i wrażenia użytkownika.

## Instalowanie x-cmd

::::ol
:::li Instalacja jednym poleceniem
Pobierz i zainstaluj x-cmd w Nushell za pomocą curl lub wget:

```bash
curl https://get.x-cmd.com | sh
```

albo

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li Aktywowanie istniejącej instalacji x-cmd
Jeśli x-cmd jest już zainstalowany, ale polecenia nie są znajdowane w Nushell:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x nu --setup'
nu
```
:::
::::

## Dostosowywanie motywów

Choć [moduł theme](/pl/mod/theme.md) w x-cmd obsługuje wyłącznie shelle POSIX, motywy ohmyposh i starship możesz łatwo wykorzystać przez x-cmd:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd udostępnia dedykowane moduły [starship](/pl/mod/starship.md) i [ohmyposh](/pl/mod/ohmyposh.md) z automatyczną instalacją, konfiguracją i podglądem motywów. Zunifikowane polecenia sterowania motywami pozwalają łatwo ustawić wybrany motyw.

## Jak działa `x nu --setup`

Po uruchomieniu `x nu --setup` do `$HOME/.config/nushell/env.nu` dodawany jest wiersz startowy:

```
const ___X_CMD_ROOT = '$HOME/.x-cmd.root'; source $"($___X_CMD_ROOT)/local/data/nu/rc.nu"; # boot up x-cmd
```

Ten wiersz:
- importuje rozbudowane funkcje
- dodaje wpisy do PATH
- na końcu zawiera znacznik w postaci komentarza `# boot up x-cmd.`

:::tip Zalecenie dotyczące konfiguracji
Jeśli instalujesz przez x-cmd narzędzia (takie jak starship czy asdf), które wymagają aktywacji lub konfiguracji w env.nu, umieść swój kod konfiguracyjny **po** kodzie aktywującym x-cmd.
:::

## Najczęściej zadawane pytania

:::details Status obsługi {open}
1. **Obsługuje instalację przez pixi i automatyczną aktywację**

2. **Obsługa aliasów z prefiksem @**
   - Aliasy zaczynające się od @ służą głównie modułom LLM (takie jak @gpt, @gemini, @o w module chat oraz @zh, @en w module writer)
   - Ponieważ Nushell nie obsługuje aliasów z prefiksem @, aliasy modułu writer są dostarczane jako `a:en`, `a:zh`
   - Obecnie w Nushell nie da się wyłączyć aliasów przy starcie poleceniem `x boot alias disable [c|xx|xw|xd|xg|xp|co|coco|chat|writer]`

**Uwaga**: Powyższa obsługa jest obecnie w fazie beta.
:::

:::details Bieżące problemy {open}
**Problem z potokami**: gdy próbujesz opakować polecenia x w funkcje, aby uzyskać dostęp do zmiennych środowiskowych Nushell, obsługa i wykrywanie potoków staje się problematyczna. Dlatego obecne polecenie x wyłącza zmienne środowiskowe i zamiast tego przekazuje dane przez pliki, aby potoki działały poprawnie.
:::
