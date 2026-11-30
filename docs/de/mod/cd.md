---
url: /de/mod/cd.md
---
# x cd

Dieses Modul ist eine verbesserte Version des Befehls `cd`, implementiert mit Posix-Shell, awk und find.


::: tip
In der interaktiven Umgebung ist standardmäßig ein Alias `alias c='x cd'` gesetzt
:::


## Beispiele

Verzeichnis wechseln, was dem Befehl `cd ~/.x-cmd.root` entspricht

```sh
c ~/.x-cmd.root
```

In das Verzeichnis /bin wechseln, den Inhalt auflisten und dann in das ursprüngliche Verzeichnis zurückkehren.

```sh
c /bin ls
```

Zum vorherigen Verzeichnis zurückwechseln, was dem Befehl `cd -` entspricht

```sh
c -
```

Die interaktive Anwendung öffnen, um den historischen Pfad zu suchen und dorthin zu wechseln, gleichbedeutend mit dem Befehl `c ,`

```sh
c
```

Anhand des Schlüsselworts übereinstimmende Pfade im Verlauf finden und dorthin wechseln

```sh
c ,[keyword]
```

Zum übergeordneten Verzeichnis zurückkehren, das dem Schlüsselwort entspricht

```sh
c -b [keyword]
```

Das Unterverzeichnis finden, das dem Schlüsselwort entspricht, und dorthin wechseln

```sh
c -f [keyword]
```

Pfadaliase verwenden

```sh
c :<relm name>/src
```

Die konfigurierten Pfadaliase auflisten

```sh
c -r ls
```

Den Befehl `ls -lah` im angegebenen Verzeichnis ausführen (ohne das aktuelle Verzeichnis zu wechseln).

```sh
c ~/.x-cmd.root ls -lah
```

Das übergeordnete Verzeichnis interaktiv öffnen und zum Springen auswählen

```sh
c ...
```

Das System unterstützt Pfadabkürzungen. Sie können Pfade im Format `/u[word]/b[word]` suchen und das System leitet Sie entsprechend weiter.

```sh
c /u/b
```
## Einführung



`x cd` ist dazu gedacht, den Befehl `cd` zu erweitern, und ist damit eine **weiterentwickelte Version des `cd`-Befehls**. Implementiert in Posix-Shell und awk bietet sie ein angenehmeres Erlebnis beim Wechsel des Pfads und leistungsfähige Zusatzfunktionen wie das schnelle Finden häufig genutzter Verzeichnisse im Verlauf und das Setzen von Pfad-Aliassen für häufige Verzeichnisse. Sie hängt nur von `grep` und `find` ab und funktioniert damit selbst in minimalen busybox-Umgebungen vollständig.



:::info

Da `cd` sehr häufig genutzt wird, setzt x-cmd beim Laden einen Alias für `x cd` — `alias c='x cd'`. Du tippst also nur noch `c` statt `x cd`.

:::



## Fünf Verbesserungen für die Pfadnavigation



### 1. Verlaufverzeichnisse -- Häufig genutzte Verzeichnisse


- In einer interaktiven Umgebung (nicht bei der Ausführung von Skripten) zeichnet das `cd`-Modul deine Verlaufverzeichnisse auf und liefert darauf aufbauend schnelle Sprungvorschläge.
- Ein einfacher Aufruf von `c` öffnet eine interaktive Liste der Verlaufverzeichnisse, in der du bequem das Zielverzeichnis auswählst.
- Die Liste der Verlaufverzeichnisse wird lokal gespeichert und **erfasst standardmäßig nur die letzten 500 unterschiedlichen Verzeichnisse** -- in der Praxis reichen 500 Einträge für den normalen Gebrauch völlig aus (300 würden mir sogar genügen). Zu viele Einträge können die interaktive Bedienung und die Geschwindigkeit beeinträchtigen.
- `c ,{keyword}` sucht in deinen jüngsten Verlaufverzeichnissen nach einem Verzeichnis, das `{keyword}` enthält. Gibt es nur einen Treffer, springt `c` sofort dorthin; bei mehreren Treffern zeigt das `cd`-Modul eine interaktive Liste zur Auswahl.



### 2. Relm -- Verzeichnis-Aliase


- `c --relm set {alias} {directory}`: Damit kannst du für ein bestimmtes Verzeichnis einen Alias vergeben, um schnell dorthin zu springen.
- `c :{alias}`: Springt in das Verzeichnis, das zum Alias gehört. Das `cd`-Modul nennt ein Verzeichnis mit Alias **relm**; du kannst zum **relm** oder in Unterverzeichnisse davon springen, `c :desk/src` landet zum Beispiel im src-Verzeichnis auf dem Desktop des aktuellen Nutzers.


- Je nach System stellt das `cd`-Modul für häufig genutzte Verzeichnisse bereits Aliase bereit, etwa:
  - `c :desk`: das Desktop-Verzeichnis des aktuellen Nutzers;
  - `c :down`: das Download-Verzeichnis des Nutzers;
  - `c :`: das Verzeichnis, in dem die Shell x-cmd geladen hat -- praktisch in Terminals von IDEs; öffnest du zum Beispiel ein Terminal in VS Code, startet es im Projektverzeichnis, und mit `c :` springst du schnell dorthin zurück;
  - `c :git`: Liegt das aktuelle Verzeichnis in einem von git verwalteten Ordner, springt es in das .git-Verzeichnis auf oberster Ebene;
  - und viele weitere, die du dir mit `c --relm` ansehen kannst.



### 3. Rückwärtsnavigation -- Backward


- `c -b [keyword]`: Springt zurück in ein übergeordnetes Verzeichnis. Ähnlich wie `c ,{keyword}`, aber der Sprungbereich ist auf alle übergeordneten Verzeichnisse des aktuellen Verzeichnisses begrenzt -- hilfreich, wenn der aktuelle Pfad lang und schwer zu erkennen ist.
- `c ...`: Die interaktivere Variante von `c -b`, ergänzt um eine Vorschau der Verzeichnisse.
- `c .../{keyword}`: Ein Alias für den Befehl `c -b [keyword]`.



### 4. Experimentelle Funktionen


1. **Vorwärtssuche**:
    - **Vorgesehener Umfang**: alle Unterverzeichnisse des aktuellen Verzeichnisses und der nächsten zwei Ebenen.
    - **Grund für den experimentellen Status**: Diese Funktion stützt sich auf `find`, was bei vielen Dateien im Verzeichnis in der interaktiven Nutzung zu Rucklern führen kann. Deshalb ist der `maxdepth` von `find` auf 3 gesetzt. Bei künftigen Updates des `cd`-Moduls wird es weitere Optimierungen geben.




2. **Abkürzungssuche**:
    - **Konzept**: Du kannst Pfadabkürzungen verwenden, etwa `c /u/b`, `c /usr/b` und `c /u/bin`, um in das Verzeichnis `/usr/bin` zu springen.
    - **Ablauf**: Beim Befehl `c /u/b` sucht das `cd`-Modul, wenn es keinen Pfad `/u/b` gibt, nach Pfaden der Form `/u[word]/b[word]` (zum Beispiel `/usr/bin`). Gibt es nur einen Treffer, springt es sofort dorthin; bei mehreren Treffern zeigt das Modul eine interaktive Liste zur Auswahl.


3. **Befehle oder Skripte in einem bestimmten Verzeichnis ausführen**:
    - **Konzept**: Befehle oder Skripte in einem gewünschten Verzeichnis ausführen, ohne das aktuelle Verzeichnis zu wechseln.
    - Format des Befehls: `c {folder} [command]` oder `c [option] [,|:][keyword] [command]`, zum Beispiel:
      - `c ~/.x-cmd.root ls -lah`: Entspricht dem Befehl `( cd "~/.x-cmd.root"; ls -lah)`.
      - `c :work vim .`: Öffnet dir bequem ein häufig genutztes Arbeitsverzeichnis mit `vim`.



### 5. Zur Sortierung der Verlaufverzeichnisse: LRU statt LFU



Kurz gesagt, das `cd`-Modul nimmt an, dass Verlaufverzeichnisse häufig genutzt werden, und setzt die **LRU-Strategie (Least Recently Used)** ein: Es zeichnet nur beim Verzeichniswechsel mit `x cd` oder `c` auf und speichert bis zu 500 Einträge, aus denen die Verzeichnisvorschläge erzeugt werden.



Anders als `z` und `autojump` sortiert das `cd`-Modul nicht nach Häufigkeit (Popularität), sondern ausschließlich nach der jüngsten Nutzung. Die wichtigsten Überlegungen sind:
1. Designphilosophie:
    1. Wenn mehrere Treffer gefunden werden, sollten Nutzer die Suchkriterien präzisieren, um das gewünschte Ergebnis herauszufiltern, statt das Endergebnis zu berechnen oder zu raten.
    2. Wir halten es nicht für einen Nachteil, mehrere Ergebnisse nebeneinander aufzulisten, wenn die Reihenfolge unwichtig ist -- das ist nicht schlechter, als nach "zuletzt verwendet" statt nach "Häufigkeit der Nutzung" zu sortieren.
2. Performance-Überlegungen:
    1. Wir **wollen keine zu hohe Rechenkomplexität einführen**; das `cd`-Modul sollte **in Umgebungen mit begrenzter Rechenleistung gut funktionieren**.
    2. Die aktuelle **LRU-Strategie benötigt sehr wenig Rechenaufwand**.
3. Wir sind uns nicht sicher, ob komplexere externe Datei-Indizes (Dateiabhängigkeiten) und aufwendigere Entwürfe (zusätzliche Bugs) eingeführt werden sollen, und vor allem spielt die Privatsphäre dabei eine Rolle.
4. Wir können die endgültige Ausrichtung des `cd`-Moduls derzeit nicht klar bestimmen und auch nicht, ob fortgeschrittenere Sortierstrategien einen Vorteil brächten, deshalb bevorzugen wir eine einfachere, verlässlichere Umsetzung.



Wir glauben, dass Verlaufsaufzeichnungen, die LRU-Strategie und die interaktive Suche zu guten Ergebnissen führen. Das x-cmd-Team wird aber weiterhin sorgfältig reale Nutzungsszenarien analysieren und in Zukunft benutzerfreundlichere Entwürfe erkunden.

## Verwendung

```sh
x cd [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verzeichnispfad |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cd -b](/de/mod/cd/-b.md) | Zum übergeordneten Verzeichnis zurückkehren |
| [x cd -f](/de/mod/cd/-f.md) | Ein Unterverzeichnis finden und dorthin wechseln |
| [x cd --history](/de/mod/cd/--history.md) | Verlaufsverwaltung |
| [x cd --relm](/de/mod/cd/--relm.md) | relm-Verwaltung |
