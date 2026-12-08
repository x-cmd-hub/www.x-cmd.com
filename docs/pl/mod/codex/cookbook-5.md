---
url: /pl/mod/codex/cookbook-5.md
---

# `x codex doubao` - Podłączenie Codex do Volcano Ark Coding Plan bez konta ChatGPT

`x codex doubao` uruchamia Codex z Volcano Ark Coding Plan: nie jest wymagane konto ChatGPT i nie trzeba edytować `~/.codex/config.toml`.

## Szybki start

```bash
x doubao --cfg codingapikey=<your Coding Plan API key>
x codex doubao
```

Jeśli jeszcze nie masz klucza, zasubskrybuj [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan), a następnie utwórz klucz na [stronie zarządzania kluczami API](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey). Plan jest gotowy od razu po zakupie, bez osobnej konfiguracji modelu ani punktu końcowego wnioskowania. Klucz subskrypcyjny Coding Plan zapisz jako `codingapikey`, a nie jako zwykły `apikey` rozliczany za zużycie.

Przy pierwszym uruchomieniu x-cmd automatycznie zainstaluje Codex, jeśli nie jest jeszcze dostępny. Rozmowy, zatwierdzanie poleceń i polityki sandbox działają tak samo jak w natywnym Codex.

Jeśli wolisz nie zapisywać klucza w pliku konfiguracyjnym, przekaż go przez zmienną środowiskową:

```bash
export DOUBAO_API_KEY="<your Coding Plan API key>"
x codex doubao
```

Aby skonfigurować interaktywnie, uruchom `x doubao init` i uzupełnij klucz, model oraz ustawienia proxy.

Modelem domyślnym jest `doubao-seed-evolving`, a żądania korzystają z dedykowanego punktu końcowego Coding Plan Responses API.

## Przełączanie modeli

Plan łączy kilka popularnych modeli programistycznych, a model możesz przełączyć w dowolnym momencie:

| Model | Pozycjonowanie |
|------|------|
| `doubao-seed-evolving` | Domyślny; routing Auto wybierający model dla każdego zadania |
| `doubao-seed-2.1-pro` | Flagowy model programistyczny Doubao |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | Lekkie i szybkie, do rutynowych zadań |
| `deepseek-v4-pro` / `deepseek-v4-flash` / `deepseek-v4.1-flash` | Seria DeepSeek V4 |
| `glm-5.3` / `glm-5.3-flash` | Seria Zhipu GLM |
| `kimi-k3.1-pro` / `kimi-k3` | Seria Kimi |

Przełącz model, zmieniając ustawienie `model` w module doubao:

```bash
x doubao --cfg model=deepseek-v4-pro
```

Klucza nie trzeba wprowadzać ponownie; zmiana zadziała przy następnym uruchomieniu `x codex doubao`. Aby sprawdzić aktualnie zapisaną konfigurację:

```bash
x doubao --cfg cat
```

## Przekazywanie dodatkowych argumentów do Codex

Argumenty po `x codex doubao` są przekazywane do polecenia `codex` bez zmian, więc zwykłe flagi Codex nadal działają:

```bash
# Tryb full-auto: pytaj o zgodę tylko wtedy, gdy polecenie się nie powiedzie
x codex doubao --full-auto

# Uruchom pojedyncze zadanie bez interakcji
x codex doubao exec "Dodaj testy jednostkowe dla funkcji pomocniczych w tym repozytorium"
```

## FAQ

:::details Czym jest Volcano Ark Coding Plan? {open}

To usługa abonamentowa z Volcano Engine: stała opłata miesięczna daje duży limit użycia zamiast rozliczania za tokeny. Plan łączy kilka popularnych modeli programistycznych — Doubao Seed, DeepSeek, GLM i Kimi — za jednym dedykowanym punktem końcowym zgodnym z protokołem OpenAI Responses, więc Codex CLI działa z nim bez zmian.
:::

:::details Dlaczego `codingapikey`, a nie `apikey`? {open}

Volcano Ark używa dwóch niezależnych zestawów poświadczeń. `apikey` to zwykły klucz API dla punktu końcowego rozliczanego za zużycie `https://ark.cn-beijing.volces.com/api/v3`; `codingapikey` to klucz subskrypcyjny Coding Plan dla dedykowanego punktu końcowego `https://ark.cn-beijing.volces.com/api/coding/v3`, korzystającego z limitu planu. `x codex doubao` odczytuje `codingapikey`; zwykły klucz zakończy się błędem uwierzytelnienia.
:::

:::details Jaki model jest używany domyślnie i jak go przełączyć? {open}

Domyślnie jest to `doubao-seed-evolving`, czyli model Ark Auto, który kieruje każde zadanie do odpowiedniego modelu bazowego. Przełącz poleceniem `x doubao --cfg model=<model>`, na przykład `x doubao --cfg model=deepseek-v4-pro`; zadziała przy następnym uruchomieniu `x codex doubao`.
:::

:::details Czy potrzebuję konta ChatGPT? Czy działa bezpośrednio w sieciach Chin kontynentalnych? {open}

Konto ChatGPT nie jest potrzebne. `x codex doubao` wymusza uwierzytelnianie kluczem API przy uruchomieniu, więc wystarczy klucz Coding Plan. Punkt końcowy `ark.cn-beijing.volces.com` jest hostowany w regionie Pekin Volcano Engine i jest osiągalny bezpośrednio z Chin kontynentalnych bez proxy.
:::

:::details Jak zdiagnozować problem z uwierzytelnianiem? {open}

Najpierw uruchom `x doubao --cfg cat`, aby potwierdzić, że `codingapikey` i `model` są zapisane poprawnie. Następnie upewnij się, że klucz należy do konta z aktywną subskrypcją Coding Plan — zwykły klucz rozliczany za zużycie nie może korzystać z punktu końcowego planu. Na koniec sprawdź, czy punkt końcowy nie został zmieniony na `https://ark.cn-beijing.volces.com/api/v3`, który nie korzysta z limitu planu.
:::

:::details Czym różni się `x codex doubao` od `x codex ds`? {open}

`x codex ds` łączy się z oficjalnym API DeepSeek (`api.deepseek.com`), a rozliczenia przechodzą przez Twoje konto DeepSeek. `x codex doubao` łączy się z Volcano Ark Coding Plan, gdzie zużycie pochodzi z limitu Twojej subskrypcji, a ten sam plan oferuje też GLM, Kimi i inne modele. Oba uruchomienia korzystają z nadpisań `--config` i nie przeszkadzają sobie nawzajem.
:::

:::details Czym to się różni od ręcznej edycji `config.toml`? {open}

Ręczna metoda opisana w [oficjalnym przewodniku konfiguracji](https://www.volcengine.com/docs/82379/2556056) Volcano Engine zapisuje `model_provider`, `base_url`, `wire_api` i inne pola w `~/.codex/config.toml`, więc powrót do ChatGPT lub DeepSeek wymaga kolejnej edycji. `x codex doubao` używa `--config`, aby wstrzyknąć punkt końcowy Coding Plan, model i `DOUBAO_API_KEY` wyłącznie na czas bieżącego uruchomienia. Pozostawia globalną konfigurację Codex nietkniętą i może współistnieć z `x codex` i [`x codex ds`](/pl/mod/codex/cookbook-2.md).
:::
