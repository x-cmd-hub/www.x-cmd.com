---
url: /pl/mod/hotkey/cookbook-1.md
---

# Nie umiesz napisać polecenia? Naciśnij Ctrl+X i pozwól pomóc AI

Czy zdarza Ci się przy wpisywaniu poleceń w terminalu:

- Argumenty polecenia są zbyt złożone, by je zapamiętać?
- Literówka wywołuje kolejne strony błędów i nie wiesz, co jest nie tak?
- Spędziłeś pół godziny na szukanie w Google, a nadal nie jesteś pewien poprawnej składni?

**Naciśnij Ctrl+X i pozwól pomóc AI!** To funkcja asystenta AI w terminalu z x-cmd. Wystarczy nacisnąć skrót klawiszowy, opisać, czego potrzebujesz, a AI podaje poprawne polecenie.

## Szybki start

```bash
# Skonfiguruj asystenta AI
x hotkey co init

# Przypisz asystenta AI do skrótu Ctrl+X
x hotkey use co
```

Po włączeniu **naciśnij Ctrl+X zawsze wtedy, gdy napotkasz błąd polecenia albo nie wiesz, jak je zapisać**.

## Przypadki użycia

### Scenariusz 1: Nie umiesz napisać polecenia

Chcesz usunąć pliki zmodyfikowane trzy dni temu, ale nie pamiętasz parametrów polecenia `find`. Naciśnij **Ctrl+X**, aby przywołać asystenta AI, a następnie wpisz swoją prośbę:

```
🤖: Chcę usunąć pliki zmodyfikowane trzy dni temu
```

AI natychmiast podaje poprawne polecenie:

```bash
find . -mtime +3 -type f -exec rm {} \;
```

### Scenariusz 2: Nie rozumiesz komunikatów o błędach

Uruchamiasz polecenie `docker` i dostajesz strony angielskich błędów, czujesz się przytłoczony:

```
$ docker run nginx
docker: Error response from daemon: driver failed programming external connectivity on endpoint web:
Error starting userland proxy: listen tcp4 0.0.0.0:80: bind: address already in use.
```

Naciśnij **Ctrl+X**, aby przywołać AI, i wklej komunikat o błędzie:

```
🤖: Co oznacza ten błąd? Jak go naprawić?
```

AI natychmiast analizuje przyczynę i podaje rozwiązanie:

```
Port 80 jest zajęty. Zatrzymaj proces, który go używa, albo użyj innego portu:
docker run -p 8080:80 nginx
```

**Koniec z kopiowaniem komunikatów o błędach do wyszukiwarki!**

### Scenariusz 3: Polecenia międzyplatformowe

W pracy używasz macOS, a w domu serwera z Linuksem — niektóre parametry poleceń się różnią:

```
$ tar -I pigz -cf archive.tar.gz folder/
tar: unrecognized option '-I'
```

Naciśnij **Ctrl+X**, aby przywołać AI, i opisz swój problem:

```
🤖: Dlaczego to polecenie nie działa na macOS?
```

AI wie, że jesteś na macOS, i podaje zgodną alternatywę:

```
macOS nie ma pigz. Użyj wbudowanego gzip:
tar -czvf archive.tar.gz folder/
```

## Na tle wyszukiwania w przeglądarce

| Scenariusz | Wyszukiwanie w przeglądarce | Naciśnięcie Ctrl+X |
|----------|---------------|--------------|
| Sprawdzenie składni polecenia | Wyszukaj „linux delete files modified 3 days ago", przewinaj wyniki, porównuj, który jest poprawny | Opisz, czego potrzebujesz, a AI od razu podaje odpowiedź |
| Naprawienie błędów | Skopiuj błąd → wklej w wyszukiwarkę → znajdź blog → porównaj rozwiązania | Wklej błąd do AI → natychmiast otrzymaj rozwiązanie |
| Sprawdzenie użycia parametrów | Wyszukaj „tar command parameters" → przeczytaj długie strony man | Zapytaj AI → proste wyjaśnienie po chińsku |

**Zyski w efektywności:**

- Bez przełączania się między oknami (przeglądarka ↔ terminal)
- Bez reklam i spamu do przewijania
- AI zna Twój system, więc odpowiedzi są trafniejsze

## Najczęściej zadawane pytania

### Q: Naciśnięcie Ctrl+X nic nie robi?

- Najpierw uruchom `x hotkey use co`, aby włączyć funkcję
- Bash 3.x wymaga dwukrotnego naciśnięcia Ctrl+X; Bash 4.x/Zsh wystarczy raz
- Upewnij się, że używasz Basha albo Zsh

### Q: Czy muszę skonfigurować klucz API?

Tak. Przy pierwszym użyciu zostaniesz poproszony o skonfigurowanie klucza API dostawcy AI (OpenAI, Claude itd.).

### Q: Jakich dostawców AI obsługuje?

Obsługuje główne usługi AI: OpenAI, Claude, DeepSeek, Gemini, Tongyi Qianwen i inne.
