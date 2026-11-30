---
url: /de/mod/free/cookbook-5.md
---

# Warum sind die Speicherstatistiken von ps und top immer ungenau? x free hat die Antwort: PSS

Vielleicht ist es dir schon aufgefallen: Der Speicherbedarf aller Prozesse zusammen ergibt ein Vielfaches des tatsächlich vorhandenen RAM. Das ist ein inhärenter Fehler der RSS-Methode (Resident Set Size), die `ps` und `top` standardmäßig verwenden.

x free rechnet den Prozessspeicher standardmäßig mit PSS und umgeht damit diese Falle.

## PSS vs. RSS

- **RSS**: Zählt geteilten Speicher doppelt, was zu überhöhten Werten führt
- **PSS**: Teilt den Speicher anteilig auf und liegt damit näher am echten Wert

## Das PostgreSQL-Beispiel

![x free](/de/image/mod/free.1_2.webp)

Nehmen wir PostgreSQL. Diese Datenbank setzt stark auf geteilten Speicher — eine einzelne Tabellenabfrage oder ein Cache-Treffer kann Dutzende Prozesse gleichzeitig auf dieselbe Speicherregion lesen und schreiben lassen.

In ps siehst du vielleicht, dass sich der RSS aller postgres-Prozesse auf 413 MB summiert, x free meldet mit PSS dagegen nur 112 MB.

Der Grund: RSS zählt die Segmente des geteilten Speichers doppelt. Jeder postgres-Prozess rechnet den geteilten Speicher in seinen eigenen RSS ein, sodass die Summe um fast das 4-Fache überhöht ist. Mit der PSS-Berechnung von x free wird der geteilte Speicher anteilig auf die nutzenden Prozesse verteilt — 413 MB in RSS entsprechen etwa 112 MB in PSS und liegen damit viel näher an der tatsächlichen Belegung des physischen Speichers.

Wenn du also siehst, dass »dem Rechner noch freier RAM zur Verfügung steht, der Speicherbedarf aller Prozesse aber völlig durch die Decke schießt«, dann ist RSS mit hoher Wahrscheinlichkeit der Übeltäter.

## FAQ

### Q: Warum übersteigt der Speicherbedarf aller Prozesse zusammen den tatsächlichen physischen RAM so deutlich?

Das ist ein inhärenter Fehler von RSS. RSS zählt den tatsächlich belegten Speicher jedes Prozesses, aber gemeinsam genutzte Bibliotheken und Segmente des geteilten Speichers werden für jeden Prozess, der sie nutzt, erneut gezählt. Nimm eine 50 MB große gemeinsam genutzte Bibliothek, die von 4 Prozessen geladen wird — RSS zählt sie als 200 MB. PSS teilt den geteilten Speicher anteilig, zählt ihn also mit insgesamt 50 MB (12,5 MB pro Prozess), und die Summe der PSS-Werte aller Prozesse entspricht dem tatsächlichen physischen Speicher.

### Q: Warum ist PostgreSQL besonders stark betroffen?

PostgreSQL nutzt geteilten Speicher intensiv — Tabellendaten, Puffer und Indizes liegen alle in geteilten Bereichen. Je mehr Prozesse beteiligt sind, desto öfter zählt RSS denselben Speicher doppelt, was den Fehler vergrößert. PSS liefert dir ein genaueres Bild.

### Q: Wann sollte ich PSS statt RSS betrachten?

Wenn du den Verdacht hast, dass dem Rechner der Speicher ausgeht, aber keinen offensichtlichen Speicherfresser findest, oder wenn du den wahren Speicherbedarf eines bestimmten Prozesses genau analysieren willst — wechsle zu x free, dann bekommst du eine genauere Zahl.
