---
url: /pl/mod/claw/cookbook-1.md
---

# Umieść Claude Code w swoim WeChat — niech AI pracuje za Ciebie o każdej porze

W porównaniu z openclaw `x claw` ma trzy istotne przewagi:

- **Lekki i wydajny**: napisany w czystym bashu, niewielki, bez żadnych zależności — szybko wdraża się na serwerach i w kontenerach
- **Bezpieczny**: nie udostępnia portów sieciowych, nie wymaga konfiguracji firewalla — eliminuje ryzyko bezpieczeństwa wynikające ze źródła
- **Zgodny z oficjalnymi subskrypcjami**: bezpiecznie korzystaj z Claude Code, Gemini CLI, Codex i innych oficjalnych planów subskrypcyjnych bez ryzyka bana konta

## Szybki start

### Krok 1: Połącz się z WeChat

```bash
x weixin login
```

![weixin](/pl/image/mod/claw.1_2.webp)

Pojawi się kod QR — zeskanuj go w WeChat, aby się połączyć.

### Krok 2: Uruchom Claw

```bash
x claw start
```

### Krok 3: Zacznij używać

Po prostu wyślij wiadomość do Claude Code w WeChat, a `x claw` automatycznie ją odbierze, przetworzy i odpowie.

![run](/pl/image/mod/claw.1_3.webp)

## FAQ

### P: Co jeśli usługa zostanie niespodziewanie przerwana?

`x claw` ma wbudowany mechanizm automatycznego ponownego łączenia — po przywróceniu usługi wznowi odbieranie pominiętych wiadomości, bez utraty danych.

### P: Jak oglądać zapisy pracy AI?

`x claw` zapisuje każdą rozmowę i wynik pracy jako pliki Markdown w katalogu `memory/` Twojego lokalnego workspace — możesz przeglądać je w dowolnym momencie, aby wrócić do historii.

### P: Czy korzystanie z Claude Code lub innych oficjalnych subskrypcji może zbanować moje konto?

Nie. `x claw` wywołuje lokalnie zainstalowane polecenia Claude Code, Gemini CLI, Codex i inne oficjalne polecenia, aby wykonywać zadania — jest to normalne korzystanie z tych narzędzi i nie narusza warunków subskrypcji.

### P: Jak skonfigurować Claude Code, aby korzystał z innych modeli?

Jeśli chcesz, aby Claude Code korzystał z **DeepSeek V4** lub innych modeli, zajrzyj do [przewodnika integracji](/pl/mod/claude/cookbook-5.md).

### P: Jak przełączyć się na Codex lub Kimi CLI jako silnik Agenta?

Uruchom interaktywne polecenie konfigurujące:

```bash
x agent init
```

Postępuj zgodnie z podpowiedziami, aby wybrać docelowy silnik i zakończyć przełączenie.
