---
url: /pl/mod/skill0.md
---
# <span class="flex items-center justify-between gap-1"><span>x skill0</span> <span class="text-x-brand">🔥</span></span>

Skill0 to specjalna klasa skilli, zaprojektowana jako skill zero.

Aggreguje metawiedzę z różnych dziedzin, w tym najlepsze praktyki oraz konwencje danych/zachowania (np. rule, score).

Zmniejszamy gęstość informacji i namawiamy LLM, aby zależnie od bieżącego środowiska korzystał z narzędzi i w czasie rzeczywistym pobierał dane z dokumentacji pierwszej rzędu, z sieci i ze społeczności skilli (np. x rfc, x cve, x wkp, agent-browser), działał na podstawie zrozumienia i tworzył najlepiej dopasowany spersonalizowany zestaw skilli oraz pamięć.


::: tip Ogólne skills dostarczają aktualne przewodniki operacyjne, dane, wiedzę i metodologię (treści bogate, ale niekoniecznie na bieżąco aktualizowane).
Skill0 agreguje metawiedzę z różnych dziedzin (najlepsze praktyki + konwencje danych/zachowania, np. rule, score), niesie mniej (celowo) i namawia LLM, by używał właściwych narzędzi (x wkp / x rfc / x cve, przeglądarki, wyszukiwarki itp.) w celu zdobycia najnowszej wiedzy i praktyk najlepiej dopasowanych do bieżącego środowiska.
:::

::: tip LLM stale aktualizuje swoje dane treningowe, metodykę i łańcuch rozumowania, ale halucynacje danych nie mają rozwiązania — nie można oczekiwać kompresji bezstratnej. Skills społecznościowe i osobiste mogą być nieaktualne lub mieć problemy bezpieczeństwa.
Pomysł: wykorzystać zdolność LLM do ciągłej aktualizacji do czytania zewnętrznych skilli; po zrozumieniu zweryfikować je danymi pierwszego źródła i formalną logiką przy uwzględnieniu bieżącego środowiska i uformować spersonalizowany zestaw skilli oraz pamięć.
:::


## Przykłady

Wypisz wszystkie sub-skill.

```sh
x skill0 ls
```

Wyjście TSV do dalszego przetwarzania.

```sh
x skill0 ls --tsv
```

Rozwiąż ccal do jego ścieżki SKILL.md.

```sh
x skill0 which ccal
```

W formacie bucket/slug.

```sh
x skill0 which data/ccal
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x skill0 ls](/pl/mod/skill0/ls.md) | Wypisz katalog skill0. Tabela na TTY, TSV w potoku. |
| [x skill0 which](/pl/mod/skill0/which.md) | Rozwiąż nazwę sub-skill na jej ścieżkę bezwzględną. |
