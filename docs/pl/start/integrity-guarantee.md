---
url: /pl/start/integrity-guarantee.md
---

# Używamy `hashsum` do gwarancji integralności kodu wersji

```sh
{
    x sha512 "$___X_CMD_ROOT_CODE/X"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/mod"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/adv"
} | x sha512
```

Ta wartość definiuje sumę bieżącej wersji. Można ją porównać z plikiem version_sum w katalogu `$___X_CMD_ROOT_METADATA`. Jeśli są niespójne, oznacza to, że kod bieżącej wersji został zmodyfikowany.

Integralność bieżącej wersji możesz też zweryfikować bezpośrednio poleceniem `x version verify`.
