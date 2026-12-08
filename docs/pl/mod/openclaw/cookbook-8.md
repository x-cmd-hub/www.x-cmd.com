---
url: /pl/mod/openclaw/cookbook-8.md
---

# Skonfiguruj robota WxWork

::: danger ⚠️ Ostrzeżenie bezpieczeństwa
OpenClaw (dawniej Clawdbot) i funkcje związane z agentami mogą nieść ze sobą pewne ryzyko.<br>Aby zapobiec wymknięciu się agentów spod kontroli lub ich ciągłemu wykonywaniu, X-CMD udostępnia narzędzie "ostatniej szansy" o nazwie [`x gram`](https://x-cmd.com/mod/gram).

To narzędzie pełni rolę "hamulca awaryjnego" i potrafi:
- Wymuszone przerwanie obwodu: natychmiast zatrzymuje wszystkie powiązane procesy agentów;
- Zachowanie danych: archiwizuje dane pamięci agenta;
- Dokładne czyszczenie: usuwa oryginalny katalog wykonania, aby wyeliminować jakiekolwiek ryzyko automatycznego odtworzenia.

Powiązane lektury: [[0201] NIE uruchamiaj clawdbot openclaw jako root! x-cmd 0.7.15, jedno polecenie zabija wszystkie działające agenty](https://x-cmd.com/blog/260201)
:::

Ten samouczek przeprowadzi Cię przez konfigurację OpenClaw od zera, użycie wtyczki `@wecom/wecom-openclaw-plugin` do połączenia WxWork z OpenClaw, dzięki czemu będziesz sterować OpenClaw bezpośrednio z WxWork.

## (Krok 1) Utwórz inteligentnego robota WxWork

1. W kliencie WxWork kliknij "Workbench" - "Smart Robot", następnie "Create Robot" - "Manual Creation" i wybierz tryb API, aby utworzyć robota

![Utwórz bota](/pl/image/mod/openclaw.8_1.webp)
![Wybierz tryb API do utworzenia](/pl/image/mod/openclaw.8_2.webp)

2. Wybierz tworzenie w trybie "Long Connection", pobierz **Bot ID** i **Secret** oraz zachowaj je na później

![Wybierz Long Connection i pobierz poświadczenia](/pl/image/mod/openclaw.8_3.webp)

## (Krok 2) Zainstaluj i skonfiguruj OpenClaw

Większość osób ma już zainstalowany i skonfigurowany OpenClaw, więc nie będziemy tego tu powtarzać. Jeśli jeszcze tego nie zrobiłeś, kliknij poniższy link, aby zobaczyć instrukcje:

- [Konfiguracja początkowa](/pl/mod/openclaw/cookbook-2.md)

## (Krok 3) Dodaj kanał WxWork

Skonfiguruj pobrane Bot ID i Secret

```bash
x qywx init
```

![Skonfiguruj bota](/pl/image/mod/openclaw.8_4.webp)


Podłącz WxWork

```bash
x openclaw --setup qywx
```

![Łączenie z WxWork](/pl/image/mod/openclaw.8_5.webp)


Wyślij wiadomość do swojego robota, a otrzymasz klucz konfiguracyjny. Następnie sparuj robota poniższym poleceniem:

```bash
x openclaw pairing approve wecom <pairing code>
```

![Potwierdzenie udanego parowania](/pl/image/mod/openclaw.8_6.webp)

Po udanym sparowaniu możesz już rozmawiać ze swoim homarem

![Rozmowa z Lobster](/pl/image/mod/openclaw.8_7.webp)
