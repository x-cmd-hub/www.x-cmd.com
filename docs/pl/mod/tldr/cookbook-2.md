---
url: /pl/mod/tldr/cookbook-2.md
---

# TLDR w epoce AI

Obecnie istnieje wiele rozwiązań do wyszukiwania i generowania poleceń przy użyciu dużych modeli językowych (LLM).

Na przykład [moduł co `alias ,=co`)](/pl/mod/co.md) lub [`@gemini`](/pl/mod/gemini.md) dostarczane przez x-cmd potrafią generować inteligentne polecenia:

```bash
, utwórz repozytorium gitlab
```

```bash
@gemini utwórz repozytorium gitlab
```

## Unikaj halucynacji LLM: połącz się z TLDR dla większej wiarygodności

W przypadku niszowych lub złożonych poleceń LLM może wygenerować nieprawidłowe lub "zmyślone" polecenia. W takiej sytuacji możesz podać autorytatywną treść TLDR jako wiedzę uzupełniającą dla LLM, co podnosi trafność generowanych wyników.

```bash
x tldr gh-issue | @gemini -p "utwórz wszystkie issues oznaczone etykietą beginner"
```

## Jako baza wiedzy: szybko filtruj i rozumiej powiązane polecenia

TLDR to również doskonała baza wiedzy o poleceniach. Możesz użyć wyszukiwania rozmytego, aby szybko filtrować i rozumieć powiązane polecenia:

```bash
x tldr fz
```

## Wzbogac wyszukiwanie rozmyte za pomocą wyszukiwarek

Możesz też połączyć się z wyszukiwarkami, aby jeszcze bardziej poprawić doświadczenie wyszukiwania rozmytego:

```bash
x tldr bing
```
