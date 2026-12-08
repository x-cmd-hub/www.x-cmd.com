---
url: /pl/mod/last/cookbook-1.md
---

# x last - Podgląd rejestrów logowania/wylogowania użytkowników i restartów systemu

Polecenie `x last` służy do oglądania ostatnich rejestrów logowania i wylogowania użytkowników oraz rejestrów restartów systemu. Obsługuje wiele formatów wyjścia (JSON, CSV) i widoków (widok drzewa), dzięki czemu użytkownicy mogą wygodnie i szybko przeglądać oraz analizować informacje o logowaniach i wylogowaniach.

## Szybki start

Oto kilka typowych przykładów użycia polecenia `x last`:

::::ul
:::li Zobacz ostatnie rejestry logowania i wylogowania użytkowników
```bash
x last
```
:::

:::li Zobacz w formacie CSV
```bash
x last --csv
```
:::

:::li Zobacz w formacie JSON
```bash
x last --json
```
:::

:::li Zobacz rejestry restartów systemu
```bash
x last --reboot
```
:::

:::li Grupuj według restartów i wyświetlaj w widoku drzewa
```bash
x last --tree
```
:::
::::

## Formaty wyjścia i widoki

Polecenie `x last` obsługuje następujące formaty wyjścia i widoki:

::::ul
:::li Format domyślny
Wyświetla czasy logowania i wylogowania użytkowników, nazwy użytkowników i inne informacje w czytelnym formacie tabeli
:::

:::li Format JSON (`--json`)
Wypisuje dane w formacie JSON, ułatwiając ich przetwarzanie i analizę w programach
:::

:::li Format CSV (`--csv`)
Wypisuje dane w formacie CSV, ułatwiając import do arkuszy kalkulacyjnych
:::

:::li Widok drzewa (`--tree`)
Grupuje rejestry logowania i wylogowania użytkowników według restartów systemu i wyświetla je w strukturze drzewa, wyraźnie pokazując aktywność logowań w każdym cyklu restartu
:::
::::

## Użycie z innymi poleceniami

Polecenie `x last` można łączyć z innymi poleceniami `x-cmd`. Na przykład możesz połączyć je z `x grep`, aby odfiltrować rejestry logowania konkretnych użytkowników.

::: tip
Połączenie z `x grep` pozwala szybko znaleźć historię logowań konkretnych użytkowników
:::

## Więcej informacji

Polecenie `x last` oferuje bogaty zestaw funkcji, które pomagają lepiej zrozumieć aktywność logowań w systemie. Więcej informacji znajdziesz na stronie [https://x-cmd.com](https://x-cmd.com).
