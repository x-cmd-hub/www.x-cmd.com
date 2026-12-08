---
url: /pl/mod/git/cookbook-1.md
---

# x git - Narzędzie rozszerzające polecenie git

Jako deweloper pracujesz z Gitem każdego dnia? `x git` dodaje do natywnego Gita zestaw praktycznych funkcji, dzięki którym Twoja praca z Gitem staje się wydajniejsza.

## Szybki start

```sh
x git status          # Pokaż status
x git br              # Pokaż gałęzie
x git lg              # Pokaż historię commitów
```

## Rozszerzenie typowych operacji

Pożegnij żmudne operacje Gita:

::::ul
:::li `x git undo`
Cofnij ostatnią operację, czy to dodanie do indeksu, czy commit — łatwo wycofaj zmianę
:::

:::li `x git recent`
Zobacz ostatnio odwiedzane gałęzie, aby szybko się przełączać
:::

:::li `x git clean`
Usuń pliki nieśledzone z obsługą interaktywnego wyboru
:::
::::

## Operacje interaktywne

Interaktywny wybór za pomocą fzf:

```sh
x git add -p          # Interaktywne dodawanie do indeksu
x git br fz           # Interaktywny wybór gałęzi
x git checkout fz     # Interaktywne przełączenie gałęzi
```

## Szablony commitów

Ujednolic treść commitów, zaczynając od szablonów:

```sh
x git commit          # Commit według szablonu
x git cm "fix: bug"   # Szybki commit
```

## Rozszerzony log

Oglądaj bardziej intuicyjną historię commitów:

```sh
x git lg
```

## Referencja skrótów

| Polecenie | Opis |
|---------|-------------|
| `x git st` | status |
| `x git br` | gałąź |
| `x git co` | checkout |
| `x git lg` | rozszerzony log |

::: tip
`x git` jest w pełni zgodne z natywnymi poleceniami Gita. Możesz swobodnie korzystać zarówno z funkcji rozszerzonych, jak i z poleceń natywnych.
:::
