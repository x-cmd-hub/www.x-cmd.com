---
url: /de/mod/zuz/cookbook-1.md
---

# x zuz (1) - Komprimierungs- und Entpackwerkzeug für viele Formate

## Dateien oder Verzeichnisse in Archive packen

Im Alltag müssen wir oft Dateien oder Verzeichnisse in Archive packen. Verschiedene Komprimierungsformate brauchen aber verschiedene Werkzeuge, und die Kommandoformate dieser Werkzeuge widersprechen sich häufig.

Deshalb hat `x-cmd` das Modul `x zuz` entwickelt. Es ist ein Komprimierungs- und Entpackwerkzeug für viele Formate und Plattformen, das dich nicht mehr dazu zwingt, für jedes Komprimierungsformat eigene Befehle auswendig zu lernen – ein einziger einfacher Befehl erledigt alle Aufgaben.

`x z` ist eine Kurzform des Befehls `x zuz compress`: Er packt die angegebenen Dateien oder Verzeichnisse und erzeugt ein Archiv im gewünschten Format.

::: tip
Nutze den Befehl `x z` zum Komprimieren
:::

- Zum Beispiel die Datei `setup.log` ins Format `zip` komprimieren:

    ```sh
    x z log.zip setup.log
    ```

- Zum Beispiel die Datei `setup.log` und das Verzeichnis `bin/` gemeinsam ins Format `tar.gz` packen:

    ```sh
    x z example.tar.gz setup.log bin/
    ```

<!-- [image] Ausgabe des Befehls x z beim Packen von zip- und tar.gz-Archiven -->
![x z](/de/image/mod/zuz.1_1.webp)

Egal ob eine einzelne Datei oder mehrere Dateien und Verzeichnisse: Der Befehl `x z` erledigt die passende Komprimierungsaufgabe automatisch für dich – du musst dir keine Gedanken machen, welches Komprimierungswerkzeug oder welche Befehlsoptionen du brauchst. Gib einfach das gewünschte Komprimierungsformat und die Quelldateien oder -verzeichnisse an.

## Unterstützte Archivformate ansehen

Das Modul `x zuz` unterstützt zahlreiche Komprimierungsformate und deckt damit die üblichen Bedürfnisse beim Komprimieren und Entpacken ab. Mit dem folgenden Befehl siehst du, welche Formate zum Komprimieren und Entpacken aktuell unterstützt werden:

```sh
x zuz show
```

<!-- [image] Ausgabe des Befehls x zuz show -->
![x zuz show](/de/image/mod/zuz.1_2.webp)

:::: ul
::: li **Unterstützte Komprimierungsformate**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`

:::
::: li **Unterstützte Entpackformate**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`, `tbz`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`, `Z`

:::
::::

## Archivinhalt ohne Entpacken auflisten

Um bequem in Archive hineinzuschauen, die Integrität von Dateien zu prüfen oder schnell eine bestimmte Datei zu finden, unterstützt das Modul `x zuz` das Auflisten der Dateien im Archiv, ohne das gesamte Paket zu entpacken.

Zum Beispiel die Dateien in den Archiven `log.zip` und `example.tar.gz` auflisten:

```sh
x zuz ls log.zip
x zuz ls example.tar.gz
```

<!-- [image] Ausgabe des Befehls x zuz ls -->
![x zuz ls](/de/image/mod/zuz.1_3.webp)

---
[Mehr] Um mehr über das Modul zuz zu erfahren, besuche x-cmd.com/mod/zuz
