---
url: /pl/mod/codex/cookbook-1.md
---

# `x codex` - Bez barier z Codex, jedno polecenie łączy DeepSeek/Kimi/Zhipu, zamienia terminal w inteligentnego asystenta programowania!

Ten przewodnik pomoże Ci w kilka minut zrozumieć najczęstsze funkcje x codex i szybko zacząć pracę z OpenAI Codex, poznając potężne możliwości inteligentnego agenta programistycznego.

## 1. Zero barier! Automatyczna instalacja i uruchomienie OpenAI Codex

::: tip
Nie musisz ręcznie instalować Codex
:::

**Nie musisz ręcznie instalować Codex**. Gdy uruchomisz polecenie x codex, x-cmd automatycznie wykryje, czy Codex jest zainstalowany w bieżącym środowisku.
Jeśli jeszcze nie jest, x-cmd automatycznie pobierze go, zainstaluje i skonfiguruje za Ciebie — przez cały proces nie jest potrzebna żadna ręczna operacja. Nie musisz ręcznie wdrażać Node.js ani obsługiwać instalacji zależności.

## 2. Wolność modeli! Połącz ChatGPT, DeepSeek, Kimi, Zhipu i inne modele AI

### Podłączenie modeli ChatGPT

Codex domyślnie używa modeli z serii ChatGPT (takich jak gpt-5-codex, gpt-5 itd.). Aby z nich korzystać, musisz zalogować się kontem ChatGPT albo skonfigurować API Key.

Sposób logowania: przy pierwszym uruchomieniu x codex system automatycznie poprosi Cię o zalogowanie. Możesz wybrać jedną z poniższych metod:

::::ul
:::li Logowanie kontem ChatGPT
Odpowiednie dla użytkowników z subskrypcją ChatGPT Plus lub Team. Wystarczy zalogować się kontem ChatGPT, bez dodatkowej konfiguracji
:::

:::li Połączenie przez API Key
Odpowiednie dla deweloperów i użytkowników enterprise. Rozliczane według faktycznego zużycia, może zapewnić wyższą współbieżność i limity wywołań
:::
::::

![1](/pl/image/mod/codex.1_1.webp)

Po zakończeniu logowania Twoje dane uwierzytelniające zostaną automatycznie zaszyfrowane i zapisane lokalnie. Nie trzeba logować się ponownie przy kolejnym użyciu — system automatycznie odczyta zapisane dane.

### Podłączenie DeepSeek/Kimi i innych modeli

::: warning Ważna uwaga
Od Codex v0.80.0+ Codex używa Responses API jako jedynego interfejsu wnioskowania i nie obsługuje już API chat/completions. Jeśli Twój docelowy model nie obsługuje Responses API (na przykład DeepSeek), skorzystaj z jednego z poniższych rozwiązań:

1. **Obniżenie wersji**: użyj `x env use codex=v0.80.0`, aby przejść na starszą wersję
2. **Alternatywa**: użyj Claude Code z docelowym modelem

Powiązane dyskusje:
- [x-cmd/issues/363](https://github.com/x-cmd/x-cmd/issues/363)
- [openai/codex/discussions/7782](https://github.com/openai/codex/discussions/7782)
:::

Poza modelami z serii ChatGPT x codex obsługuje także podłączanie innych modeli AI jako zaplecza dla Codex.

Na przykład łatwo przełączysz Codex na model DeepSeek:
```bash
x deepseek init
x codex ds
```

![2](/pl/image/mod/codex.1_2.webp)

Po wykonaniu powyższych poleceń Codex automatycznie użyje modelu DeepSeek do rozmowy i wspierania w programowaniu. Podobnie możesz podłączyć Kimi, Zhipu i inne modele, zależnie od potrzeb.

::: info
Bardziej szczegółowe sposoby podłączania modeli znajdziesz w odpowiedniej dokumentacji
:::

Bardziej szczegółowe sposoby podłączania modeli znajdziesz w odpowiedniej dokumentacji:
- [Podłączenie modelu DeepSeek](/pl/mod/codex/cookbook-2.md)

## 3. Rozszerzaj umiejętności AI! Zarządzaj Codex Agent Skills za pomocą x-cmd

Codex oficjalnie obsługuje mechanizm Agent Skills, który pozwala lepiej radzić sobie z konkretnymi złożonymi zadaniami dzięki rozszerzonym Skills, takim jak pisanie dokumentacji technicznej zgodnie z wytycznymi marki, zaawansowana analiza danych czy recenzja kodu według najlepszych praktyk. Skills te możesz zarządzać poleceniem `skill` modułu `x codex`. Oto typowe przykłady użycia:

1. Sprawdzenie dostępnych skills profesjonalnych: poleceniem `x codex skill ll` możesz wyświetlić listę Agent Skills udostępnianych przez **platformę x-cmd i społeczność**.
2. Dodanie skillu profesjonalnego do Claude Code: po ustaleniu potrzebnych skilli użyj polecenia `x codex skill use`, aby szybko zainstalować je z repozytorium zdalnego lub ze ścieżki lokalnej.

Więcej informacji o `x codex skill` znajdziesz w poniższym artykule:
- [x codex skill - zarządzanie profesjonalnymi skills agentów AI](/pl/mod/codex.md)
