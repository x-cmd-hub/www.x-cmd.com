---
url: /pl/mod/claw/cookbook-4.md
---

# Podłączenie WeChat Work do Agenta AI

`x qywx` zapewnia dostęp do botów WeChat Work. Dzięki `x claw` możesz rozmawiać z agentami AI bezpośrednio z WeChat Work.

## Utworzenie bota WeChat Work

1. W kliencie WxWork kliknij „Workbench" → „Smart Robot", następnie „Create Robot" → „Manual Creation" i wybierz tryb API, aby utworzyć bota

![Create Robot](/pl/image/mod/openclaw.8_1.webp)
![Select API Mode to Create](/pl/image/mod/openclaw.8_2.webp)

2. Wybierz tworzenie w trybie „Long Connection", pobierz **Bot ID** i **Secret** oraz zachowaj je na później

![Select Long Connection and Get Credentials](/pl/image/mod/openclaw.8_3.webp)

## Konfiguracja wstępna

Skonfiguruj poświadczenia:

```bash
x qywx init
```

## Uruchomienie usługi

```bash
x qywx abot service start
```

Usługa działa w tle.

## Uruchomienie Claw

```bash
x claw start
```

## Zacznij używać

Wyślij wiadomość do bota w WeChat Work. `x claw` automatycznie ją odbierze, przetworzy i odpowie przez Claude Code.
