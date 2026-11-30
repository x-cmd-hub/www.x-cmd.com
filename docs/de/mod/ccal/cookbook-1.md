---
url: /de/mod/ccal/cookbook-1.md
---

# x ccal - Dein Mondkalender-Assistent im Terminal

Für chinesische Nutzer sind Mondkalender, Solartermine, traditionelle Feste und die günstigen wie ungünstigen Hinweise des chinesischen Almanachs wichtige Bezugspunkte für den Alltag und die Festplanung. Das Standardkommando `cal` unter Unix/Linux bietet jedoch nur eine knappe gregorianische Kalenderansicht und kommt mit den Informationen zur traditionellen Kultur nicht aus.
`x ccal` wurde genau dafür geschaffen: ein Terminal-Kalenderwerkzeug für chinesische Nutzer, das auf der Kommandozeile umfassende Mondkalender- und Almanach-Informationen bereitstellt.

Mit `x ccal` siehst du Monddaten, Solartermine, traditionelle Feste, Feiertagsregelungen und sogar die günstigen wie ungünstigen Hinweise des Almanachs direkt im Terminal - ohne Webseiten und ohne mobile Apps. Es vereint leistungsfähige interaktive Oberflächen, unscharfe Suche und den Wechsel zwischen mehreren Ansichten und bietet Terminal-Enthusiasten eine elegante, praktische Mondkalender-Unterstützung.

## Schnellstart: Überblick über den interaktiven Kalender

Die häufigste und intuitivste Nutzung von `x ccal` ist, den Befehl direkt auszuführen. Er zeigt den gregorianischen und den Mondkalender des laufenden Monats im interaktiven Modus an.

```sh
# Entspricht x ccal fz
x ccal
```

![ccal_fz](/de/image/mod/ccal.1_1.webp)

Wenn du `x ccal` ausführst, wechselst du standardmäßig in die `fzf`-basierte interaktive Kalenderansicht (das entspricht dem Aufruf von `x ccal fz`).
Diese Ansicht zeigt klar die gregorianischen Daten des laufenden Monats und daneben die zugehörigen Monddaten, Wochentage, Feste sowie die empfohlenen und die zu vermeidenden Punkte des Almanachs - die Monddaten sind auf einen Blick erfassbar.

::: tip Interaktive Funktionen im Überblick
`x ccal` bringt einige praktische interaktive Funktionen mit:
:::

::::ul
:::li **Seitennavigation**: Mit `Ctrl-p` springst du zum vorherigen Monat, mit `Ctrl-n` zum nächsten Monat.
:::li **Unscharfe Suche**: Gib gregorianische Daten (z. B. `2023-10-01`), Festnamen (z. B. `Mid-Autumn Festival`, `Qingming`) oder auch unscharfe Stichwörter ein - `fzf` findet sie schnell und macht die Suche deutlich effizienter.
:::li **Ansichtswechsel**: Neben der Standard-Tagesansicht bietet x-cmd auch eine **Monatsansicht** und eine **Jahresansicht**. Mit TAB und ENTER wechselst du zwischen den Ansichten.
:::

:::
:::
::::

### Monatliche Solartermine und Feiertage im Überblick (Monatsansicht)

In der Monatsansicht siehst du auf einen Blick die 24 Solartermine, die Feiertage und die verkürzten Arbeitstage eines jeden Monats.
Neben dem Wechsel per `TAB` in der Tagesansicht kannst du die Monatsansicht auch direkt über den Unterbefehl `fzm` starten.

```sh
x ccal fzm
```

![ccal_fzm](/de/image/mod/ccal.1_2.webp)

### Jährliche Feste und Tierkreiszeichen im Überblick (Jahresansicht)

Wenn du die traditionellen Feste eines bestimmten Jahres, das Tierkreiszeichen dieses Jahres und die Frage nach einem Schaltmonat sehen willst, ist die Jahresansicht die beste Wahl.
Wie in den anderen Ansichten wechselst du auch hier per `TAB` oder startest die Jahresansicht direkt über den Unterbefehl `fzy`.

```sh
x ccal fzy
```

![ccal_fzy](/de/image/mod/ccal.1_3.webp)

## Details zu einem bestimmten Datum abfragen

Die interaktive Ansicht eignet sich zum Stöbern und Suchen. Wenn du aber nur schnell die genauen Almanach-Angaben zu einem Tag brauchst - Monddatum, Himmelsstämme und Erdzweige, Wertstern, günstige und ungünstige Hinweise -, ist der Unterbefehl `info` die direktere Wahl.

### Details zum heutigen Tag ansehen

Wenn du die genauen Angaben zum heutigen Tag sehen willst, rufe einfach den Unterbefehl `info` ohne Argumente auf:

```sh
x ccal info
```

![ccal_i](/de/image/mod/ccal.1_4.webp)

Der Befehl gibt die genauen Almanach-Angaben zum aktuellen Datum aus. Du siehst das gregorianische Datum, das Monddatum, die Himmelsstämme und Erdzweige des Jahres, des Monats und des Tages, den Wertstern des Tages und - vor allem - die „empfohlenen“ und die „zu vermeidenden“ Punkte des Almanachs. Für Nutzer, die traditionellen Bräuchen folgen, sind diese Angaben wertvoll.

### Ein bestimmtes Datum ansehen

Der Unterbefehl `info` kann auch zukünftige oder vergangene Daten abfragen.

```sh
x ccal info 2025-6-20
```

![ccal_info](/de/image/mod/ccal.1_5.webp)

Hänge einfach das gewünschte Datum hinter `info` (Format: `YYYY`,`YYYY-MM`,`YYYY-MM-DD`), und `x ccal` zeigt dir die genauen Kalenderangaben zu diesem Tag.

## Personalisierung: `x ccal` nach deinen Wunsch einrichten

`x ccal` bietet einige Konfigurationsoptionen, mit denen du die Anzeige an deine persönlichen Vorlieben anpassen kannst. Mit der Option `--cfg` siehst du diese Einstellungen ein oder änderst sie.

### Wochentagsnamen ändern (`--cfg wdtitle`)

Manche nennen die Wochentage „Montag“ (auf Chinesisch zhōuyī) und „Dienstag“ (auf Chinesisch zhōuèr), während andere lieber „lǐbàiyī“ und „lǐbàièr“ sagen - die Namen, die in China aus dem Tempelkalender stammen. Über die Option `--cfg` wechselst du bequem zwischen beiden Stilen.

```sh
x ccal --cfg wdtitle=libai
```

![ccal_cfg](/de/image/mod/ccal.1_6.webp)

Dieser Befehl ändert die Wochentagsanzeige im Kalender vom Standardstil „zhōu“ (Woche plus Zahl) zum Stil „lǐbài“ (Tempelstil). Mit `x ccal --cfg` siehst du alle konfigurierbaren Optionen und ihre aktuellen Werte.

## Mehr Informationen

Bitte besuche unsere Homepage für weitere Informationen: https://x-cmd.com/mod/ccal
