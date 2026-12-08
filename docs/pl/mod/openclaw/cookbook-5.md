---
url: /pl/mod/openclaw/cookbook-5.md
---

# Skonfiguruj bota Telegrama

::: danger ⚠️ Ostrzeżenie bezpieczeństwa
OpenClaw (dawniej Clawdbot) i jego możliwości związane z agentami mogą nieść ze sobą inherentne ryzyka.<br>
Aby zapobiec wymknięciu się agentów spod kontroli lub ich nieoczekiwanemu utrzymywaniu, X-CMD udostępnia narzędzie "zabezpieczenia awaryjnego": [`x gram`](https://x-cmd.com/mod/gram).

To narzędzie działa jak "hamulec awaryjny" i potrafi wykonać następujące czynności:
- Wymuszone zakończenie: natychmiast ubija wszystkie powiązane procesy agentów;
- Zachowanie danych: archiwizuje dane pamięci agenta;
- Głębokie czyszczenie: usuwa oryginalny katalog wykonania, aby wyeliminować ryzyko automatycznego odtworzenia.

Powiązane lektury: [[0201] Nie uruchamiaj OpenClaw jako root! Wydano X-CMD v0.7.15: zabij wszystkie działające agenty jednym poleceniem](https://x-cmd.com/blog/260201)
:::

Ten samouczek przeprowadzi Cię przez konfigurację środowiska openclaw od zera i powiązanie bota Telegrama jako punktu wejścia czatu.

## (Krok pierwszy) Utwórz bota Telegrama

1. Dodaj kanał [BotFather](https://t.me/botfather)

2. Wyślij polecenie /newbot i postępuj zgodnie z podpowiedziami, aby ustawić nazwę i nazwę użytkownika bota (musi kończyć się na "bot").
- Po pomyślnym utworzeniu BotFather poda API Token. Skopiuj go i zapisz.

![BotFather](/pl/image/mod/openclaw.5_1.webp)

## (Krok drugi) Zainstaluj i skonfiguruj openclaw

```bash
x openclaw --install
```

Wejdź w interaktywną konfigurację początkową openclaw

```bash
x openclaw onboard
```

Ustaw tylko model AI, którego chcesz używać

![Konfiguracja początkowa](/pl/image/mod/openclaw.6_4.webp)

Wybierz "Telegram" jako kanał czatu i wprowadź token bota Telegrama.

![Wybór kanału czatu Telegram](/pl/image/mod/openclaw.5_2.webp)

Dodaj inne konfiguracje według potrzeb.

Po ukończeniu konfiguracji początkowej przejdź do interfejsu czatu w przeglądarce i wyślij wiadomość, aby sprawdzić, czy model AI działa poprawnie.

![Konfiguracja początkowa zakończona, przejdź do Web UI](/pl/image/mod/openclaw.6_6.webp)

PS: Jeśli powyższy ekran wyboru się nie pojawi, oznacza to, że usługa nie wystartowała. Możesz wykonać poniższe polecenia, aby ręcznie uruchomić usługę i wyświetlić logi.

```bash
# Jeśli nie uruchomi się normalnie, wykonaj poniższe polecenie
x openclaw gateway --port 18789 --verbose # Zamknięcie terminala zatrzyma też usługę

# Uruchom usługę w tle
x openclaw gateway --port 18789 --verbose & # Zamknięcie terminala nie zatrzyma usługi
```

Wyślij wiadomość w terminalu lub w przeglądarce, aby sprawdzić, czy skonfigurowany model AI działa poprawnie.

![Wyślij wiadomość, aby sprawdzić, czy model AI działa poprawnie](/pl/image/mod/openclaw.6_7.webp)

## Sparuj bota Telegrama z openclaw

- Domyślnie bot openclaw nie jest botem publicznym. Musi zostać sparowany przez wiadomości, zanim będzie można go normalnie używać.
1. Wyślij /start na czacie z botem Telegram. Bot zwróci kod parowania. Zgodnie z podpowiedzią wykonaj poniższe polecenie.
```bash
openclaw pairing approve telegram <code>
```
![Kod parowania Telegram](/pl/image/mod/openclaw.5_3.webp)

![Wynik parowania openclaw](/pl/image/mod/openclaw.5_4.webp)

2. Wszystkie kroki są już zrobione. Możesz spokojnie zacząć rozmawiać z botem AI.

![Rozpocznij czat](/pl/image/mod/openclaw.5_5.webp)


Na koniec kilka najczęściej używanych poleceń:

```bash
openclaw gateway                 # Uruchom usługę
openclaw gateway stop            # Zatrzymaj usługę
openclaw gateway restart         # Uruchom usługę ponownie
```
