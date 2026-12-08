---
url: /pl/mod/claude/cookbook-1.md
---

# Przewodnik szybkiego startu Claude Code - samouczek x claude

Ten przewodnik pomoże Ci w kilka minut zrozumieć najczęstsze funkcje x claude i szybko zacząć pracę z Claude Code, poznając możliwości inteligentnego agenta programistycznego.

## 1. Zero barier! Automatyczna instalacja i uruchomienie Claude Code

**Nie musisz ręcznie instalować Claude Code**. Gdy uruchomisz polecenie x claude, x-cmd automatycznie wykryje, czy Claude Code jest zainstalowany w bieżącym środowisku.
Jeśli jeszcze nie jest, x-cmd automatycznie pobierze go, zainstaluje i skonfiguruje za Ciebie — przez cały proces nie jest potrzebna żadna ręczna operacja. Nie musisz ręcznie wdrażać Node.js ani obsługiwać instalacji zależności.

## 2. Wolność modeli! Połącz Claude, DeepSeek, Gemini, ChatGPT, Kimi, GLM i inne modele AI

### Podłączenie oficjalnych modeli Claude

Claude Code domyślnie używa modeli z serii Claude od Anthropic (takich jak Claude Sonnet 4.5, Claude Opus 4.1 itd.). Korzystanie z tych modeli wymaga zalogowania się na konto Claude.

- Sposoby logowania: przy pierwszym uruchomieniu x claude system automatycznie poprosi Cię o zalogowanie. Możesz wybrać:
    * Konto Claude.ai (zalecane): odpowiednie dla użytkowników z subskrypcją indywidualną. Wystarczy zalogować się kontem Claude.ai, bez dodatkowej konfiguracji.
    * Konto Claude Console: odpowiednie dla deweloperów i użytkowników enterprise. Logowanie przez API Key, rozliczane według faktycznego zużycia, co daje bardziej elastyczne metody płatności i wyższe limity użycia.

![1](/pl/image/mod/claude.1_1.webp)

Po zakończeniu logowania Twoje dane uwierzytelniające zostaną automatycznie zaszyfrowane i zapisane lokalnie. Nie trzeba logować się ponownie przy kolejnym użyciu — system automatycznie odczyta zapisane dane.

### Podłączenie DeepSeek/Gemini i innych modeli

Poza modelami z serii Claude x claude obsługuje także podłączanie innych modeli AI jako zaplecza dla Claude Code.

Na przykład łatwo przełączysz Claude Code na model DeepSeek:
```bash
x deepseek init
x claude ds
```

![2](/pl/image/mod/claude.1_2.webp)

Po wykonaniu powyższych poleceń Claude Code automatycznie użyje modelu DeepSeek do rozmowy i wspierania w programowaniu. Podobnie możesz podłączyć Gemini, Kimi, Zhipu i inne modele, zależnie od potrzeb.

Bardziej szczegółowe sposoby podłączania modeli znajdziesz w odpowiedniej dokumentacji:
- [Podłączenie modelu GLM](/pl/mod/claude/cookbook-2.md)
- [Podłączenie modelu DeepSeek](/pl/mod/claude/cookbook-5.md)

## 3. Terminalowe czary sztuki! Wywoływanie x-cmd w rozmowie z Claude Code

Claude Code ma wbudowane możliwości wykonywania poleceń terminala. W rozmowie możesz bezpośrednio wywoływać polecenia `x`, aby wykonać operacje systemowe lub skrypty. Konkretnie:

![3](/pl/image/mod/claude.1_3.webp)

1. Użyj klawisza `!` w rozmowie z Claude Code, aby wejść w tryb Bash (tryb Bash).
2. W polu rozmowy wpisz dalej polecenie `x`, które chcesz wykonać (na przykład polecenie `x ip`). Po naciśnięciu Enter Claude Code wykona polecenie w środowisku terminala i automatycznie włączy jego wynik do kontekstu rozmowy do dalszej analizy, formatowania lub przetwarzania.

Możesz też poprosić Claude Code o samodzielne wywołanie wiersza poleceń, wspominając w rozmowie o x-cmd:

```bash
> Użyj x-cmd, aby pobrać i przeanalizować informacje o interfejsach sieciowych
```

Claude Code generuje polecenia na podstawie instrukcji, wykonuje je i zwraca uporządkowane wyniki.

## 4. Rozszerzaj umiejętności AI! Zarządzaj Claude Agent Skills za pomocą x-cmd

Claude Code obsługuje mechanizm Agent Skills, który pozwala lepiej radzić sobie z konkretnymi złożonymi zadaniami dzięki rozszerzonym Skills, takim jak pisanie dokumentacji technicznej zgodnie z wytycznymi marki, zaawansowana analiza danych czy recenzja kodu według najlepszych praktyk. Skills te możesz zarządzać poleceniem `skill` modułu `x claude`. Oto typowe przykłady użycia:

1. Sprawdzenie dostępnych skills profesjonalnych: poleceniem `x claude skill ll` możesz wyświetlić listę Agent Skills udostępnianych przez **platformę x-cmd i społeczność**.
2. Dodanie skillu profesjonalnego do Claude Code: po ustaleniu potrzebnych skilli użyj polecenia `x claude skill use`, aby szybko zainstalować je z repozytorium zdalnego lub ze ścieżki lokalnej.

![4](/pl/image/mod/claude.1_4.webp)

> Ważne: po zakończeniu instalacji koniecznie uruchom ponownie Claude Code, aby nowe Agent Skills zostały poprawnie wczytane i aktywowane.

Więcej informacji o `x claude skill` znajdziesz w poniższym artykule:
- [x claude skill - zarządzanie profesjonalnymi skills agentów AI](/pl/mod/claude.md)
