---
url: /de/mod/uninstall/cookbook-1.md
---

# x uninstall - Dein plattformübergreifender Software-Deinstallations-Assistent

In der täglichen Kommandozeilenarbeit installieren wir häufig verschiedene Werkzeuge und Software über unterschiedliche Paketmanager (etwa `brew`, `apt`, `scoop` und andere). Mit der Zeit wird die Verwaltung dieser verstreuten Installationen – besonders das Deinstallieren – mühsam. Du musst dir merken, mit welchem Manager welches Paket installiert wurde, und dann den passenden Deinstallationsbefehl nachschlagen.

Der Befehl `x uninstall` wurde entwickelt, um genau diesen Schmerzpunkt zu lösen. Er bietet eine einheitliche Oberfläche und einen einheitlichen Ablauf, mit dem du schnell Software findest und deinstallierst, die auf verschiedene Arten installiert wurde – oder sogar `x-cmd` selbst.

## Interaktives Deinstallieren: Softwareverwaltung an einer Stelle

Wenn du nicht mehr weißt, welcher Paketmanager eine bestimmte Software installiert hat, oder wenn du durchsehen willst, welche Software auf deinem System installiert ist und von `x-cmd` verwaltet werden kann, ist einfach `x uninstall` auszuführen der bequemste Weg.

```sh
x uninstall
```

Nach der Ausführung startet `x uninstall` eine interaktive Anwendungsoberfläche. Sie versucht, installierte Software aus verschiedenen Paketmanagern aufzulisten (etwa Homebrew, APT, Scoop usw., je nach System und Installation). Du kannst diese Liste bequem durchgehen, die gewünschte Software auswählen und dann entscheiden, ob du sie deinstallierst oder dir genauere Installationsinformationen ansehen willst.

![1](/de/image/mod/uninstall.1_1.webp)

Dieser interaktive Weg vereinfacht die Softwareverwaltung erheblich: Du erledigst Deinstallationen, ohne komplexe Befehle auswendig lernen zu müssen – einfach auswählen und klicken.

## Gezieltes Deinstallieren: Paketmanager und Software angeben

Wenn du genau weißt, welche Software du deinstallieren willst und mit welchem Paketmanager sie installiert wurde, nimmst du den Unterbefehl `rm` für ein schnelles, gezieltes Deinstallieren.

Beispielsweise, um das per `brew` installierte Paket `bat` zu deinstallieren:

```sh
x uninstall rm brew bat
```

Dieser Befehl ruft direkt die Deinstallationsfunktion von `brew` auf, um `bat` zu entfernen. Das Grundformat lautet:

```
x uninstall rm <package-manager-name> <package-name>
```

::: tip
Diese Methode eignet sich ideal für Skripte oder wenn du ein klares Ziel hast und die Aufgabe in einem Schritt erledigen willst, ohne in die interaktive Oberfläche zu gehen
:::

## x-cmd deinstallieren: sichere Selbstentfernung

Wenn du dich entscheidest, `x-cmd` nicht mehr zu nutzen, bietet `x uninstall` auch eine Option, sich selbst zu deinstallieren.

```sh
x uninstall self
```

Der Befehl führt dich durch den Deinstallationsprozess von `x-cmd`. Da es sich um einen gravierenden Eingriff handelt (die Kerndateien und die zugehörigen Konfigurationen von `x-cmd` werden entfernt), gibt `x uninstall self` in der Regel klare Hinweise und Bestätigungsschritte aus, damit du die Folgen verstehst und es nicht versehentlich passiert.

![2](/de/image/mod/uninstall.1_2.webp)

::: warning
Die Deinstallation von x-cmd ist nicht umkehrbar. Bitte gehe vorsichtig vor.
:::

---
Zusammengefasst bietet `x uninstall` über seine interaktive Oberfläche einen mächtigen und bequemen einheitlichen Einstiegspunkt, um Kommandozeilen-Software aus verschiedenen Quellen zu verwalten und zu deinstallieren. Ob für die tägliche Wartung oder für gezielte Eingriffe – die Aufgabe ist damit schnell erledigt.
