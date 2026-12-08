---
url: /pl/mod/rfc/cookbook-1.md
---

# Wyszukiwanie RFC w wierszu poleceń z interaktywnym podglądem

## Interaktywny podgląd dokumentów RFC

**Dokumenty RFC (Request for Comments)** to autorytatywny zbiór standardów i praktyk internetu, obejmujący różne protokoły sieciowe, architektury systemów, najlepsze praktyki i nie tylko. Dzięki `x rfc` możesz szybko przeglądać i konsultować te dokumenty, bez ręcznego pobierania i wyszukiwania.

Wystarczy wykonać poniższe polecenie, aby otworzyć interaktywną aplikację i szybko obejrzeć podstawowe informacje o dokumencie RFC:

```sh
x rfc
```

![x rfc](/pl/image/mod/rfc.1_1.webp)

W aplikacji interaktywnej:

::::ul
:::li Lewa tabela
Przeglądaj identyfikatory i tytuły dokumentów RFC, aby szybko znaleźć szukany dokument
:::

:::li Prawe okno podglądu
Wyświetla najważniejsze informacje o dokumencie, takie jak autor, data publikacji, powiązane odwołania do innych RFC i inne
:::

:::li Następne kroki
Po wybraniu dokumentu i naciśnięciu Enter możesz zobaczyć pełną treść dokumentu w trybie podziału ekranu
:::
::::

## Przeglądanie konkretnych dokumentów RFC

Jeśli znasz już numer dokumentu RFC, możesz bezpośrednio zobaczyć jego pełną treść. Na przykład, aby otworzyć `RFC 1003`:

```sh
x rfc 1003
```

![x rfc 1003](/pl/image/mod/rfc.1_2.webp)

To bezpośrednio otworzy dokument RFC 1003, dzięki czemu szybko uzyskasz odpowiednie specyfikacje techniczne lub opisy standardów.

## Wyszukiwanie dokumentów RFC online

Jeśli nie jesteś pewien numeru dokumentu RFC i chcesz znaleźć treści powiązane z określonym tematem, możesz użyć `x rfc :` do wyszukiwania online.

To polecenie jest równoważne `x rfc ddgo` (skrót do wyszukiwarki DuckDuckGo), które znajdzie na stronie RFC dokumenty pasujące do tematu i pokaże wyniki wyszukiwania w interaktywnej aplikacji. Na przykład, aby znaleźć dokumenty RFC związane z CSV:

```sh
x rfc : csv
```

![x rfc : 1](/pl/image/mod/rfc.1_3.webp)
![x rfc : 2](/pl/image/mod/rfc.1_4.webp)

W aplikacji interaktywnej:

::::ul
:::li Lewa tabela
Wypisuje tytuły wyników wyszukiwania, aby szybko zrozumieć, jakie dokumenty są powiązane
:::

:::li Prawe okno podglądu
Wyświetla szczegółowe informacje o wynikach wyszukiwania, takie jak wstęp, URL i inne
:::

:::li Następne kroki
Po wybraniu wyniku i naciśnięciu Enter pojawi się skrócone menu kolejnych kroków, na przykład eksport wyników wyszukiwania albo otwarcie odpowiedniego URL w przeglądarce
:::
::::

::: tip
Użyj `x rfc :`, aby szybko przeszukiwać dokumenty RFC — bardzo wygodne
:::

---
[Więcej] Aby dowiedzieć się więcej o module rfc, odwiedź oficjalną stronę x-cmd - x-cmd.com/mod/rfc
