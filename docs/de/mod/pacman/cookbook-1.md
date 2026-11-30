---
url: /de/mod/pacman/cookbook-1.md
---

# x pacman - Interaktive Softwaresuche und -verwaltung, Spiegelwechsel per Klick

## Interaktives Suchwerkzeug für Software

`pacman` ist der Paketmanager von Arch Linux und seiner Derivate (wie Manjaro, EndeavourOS, ArcoLinux). Er wird zum Installieren, Aktualisieren und Verwalten von Softwarepaketen genutzt und unterstützt sowohl Binärpakete als auch lokal kompilierte AUR-Pakete (mit AUR-Helfern).

Um Suche und Verwaltung von Software effizienter zu machen, bietet `x pacman` eine `fzf`-basierte interaktive App, in der du schnell verschiedene Softwarewerkzeuge samt ihren Installationsinformationen findest und ansieht.

::: tip
Ist `fzf` in deiner Umgebung nicht installiert, so lädt `x-cmd` beim Ausführen des Befehls `x pacman` `fzf` automatisch herunter und startet es – eine Vorinstallation von `fzf` ist also nicht nötig
:::

```sh
x pacman
```

![x pacman](/de/image/mod/pacman.1_1.webp)

![x pacman](/de/image/mod/pacman.1_2.webp)

In der interaktiven App kannst du mit unscharfer Suche Softwarewerkzeuge finden:

::::ul
:::li Linkes Fenster
Zeigt die Paketnamen der Softwarewerkzeuge
:::

:::li Rechtes Fenster
Zeigt zugehörige Informationen zu den Softwarewerkzeugen, etwa Version, Abhängigkeiten und mehr
:::

:::li Nächste Schritte
Nach der Auswahl einer Software und dem Druck auf Enter erscheint ein Menü mit schnellen Folgeaktionen, etwa das Installieren oder Entfernen der Software
:::
::::

So findest und verwaltest du Softwarepakete in deinem System effizient, ohne komplizierte pacman-Befehle auswendig lernen zu müssen.

## pacman-Spiegel schnell wechseln

pacman nutzt standardmäßig die im System konfigurierten Spiegelquellen, doch je nach Region können die Spiegel in Geschwindigkeit und Stabilität variieren.

Um Downloads schneller und stabiler zu machen, wechselst du die Spiegelquelle mit folgendem Befehl. Beispiel: pacman auf den Tsinghua-Universitätsspiegel (TUNA) setzen:

```sh
x pacman mirror set tuna
```

![x pacman](/de/image/mod/pacman.1_3.webp)

Nach der Ausführung aktualisiert `x pacman` automatisch die Konfigurationsdatei `/etc/pacman.d/mirrorlist` und **frischt die Paketdatenbank auf**.

Zusätzlich unterstützt `x pacman` mehrere Spiegelquellen, darunter Alibaba Cloud und die University of Science and Technology of China (USTC). Mit `x pacman mirror ls` siehst du alle verfügbaren Spiegelquellen aufgelistet.

::: tip
Mit `x pacman mirror ls` siehst du alle verfügbaren Spiegelquellen
:::

---
[Mehr] Um mehr über das pacman-Modul zu erfahren, besuche die offizielle x-cmd-Website – x-cmd.com/mod/pacman
