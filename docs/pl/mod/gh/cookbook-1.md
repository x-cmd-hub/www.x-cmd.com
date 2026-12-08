---
url: /pl/mod/gh/cookbook-1.md
---

# Podstawowe użycie


::: tip
Dlaczego wymyślać koło od nowa? Jakie ma przewagi nad gh?
:::

1. `x gh` jest używane wewnętrznie od dawna (od 2021) i integruje wiele funkcji.
2. Lżejsze, wbudowane w pakiet instalacyjny x-cmd o wielkości 1 MB; zależy tylko od curl.
3. Chcemy mieć spójniejszy TUI i interakcję. Tego samego wzoru używamy do CLI dla gitlaba, gitee, codeberga, gitei i forgejo.

## x-cmd wprowadza pakiet gh

Zwróć uwagę, że x-cmd umożliwia też wygodne korzystanie z oficjalnego polecenia gh:

::::ul
::: li Włącz oficjalny pakiet `gh`

```bash
x env use gh
```
:::

::: li Wypróbuj `gh` w bieżącej sesji

```bash
x env try gh  # Albo aktywuj tylko w bieżącej sesji
```
:::
::::
