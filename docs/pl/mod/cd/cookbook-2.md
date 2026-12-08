---
url: /pl/mod/cd/cookbook-2.md
---

# x cd (2) - Powracanie do katalogów nadrzędnych

## Interaktywne wyszukiwanie katalogów nadrzędnych

Polecenie `c ...` jest aliasem polecenia `c -b`. Po wykonaniu `c ...` **x-cmd** udostępnia interaktywną aplikację, która pozwala wyszukiwać wszystkie katalogi nadrzędne i przechodzić do nich.

```sh
c ...
```

![c ...](/pl/image/mod/cd.2_1.webp)

W poleceniu `cd` znak `..` zwykle oznacza katalog nadrzędny. Dlatego **x-cmd** używa `...` do oznaczenia wszystkich katalogów nadrzędnych.


## Powracanie do katalogów nadrzędnych pasujących do słowa kluczowego

Wykonanie polecenia `c .../[keyword]` sprawia, że otwarta interaktywna aplikacja wyświetla tylko katalogi nadrzędne powiązane ze słowem kluczowym.

Na przykład, aby otwarta interaktywna aplikacja wyświetlała tylko katalogi nadrzędne, których ścieżka zawiera ciąg „src":

```sh
c .../src        # Równoważne poleceniu `c -b src`
```

![c .../src](/pl/image/mod/cd.2_2.webp)

