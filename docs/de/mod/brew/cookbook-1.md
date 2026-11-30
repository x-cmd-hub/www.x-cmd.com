---
url: /de/mod/brew/cookbook-1.md
---

<Terminal demo="/cookbook/mod/brew.1.cn.json" size="large" />

# x brew (1) - Interaktive Oberfläche und Spiegelverwaltung

## Interaktive Softwaresuche

Wenn du `x brew` ausführst, stellt **x-cmd** eine interaktive `fzf`-App bereit, in der du nach verschiedenen Softwarewerkzeugen und Installationsinformationen suchen kannst.

```sh
x brew
```

![x brew](/de/image/mod/brew.1_1.webp)

In der interaktiven App zeigt die linke Spalte die Paketnamen der Softwarewerkzeuge, das rechte Panel Installationsinformationen wie Version und Abhängigkeiten.

## Homebrew-Spiegelquelle ändern

`x brew` nutzt die Datei `$HOMEBREW_PREFIX/etc/homebrew/brew.env`, um die Download-Quellen von `Homebrew` zu konfigurieren.

Mit dem folgenden Befehl setzt du die Download-Quelle von `Homebrew` auf den Tsinghua-Spiegel:

```sh
x brew mirror set tuna
```

Zusätzlich unterstützt `x brew` Spiegel von Alibaba Cloud, USTC und anderen Anbietern. Mit `x brew mirror ls` siehst du sie aufgelistet.

## Häufige Befehle

::::ul
:::li Paket installieren
```sh
x brew install node
```
:::

:::li Pakete suchen
```sh
x brew search python
```
:::

:::li Installierte Pakete auflisten
```sh
x brew list
```
:::

:::li Alle aktualisieren
```sh
x brew upgrade all
```
:::
::::

::: tip
Langsame Downloads mit Homebrew unter macOS? Probiere `x brew mirror set tuna`, um auf den Tsinghua-Spiegel umzuschalten!
:::

---
[Mehr] Mehr zum Modul brew erfährst du auf der offiziellen Website von x-cmd – x-cmd.com/mod/brew
