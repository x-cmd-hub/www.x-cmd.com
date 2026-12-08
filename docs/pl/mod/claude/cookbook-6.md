---
url: /pl/mod/claude/cookbook-6.md
---

# Samouczek bramki wielomodelowej OpenRouter dla Claude Code - przewodnik konfiguracji x claude openrouter

[OpenRouter](https://openrouter.ai) to zunifikowana bramka API dla modeli LLM, która stawia za jednym interfejsem zgodnym z OpenAI setki modeli dostawców takich jak Anthropic, OpenAI, Google, Meta i DeepSeek. Ten samouczek przeprowadza Cię przez całą integrację z `x claude openrouter`.

## 🚀 Szybki start

Cały proces to tylko trzy kroki: pobierz klucz → zainicjuj konfigurację → uruchom Claude Code.

::::ol
:::li Zdobądź API Key OpenRouter
Przejdź do [openrouter.ai/keys](https://openrouter.ai/keys), zarejestruj się i utwórz nowy API Key. Zalecamy stworzenie osobnego klucza dla Claude Code, aby później móc zarządzać użyciem i limitami z podziałem na cele.
:::

:::li Skonfiguruj OpenRouter
Wystarczy jedno polecenie, aby wejść w konfigurację interaktywną:
```bash
x openrouter init
```
System poprosi Cię o wklejenie właśnie otrzymanego API Key, a przy okazji pozwoli ustawić domyślny model główny i model subagentów. Po zakończeniu konfiguracji x-cmd bezpiecznie zapisuje klucz, punkt końcowy i modele domyślne w zmiennych środowiskowych, z których korzystają `x claude openrouter` i inne moduły związane z OpenRouter.

![1](/pl/image/mod/claude.4_1.webp)
:::

:::li Uruchom Claude Code
Po inicjalizacji wpisz w terminalu:
```bash
x claude openrouter
```
x-cmd automatycznie wstrzyknie następujące zmienne środowiskowe do procesu Claude Code:

- `ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1` — kieruje żądania do bramki OpenRouter
- `ANTHROPIC_AUTH_TOKEN=<your OpenRouter Key>` — zastępuje oficjalne uwierzytelnianie
- `ANTHROPIC_MODEL` — domyślny model główny używany przy starcie
- `ANTHROPIC_SMALL_FAST_MODEL` — lekki model używany przez subagentów

Po uruchomieniu możesz rozmawiać z Claude Code dokładnie jak wcześniej: odczyt i zapis plików, wyszukiwanie kodu, polecenia terminala, Agent Skills i pozostałe możliwości pozostają nietknięte przez podmianę zaplecza.
:::
::::

## 🧠 Przełączanie modeli wewnątrz Claude Code

Prawdziwą wartością bramki OpenRouter jest „jeden punkt końcowy, wiele modeli". Po podłączeniu możesz przełączać model bazowy bez restartowania Claude Code:

- **Wybierz przed uruchomieniem**: podczas `x openrouter init` wskaż model główny i model subagentów — na przykład `anthropic/claude-sonnet-4.5`, `openai/gpt-5.4`, `google/gemini-2.5-pro`, `deepseek/deepseek-chat` itd.
- **Przełącz w locie**: w rozmowie z Claude Code użyj polecenia `/model`, aby wybrać model dla bieżącej sesji — przełączenie działa natychmiast.
- **Porównuj w razie potrzeby**: w tym samym projekcie używaj różnych modeli do różnych podzadań (na przykład Claude do projektowania architektury, tańszego modelu Flash do uzupełniania kodu i drobnych zadań).

Pełny katalog modeli jest dostępny pod adresem [openrouter.ai/models](https://openrouter.ai/models), wraz z filtrami ceny, długości kontekstu, obsługi wywołań narzędzi i wieloma innymi.

## ❓ Najczęściej zadawane pytania (FAQ)

### 💸 P1: Ile kosztuje korzystanie z OpenRouter?

OpenRouter stosuje przejrzyste rozliczanie oparte na tokenach i zwykle jest tańsze niż wywoływanie API dostawców bezpośrednio. Użycie i koszty możesz śledzić w czasie rzeczywistym w konsoli OpenRouter.

### 🛠️ P2: Czy oryginalne funkcje Claude Code zostaną naruszone?

Nie. `x claude openrouter` podmienia wyłącznie silnik wnioskowania. Kluczowe możliwości Claude Code — operacje na plikach, wyszukiwanie kodu, wykonywanie poleceń terminala i inne — zostają w pełni zachowane.

### 🚀 P3: Który model będzie dla mnie najlepszy?

To zależy od Twoich potrzeb:
- Zależy Ci na najnowszym stosie technologicznym → **GPT-5**
- Najbardziej zależy Ci na jakości kodu i architekturze → **Claude 4.5 Sonnet**
- Potrzebujesz dobrego wsparcia wielojęzycznego → **Gemini Pro**
- Wolisz ekosystem open source → **Llama 3**

Zalecamy wypróbowanie różnych modeli w realnych projektach, aby znaleźć partnera AI najlepiej pasującego do Twojego przepływu pracy.
