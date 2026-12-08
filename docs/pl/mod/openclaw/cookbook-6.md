---
url: /pl/mod/openclaw/cookbook-6.md
---

# Skonfiguruj bota Feishu

::: danger ⚠️ Ostrzeżenie bezpieczeństwa
OpenClaw (dawniej Clawdbot) i jego możliwości związane z agentami mogą nieść ze sobą inherentne ryzyka.<br>
Aby zapobiec wymknięciu się agentów spod kontroli lub ich nieoczekiwanemu utrzymywaniu, X-CMD udostępnia narzędzie "zabezpieczenia awaryjnego": [`x gram`](https://x-cmd.com/mod/gram).

To narzędzie działa jak "hamulec awaryjny" i potrafi wykonać następujące czynności:
- Wymuszone zakończenie: natychmiast ubija wszystkie powiązane procesy agentów;
- Zachowanie danych: archiwizuje dane pamięci agenta;
- Głębokie czyszczenie: usuwa oryginalny katalog wykonania, aby wyeliminować ryzyko automatycznego odtworzenia.

Powiązane lektury: [[0201] Nie uruchamiaj OpenClaw jako root! Wydano X-CMD v0.7.15: zabij wszystkie działające agenty jednym poleceniem](https://x-cmd.com/blog/260201)
:::

Ten samouczek przeprowadzi Cię przez konfigurację środowiska OpenClaw od zera, integrację wtyczki `@m1heng-clawd/feishu` i połączenie Feishu z OpenClaw, dzięki czemu będziesz sterować OpenClaw bezpośrednio z Feishu.

## (Krok pierwszy) Utwórz bota Feishu

1. Wejdź do konsoli dewelopera Feishu

https://open.feishu.cn/document/develop-an-echo-bot/introduction

2. Utwórz i opublikuj aplikację bota

![Utwórz aplikację bota](/pl/image/mod/openclaw.6_1.webp)

3. Otwórz aplikację, aby pobrać AppID i App Secret

![Pobierz AppID i App Secret](/pl/image/mod/openclaw.6_2.webp)

4. Zapisz AppID i App Secret na później

![Zapisz AppID i App Secret](/pl/image/mod/openclaw.6_3.webp)

## (Krok drugi) Zainstaluj i skonfiguruj OpenClaw

```bash
x openclaw --install
```

Wejdź w interaktywną konfigurację początkową OpenClaw

```bash
openclaw onboard
```

Ustaw tylko model AI, którego chcesz używać

![Konfiguracja początkowa](/pl/image/mod/openclaw.6_4.webp)

Wybierz "Skip for now" dla kanału czatu

![Wybór kanału czatu](/pl/image/mod/openclaw.6_5.webp)

Dodaj inne konfiguracje według potrzeb

Po ukończeniu konfiguracji początkowej przejdź do interfejsu czatu w przeglądarce i wyślij wiadomość, aby sprawdzić, czy model AI działa poprawnie.

![Konfiguracja początkowa zakończona, przejdź do Web UI](/pl/image/mod/openclaw.6_6.webp)

PS: Jeśli powyższy ekran wyboru się nie pojawi, oznacza to, że usługa nie wystartowała. Możesz wykonać poniższe polecenie, aby ręcznie uruchomić usługę i zobaczyć logi:

```bash
openclaw gateway --port 18789 --verbose
```

Wyślij wiadomość w terminalu lub w przeglądarce, aby sprawdzić, czy skonfigurowany model AI działa poprawnie.

![Send a message to test if AI model is working correctly](/pl/image/mod/openclaw.6_7.webp)

## (Krok trzeci) Zainstaluj wtyczkę `@m1heng-clawd/feishu` i dodaj kanał Feishu

```bash
openclaw plugins install @m1heng-clawd/feishu
```

Skonfiguruj pobrane AppID i App Secret

```bash
openclaw config set channels.feishu.appId "cli_xxxxx"
openclaw config set channels.feishu.appSecret "your_app_secret"
openclaw config set channels.feishu.enabled true
```

![Skonfiguruj parametry bota Feishu](/pl/image/mod/openclaw.6_8.webp)

Uruchom ponownie, aby zastosować zmiany

```bash
openclaw gateway restart
```

Znajdź aplikację bota w Feishu i rozpocznij czat

![Znajdź aplikację bota w Feishu i rozpocznij czat](/pl/image/mod/openclaw.6_9.webp)

![Rozpocznij czat](/pl/image/mod/openclaw.6_10.webp)

Na koniec kilka najczęściej używanych poleceń:

```bash
openclaw gateway                 # Uruchom usługę
openclaw gateway stop            # Zatrzymaj usługę
openclaw gateway restart         # Uruchom usługę ponownie
```
