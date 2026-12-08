---
url: /pl/mod/claude/cookbook-5.md
---

# Włącz tryb Max i kontekst 1M w DeepSeek-V4-Pro, wykorzystaj całą moc flagowego modelu z Chin

DeepSeek-V4-Pro to obecnie najsilniejszy chiński model do kodowania:

- **Najlepsza wydajność w kodzie**: Codeforces 3206 (przewyższając GPT-5.4), LiveCodeBench 93.5, SWE Verified 80.6%
- **Kontekst o milionie tokenów**: okno kontekstu 1M, bez trudu radzi sobie z dużymi bazami kodu
- **Tryb rozumowania Max**: znacząco głębsze rozumowanie po włączeniu, zoptymalizowane pod złożone zadania programistyczne

`x claude ds` ma z pudełka skonfigurowany tryb Max i kontekst 1M — bez ręcznego dostrajania.

## Szybki start

### Krok 1: Skonfiguruj API Key DeepSeek

Po uzyskaniu API Key z [platformy DeepSeek](https://platform.deepseek.com/api_keys) skonfiguruj go jednym poleceniem:

```bash
x deepseek --cfg apikey=<DeepSeek API Key>
```

### Krok 2: Uruchom Claude Code

```bash
x claude ds
```

To wszystko.

## Najczęściej zadawane pytania (FAQ)

### P: Co automatycznie konfiguruje `x claude ds`?

`x claude ds` obsługuje trzy rzeczy pod maską:

| Konfiguracja | Wartość ustawiana automatycznie | Cel |
|--------|-----------|------|
| Model | `deepseek-v4-pro[1m]` | Aktywuje okno kontekstu o milionie tokenów |
| Tryb rozumowania | `max` | Włącza najsilniejsze możliwości rozumowania |
| Model subagentów | `deepseek-v4-flash` | Automatycznie przełącza na lekki model przy prostych zadaniach, równoważąc szybkość i koszt |

Tryb `max` dramatycznie zwiększa głębokość rozumowania, pozwalając modelowi zastanowić się dokładniej przed odpowiedzią. Poprawa jest szczególnie widoczna przy złożonych algorytmach, refaktoryzacjach obejmujących wiele plików i trudniejszych naprawach błędów.

### P: Dlaczego DeepSeek-V4-Pro z trybem Max to najlepszy wybór do kodowania?

Cennik API DeepSeek-V4-Pro to zaledwie 1/5 do 1/10 cen głównych międzynarodowych modeli. Deweloperzy regularnie korzystający z programowania z pomocą AI mogą długoterminowo zaoszczędzić ponad 80% kosztów.

### P: Jak ustawić DeepSeek-V4-Pro jako domyślny model Claude Code?

Uruchom poniższe polecenie, aby zapisać konfigurację DeepSeek z `x claude ds` w `~/.claude/settings.json`. Od tego momentu każde polecenie `claude` będzie automatycznie korzystać z DeepSeek:

```bash
x claude use ds
```

### P: Czy muszę ręcznie włączać tryb Max albo kontekst 1M?

Nie. `x claude ds` używa modelu `deepseek-v4-pro[1m]` z domyślnie ustawionym nakładem rozumowania na `max` — bez żadnej konfiguracji.

### P: Jaka jest różnica między V4-Flash a V4-Pro?

| | V4-Pro | V4-Flash |
|---|---|---|
| Pozycjonowanie | Model flagowy, najsilniejsze możliwości w kodzie | Lekki, ekstremalna opłacalność |
| Liczba parametrów | 1.6T | 284B |
| Liczba aktywnych parametrów | 49B | 13B |
| Najlepszy do | Złożonej architektury, dużych refaktoryzacji | Codziennego uzupełniania kodu, prostych pytań i odpowiedzi |

`x claude ds` używa V4-Pro jako modelu głównego, a V4-Flash jako modelu subagenta, równoważąc wydajność i koszt.
