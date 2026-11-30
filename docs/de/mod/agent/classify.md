---
url: /de/mod/agent/classify.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> classify

Klassifiziert Inhalte mit einem LLM in vordefinierte Kategorien (--category definiert Kandidaten, positionsbasiertes `-` liest stdin)


::: info classify klassifiziert Inhalte mit einem LLM in vordefinierte Kategorien.
Definieren Sie Kandidatenkategorien mit --category &lt;name&gt; &lt;description&gt; (wiederholbar).

Zu klassifizierende Inhalte werden als Argumente übergeben; ein führendes `-` (oder `--pipe`, vor den Inhaltsargumenten) liest aus stdin/Pipe,

und wenn zusätzlich Argumente angegeben sind, wird stdin als &lt;STDIN&gt;-Block angehängt.

Ohne Inhalt (und ohne `-`) wird mit einem Fehler beendet.

Die Ausgabe hat zwei Abschnitte: der Kategoriename in der ersten Zeile, gefolgt von einem mehrzeiligen Markdown-Grund.

Wenn nichts passt, ist die Kategorie UNKNOWN und der Grund listet die Kandidaten nach Wahrscheinlichkeit.
:::


## Beispiele

Beispiel: Benutzerfeedback klassifizieren

```sh
x agent classify --category BUG "bug report" --category FEATURE "feature request" "The login button does nothing when clicked"
```

Beispiel: Inhalt mit `-` aus einer Pipe übergeben

```sh
echo "login button broken" | x agent classify --category BUG "bug report" --category FEATURE "feature request" -
```

## Verwendung

```sh
x agent classify [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-`, `--pipe` | Liest Inhalt von stdin/Pipe und hängt ihn als &lt;STDIN&gt;-Block nach dem Argumentinhalt an (muss vor den Inhaltsargumenten stehen) |
| `--category` | Definiert eine Kandidatenkategorie: --category &lt;name&gt; &lt;description&gt; (mehrfach verwendbar) |
