---
url: /de/mod/cowsay/cookbook-1.md
---

# x cowsay - Lass dein Terminal sprechen

Immer noch monotone Textausgaben? Willst du deiner Kommandozeile etwas Spaß und Persönlichkeit verleihen? Der Befehl `x cowsay` ist dein Geheimnis! Er ist ein witziges ASCII-Kunst-Modul, das eine niedliche ASCII-Kuh (oder, wie wir später sehen, Tux den Pinguin!) deine Nachricht in einer Sprechblase im Terminal sagen lässt. Ob du Kollegen überraschen oder Skriptausgaben etwas Humor verleihen willst – `x cowsay` erledigt das mühelos.

## Klassische Kuh, sprich!

Die einfachste und klassischste Nutzung ist, eine ASCII-Kuh sagen zu lassen, was du möchtest. Beispielsweise soll sie "Hello world!" sagen? ganz einfach:

```sh
x cowsay 'Hello world!'
```

Nach der Ausführung siehst du das im Terminal:

![cowsay.1_1](/de/image/mod/cowsay.1_1.webp)

::: tip
In Terminals mit Farbunterstützung verschenkt x-cmd der Kuh regelbogenfarbene Farben
:::

Spaßig, oder? Der Gesichtsausdruck der Kuh in Kombination mit der Sprechblase macht aus schlichten Textnachrichten sofort lebhafte. Und wenn du es direkt in einem Terminal mit Farbunterstützung ausführst, legt `x-cmd` der Kuh regelbogenfarbene Farben auf, damit sie noch mehr ins Auge fällt!

## Nicht nur Kühe, Tux der Pinguin ist da!

Wenn dir Kühe zu langweilig sind, oder du ein leidenschaftlicher Linux-Fan bist, hält `x cowsay` auch den niedlichen Tux-Pinguin für dich bereit! Hänge einfach den Parameter `tux` vor die Nachricht:

```sh
x cowsay tux 'Hello world!'
```

Nun erscheint Tux mit deiner "Hello world!"-Nachricht im Terminal:

![cowsay.1_2](/de/image/mod/cowsay.1_2.webp)

::: tip
Ebenso bekommt Tux in Terminals mit Farbunterstützung regelbogenfarbene Farben
:::

Sofort ist dein Terminal voller Geek-Flair!

## Zusammenfassung

`x cowsay` ist ein einfacher, aber unterhaltsamer Befehl. Er bringt nicht nur Farbe in deine tägliche Kommandozeilenarbeit, sondern bietet auch eine eigene Art, Nutzer in Skripten anzusprechen. Probiere es aus und lass dein Terminal auch "sprechen"!
