---
url: /de/mod/gh/cookbook-1.md
---

# Grundlegende Verwendung

::: tip
Warum das Rad neu erfinden? Welche Vorteile gegenüber gh?
:::

1. `x gh` wird intern seit Langem genutzt (seit 2021) und vereint viele Funktionen.
2. Leichter, in das 1MB-Installationspaket von x-cmd integriert; hängt nur von curl ab.
3. Wir wollen ein einheitlicheres TUI und Bedienkonzept. Mit demselben Design realisieren wir die CLIs für gitlab, gitee, codeberg, gitea und forgejo.

## x-cmd's Paket stellt das gh-Paket bereit

Beachte, dass x-cmd auch die Nutzung des offiziellen gh-Kommandos bequem ermöglicht:

::::ul
::: li Das offizielle `gh`-Paket aktivieren

```bash
x env use gh
```
:::

::: li `gh` in der aktuellen Sitzung ausprobieren

```bash
x env try gh  # Oder nur in der aktuellen Sitzung aktivieren
```
:::
::::
