---
url: /de/mod/seq.md
---
# x seq

Erzeugt Zahlenfolgen mit derselben Funktionalität wie GNU seq, aber mit kompakter, durch Doppelpunkte getrennter Bereichssyntax (`start:step:end`) und der Möglichkeit, für jedes Element Shell-Befehle aufzurufen oder Funktionen einzuspeisen.



Unterschiede zu GNU seq:
- Verwendet `:` als Bereichstrenner — `x seq 1:10` statt `seq 1 10`
- Unterstützt Shell-Aufrufe — ein Shell-Ausdruck, ein `eval`-Befehl oder ein Funktionsname kann übergeben werden, um jede Zahl zu verarbeiten
- Unterstützt awk-Inline-Code — mit `{ ... }` wird awk für Iteration und Verarbeitung verwendet
- Standardmäßig reine Shell-Schleife — kein Overhead durch externe Prozesse, ideal für kleine Bereiche


::: tip
Im awk-Modus heißt die Schleifenvariable `e`. Schreibe `{ print e ** 2; }`, um Quadrate auszugeben.
:::

::: tip
Mit dem Präfix `awk` kann ein vollständiges awk-Programm mit BEGIN/END-Blöcken übergeben werden: `x seq awk 1:10 '...'`.
:::

::: tip
Bereichssyntax: `end` → 1 bis end; `start:end` → start bis end (automatischer Schritt); `start:step:end` → volle Kontrolle.
:::

::: tip
Absteigende Folgen werden automatisch erkannt: `x seq 10:1` erzeugt 10, 9, …, 1 (Schritt wird -1).
:::

::: tip
Verwendet standardmäßig eine reine Shell-Schleife (kein externer Befehl) — vermeidet den Startaufwand von Prozessen bei kleinen Bereichen. Nutze den awk-Modus `{ ... }` für große Datenmengen oder komplexe Verarbeitung.
:::

::: tip
Absteigende Folgen werden automatisch erkannt (z. B. erzeugt `x seq 10:1` 10 bis 1). GNU seq benötigt einen expliziten negativen Schritt (`seq 10 -1 1`) — `seq 10 1` liefert keine Ausgabe. BSD seq leitet die Richtung wie `x seq` ab.
:::


## Beispiele

Gibt die Zahlen 1 bis 10 aus (wie `seq 1 10`).

```sh
x seq 10
```

Gibt die Zahlen 5 bis 10 aus.

```sh
x seq 5:10
```

Gibt die Zahlen 10 bis 1 absteigend aus (automatischer Schritt -1).

```sh
x seq 10:1
```

Gibt die Zahlen 0, 5, 10, …, 50 mit Schritt 5 aus.

```sh
x seq 0:5:50
```

Gibt mit awk-Inline-Code die Quadrate von 1 bis 10 aus.

```sh
x seq 1:10 '{ print e ** 2; }'
```

Gibt Quadrate mithilfe eines Shell-Arithmetik-Ausdrucks aus.

```sh
x seq 1:10 '"$((e**2))"'
```

Gibt die Zahlen 001 bis 010 mit führenden Nullen aus.

```sh
x seq 1:10 eval 'printf "%03d\n" "$e"'
```

Verwendet eine Shell-Funktion, um jede Zahl zu verarbeiten.

```sh
pow(){ printf "%s\n" "$((e**2))"; }; x seq 1:10 pow
```

Vollständiger awk-Modus mit BEGIN-Block — akkumuliert A während der Iteration.

```sh
x seq awk 1:10 '{ print (A+=10) "\t" e }; BEGIN{ A=1; }'
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x seq awk](/de/mod/seq/awk.md) | Mit `x seq awk <range> '<awk-body>'` wird ein vollständiges awk-Programm ausgeführt. Die Iteration steuert awk intern. Der awk-Rumpf sollte den Rumpf einer Funktion `iter(e)` definieren (Standard: `{ print e; }`). BEGIN/END-Blöcke können für Initialisierung und Abschluss angegeben werden. |
