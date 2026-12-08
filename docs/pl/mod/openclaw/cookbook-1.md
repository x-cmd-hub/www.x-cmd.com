---
url: /pl/mod/openclaw/cookbook-1.md
---

# Szybka instalacja openclaw

::: danger
⚠️ Ostrzeżenie bezpieczeństwa
OpenClaw (dawniej znany jako Clawdbot) i jego funkcje związane z agentami mogą wiązać się z pewnym ryzykiem. Aby zapobiec wymknięciu się agenta spod kontroli lub jego ciągłemu działaniu, X-CMD udostępnia narzędzie "ostatniej szansy" — [`x gram`](https://x-cmd.com/mod/gram).

To narzędzie pełni rolę "hamulca awaryjnego" i potrafi wykonać następujące działania:
- Wymuszone przerwanie: natychmiast zatrzymuje wszystkie powiązane procesy agentów
- Zachowanie danych: archiwizuje dane pamięci agenta
- Pełne czyszczenie: czyści oryginalny katalog wykonania, aby wyeliminować ryzyko automatycznego odtworzenia

Powiązane lektury: [[0201] Nie uruchamiaj clawdbot openclaw jako root! x-cmd 0.7.15, jedno polecenie zabija wszystkie działające agenty](https://x-cmd.com/blog/260201)
:::

## Szybki podgląd

```bash
# Jeśli nie masz zainstalowanego x-cmd, uruchom to polecenie
eval "$(curl https://get.x-cmd.com)"

# Jeśli jesteś na macOS, ale nie masz brew, najpierw zainstaluj brew
x install brew

# Zainstaluj openclaw oraz najnowsze wersje poleceń i środowisk wymaganych przez typowe skills
x openclaw --install
```

## Szczegółowe wyjaśnienie

### Jeśli nie masz zainstalowanego x-cmd, po prostu otwórz terminal:

x-cmd to kompletny zestaw narzędzi wiersza poleceń z potężnymi możliwościami zarówno dla ludzi, jak i dla AI. Upraszcza też sposoby instalowania wielu narzędzi.

```bash
eval "$(curl https://get.x-cmd.com)"
```

::: tip
Jeśli nadal nie wiesz, jak zainstalować, zajrzyj na https://x-cmd.com/start
:::

Zwróć uwagę, że moduł openclaw może wymagać nowszej wersji x-cmd, dlatego uruchom:

```bash
x upgrade beta
```

### Instalacja clawdbot/openclaw

Aby wygodniej korzystać z clawdbot/openclaw, stworzyliśmy moduł openclaw. Użytkownicy mogą go zainstalować i używać jednym kliknięciem:

```bash
x openclaw --install
```

![openclaw-install](/pl/image/mod/openclaw.1_1.webp)

::: warning
To polecenie instaluje nie tylko openclaw, ale także typowe narzędzia wiersza poleceń wymagane do jego działania, na przykład narzędzia komunikacji itp. Ponadto jeśli jesteś na macOS, wywoła brew, aby zainstalować narzędzia specyficzne dla macOS
:::

Jeśli nie masz brew, możesz uruchomić `x i brew`, aby szybko zainstalować brew:

![install-brew](/pl/image/mod/openclaw.1_2.webp)

## Następny krok -- Konfiguracja

::: info
Nie martw się, to również jest proste, wymaga tylko więcej cierpliwości
:::
