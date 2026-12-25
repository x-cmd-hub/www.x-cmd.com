---
url: /pl/mod/mac/cookbook-2.md
---

# Izolacja sandbox dla ClaudeCode / OpenClaw — przewodnik po sandbox x-cmd

Gdy uruchamiasz na swoim Macu asystentów programistycznych AI, takich jak ClaudeCode czy OpenClaw, wykonują one różne polecenia — skrypty podane przez użytkownika, narzędzia firm trzecich i kod wygenerowany przez AI. Izolacja sandbox jest niezbędna, aby zapobiec **wykonaniu przez AI błędnych poleceń** (takich jak `rm -rf /`) oraz **kradzieży danych przez złośliwe skrypty** (klucze SSH, dane dostępowe do chmury).

`x mac sb` opakowuje natywne `sandbox-exec` systemu macOS, dając zestawy reguł i drobnoziarniste sterowanie uprawnieniami, dzięki czemu asystenci programistyczni AI mogą wykonywać polecenia zgodnie z **zasadą najmniejszych uprawnień**.

## Szybki start

### Zablokowanie dostępu do wrażliwych katalogów

```bash
# Zablokuj claude dostęp do kluczy SSH, Library itd.
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/Library" claude
```

### Zabezpieczenie przed usunięciem historii repozytorium

```bash
# Zablokuj zapis do ~/project/.git przez claude, aby uniknąć przypadkowego usunięcia historii repozytorium
x mac sb -9 -d w:~/project/.git claude
```

### Uruchamianie skryptów z minimalnymi uprawnieniami

```bash
# Zezwól tylko na odczyt katalogu ~/project
x mac sb -0 -a r:~/project -a x:/bin/bash bash ~/project/script.sh

# Wyłącz dostęp do sieci
x mac sb -9 --no-net curl --head https://x-cmd.com
```

## Po co sandbox?

Asystenci programistyczni AI stoją przed dwoma głównymi zagrożeniami:

1. **Halucynacje AI lub zatrucie kontekstu**: wykonanie błędnych poleceń typu `rm -rf /` albo manipulowanie przez wstrzyknięcie promptu
2. **Złośliwe skrypty**: potajemne wysyłanie danych użytkownika, odczytywanie kluczy SSH lub danych dostępowych do chmury

x mac sb ustanawia granicę bezpieczeństwa przez mechanizm sandbox-exec, ograniczając wszelkie problemy do najmniejszego możliwego zakresu.

## Scenariusze

### Scenariusz 1: Zablokowanie dostępu do wrażliwych katalogów

**Scenariusz**: wykonując zadania, ClaudeCode może spróbować uzyskać dostęp do Twoich kluczy SSH, danych dostępowych do chmury i innych wrażliwych danych.

**Rozwiązanie**: zablokuj dostęp do wrażliwych katalogów

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" -d "$HOME/.kube" claude
```

To pozwala ClaudeCode normalnie czytać i zapisywać pliki projektu, ale uniemożliwia dostęp do kluczy SSH i danych dostępowych do chmury.

### Scenariusz 2: Zablokowanie usuwania ważnych plików

**Scenariusz**: prosisz ClaudeCode o uporządkowanie projektu, a AI omyłkowo szykuje się do usunięcia katalogu `.git`.

**Rozwiązanie**: zablokuj usuwanie wskazanych katalogów

```bash
x mac sb -9 -d w:~/project/.git claude
```

Teraz nawet jeśli AI wykona `rm -rf .git`, operacja się nie powiedzie, a Ty nie stracisz historii wersji.

## Najczęściej zadawane pytania

### Q: Czy całkowite zablokowanie dostępu do sieci wpłynie na normalną pracę ClaudeCode?

Tak, wpłynie. ClaudeCode potrzebuje połączeń sieciowych, aby komunikować się ze swoim backendem. Jeśli dostęp do sieci zostanie całkowicie wyłączony, AI nie będzie w stanie działać.

Zaleca się korzystanie z **trybu czarnej listy**: użyj `-9`, aby domyślnie zezwalać na wszystko, a następnie blokuj tylko wrażliwe katalogi:

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" claude
```

### Q: Jak uniemożliwić AI wykonanie destrukcyjnych operacji zapisu?

Użyj `-d w:directory`, aby zablokować zapis do wskazanych katalogów. Na przykład, aby zezwolić tylko na odczyt w katalogu projektu i zablokować zapis:

```bash
x mac sb -9 -d w:~/project claude
```

### Q: Jaka jest różnica między zestawem reguł -9 a -0?

- `-9`: domyślnie zezwala na wszystko, użyj `-d`, aby blokować pojedyncze ścieżki (tryb czarnej listy, odpowiedni dla większości scenariuszy)
- `-0`: domyślnie blokuje wszystko, użyj `-a`, aby zezwalać pojedynczo (tryb białej listy, dla wysokich wymagań bezpieczeństwa)

### Q: Czy zestawy reguł i opcje uprawnień można łączyć?

Tak. Zestawy reguł dają uprawnienia podstawowe, a opcje uprawnień modyfikują je od góry. Na przykład:

```bash
x mac sb -3 -a ~ bash -c 'ls ~'
```

Zestaw reguł `-3` daje uprawnienia podstawowe, a `-a ~` dodatkowo przyznaje dostęp do katalogu domowego.

### Q: Jak podejrzeć wygenerowaną konfigurację sandbox do debugowania?

Użyj `--dryrun`, aby wypisać tylko konfigurację bez wykonywania, albo `--pp`, aby wypisać pełną politykę:

```bash
x mac sb --dryrun -9 -d "$HOME/.ssh" claude
```
