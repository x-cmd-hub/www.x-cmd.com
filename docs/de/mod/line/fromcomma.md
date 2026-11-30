---
url: /de/mod/line/fromcomma.md
---
# x line fromcomma

Eine durch Kommas getrennte Zeichenkette parsen und jedes Element in einer neuen Zeile ausgeben.


::: tip
Skripting: `fromcomma_`
:::


## Beispiele

Durch Kommas getrennte Werte parsen, jeden pro Zeile ausgeben.

```sh
x line fromcomma "a,b,c,d"
```

Durch Kommas getrennte Pfadliste parsen.

```sh
x line fromcomma "/usr/bin,/usr/local/bin,/bin"
```

## Verwendung

```sh
x line fromcomma
```