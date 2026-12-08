---
url: /pl/mod/claw/cookbook-5.md
---

# Podłączenie Telegram do Agenta AI

`x telegram` zapewnia dostęp do botów Telegram. Dzięki `x claw` możesz rozmawiać z agentami AI bezpośrednio z Telegram.

## Utworzenie bota Telegram

1. Dodaj kanał [BotFather](https://t.me/botfather)

2. Wyślij polecenie /newbot i postępuj zgodnie z podpowiedziami, aby ustawić nazwę i nazwę użytkownika bota (musi kończyć się na „bot").
- Po udanym utworzeniu BotFather poda API Token. Skopiuj go i zapisz.

![BotFather](/pl/image/mod/openclaw.5_1.webp)

## Konfiguracja wstępna

Skonfiguruj token:

```bash
x telegram init
```

## Uruchomienie usługi

```bash
x telegram bot service start
```

Usługa działa w tle.

## Uruchomienie Claw

```bash
x claw start
```

## Zacznij używać

Wyślij wiadomość do bota w Telegram. `x claw` automatycznie ją odbierze, przetworzy i odpowie przez Claude Code.
