---
url: /de/mod/brew/cookbook-2.md
---

<Terminal demo="/cookbook/mod/brew.2.en.json" size="large" />

# x brew (2) - Download-Statistiken und Datenschutz bei Homebrew

## Offizielle Download-Statistiken von Homebrew auslesen

`x brew` kann Download- und Installationsdaten für Homebrew-Kernpakete und Cask-Software anzeigen.

```sh
x brew analytics data
```

![x brew analytics data](/de/image/mod/brew.2_1.webp)

Zusätzlich lassen sich Ausgabeformat und Zeitraum festlegen. Um beispielsweise die zehn meistgeladenen Homebrew-Cask-Pakete der letzten 30 Tage im CSV-Format auszugeben:

```sh
x brew analytics data cask --csv --30 | head -n 10
```

## Homebrew-Nutzungsstatistik deaktivieren

Homebrew sammelt standardmäßig Nutzungsdaten wie Installationen, Deinstallationen und Updates, um die Installation und das Nutzungserlebnis zu verbessern.

Wenn dich das stört, schaltest du es mit dem folgenden Befehl ab:

```sh
x brew analytics off
```


---
[Mehr] Mehr Informationen zum Modul brew findest du auf der x-cmd-Website – x-cmd.com/mod/brew
