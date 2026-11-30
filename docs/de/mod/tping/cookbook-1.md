---
url: /de/mod/tping/cookbook-1.md
---

# x tping - TCP-Port-Ping mit visueller Ausgabe, ganz ohne Installation

Der Befehl `ping` nutzt das ICMP-Protokoll und kann TCP-Ports nicht direkt testen. Genau dafür gibt es `x tping`.

`x tping` bietet eine einfache Lösung, um die Erreichbarkeit von TCP-Ports und die Latenz auf entfernten Hosts zu testen – mit drei Visualisierungsmodi: Heatmap, Balkendiagramm und Detailansicht.

## Heatmap-Ausgabe

Dieser Modus erzeugt eine Heatmap auf Basis der Latenzzeit. Hellere Farben bedeuten niedrigere Latenz, dunklere Farben höhere (XXX steht für ausstehende Anfragen).

Mit dem folgenden Befehl testest du schnell die Erreichbarkeit von Port 80 auf `bing.com` und siehst das Ergebnis als Heatmap:

```sh
x tping -m bing.com
```

![x tping -m](/de/image/mod/tping.1_m.webp)

::: tip
Neben der Heatmap zeigt die Ausgabe auch die IP-Adresse des Zielhosts, die Anzahl der Verbindungsversuche, die durchschnittliche Verbindungszeit und weitere Statistiken
:::

## Detailausgabe

Für detailliertere Listendaten nutzt du den Detailmodus, der die Ping-Ergebnisse ausgibt.

```sh
x tping bing.com
```

![x tping](/de/image/mod/tping.1.webp)

Dieser Befehl gibt die Ping-Ergebnisse für Port 80 auf `bing.com` im Listenformat aus.

Neben dem Standardport 80 kannst du einen anderen Port angeben, indem du `:` plus die Portnummer an den Zielhost anhängst. Zum Beispiel:

```sh
x tping bing.com:443
```

## Balkendiagramm-Ausgabe

Der Balkendiagramm-Modus stellt die Latenzzeit über Höhe und Farbe der Balken dar. Niedrigere Latenz erzeugt höhere, hellere Balken, höhere Latenz kürzere, dunklere (X steht für ausstehende Anfragen).

```sh
x tping -b bing.com
```

![x tping -b](/de/image/mod/tping.1_b.webp)

::: info
x tping unterstützt drei Visualisierungsmodi: Heatmap, Balkendiagramm und Detailansicht
:::

---
[Mehr] Um mehr über das tping-Modul zu erfahren, besuche x-cmd.com/mod/tping
