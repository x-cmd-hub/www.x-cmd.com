---
url: /de/mod/retry/cookbook-1.md
---

# x retry - Werkzeug für Befehlswiederholungen

Beim Schreiben von Skripten begegnen dir oft Befehle, die wegen Netzwerkfluktuationen, knapper Ressourcen oder aus anderen Gründen fehlschlagen. Sind diese Befehle entscheidende Schritte, leidet der weitere Ablauf des Skripts darunter. Der Befehl `x retry` bietet einen einfachen, aber mächtigen Weg, um solche fehlgeschlagenen Befehle erneut zu versuchen und damit die Robustheit und Zuverlässigkeit von Skripten zu verbessern.

## Warum brauchst du Befehlswiederholungen?

::::ul
:::li Netzwerkfluktuationen
Beim Zugriff auf entfernte Server oder APIs kann eine instabile Verbindung zu Verbindungsabbrüchen oder Zeitüberschreitungen bei Anfragen führen
:::

:::li Ressourcenkonkurrenz
In Umgebungen mit hoher Parallelität können manche Ressourcen von anderen Prozessen belegt sein, sodass die Ausführung des Befehls fehlschlägt
:::

:::li Vorübergehende Fehler
Bestimmte Dienste oder Komponenten können kurzzeitig ausfallen, sodass Befehle nicht normal ausgeführt werden
:::
::::

Mit `x retry` können wir diese fehlgeschlagenen Befehle automatisch erneut versuchen und so verhindern, dass Skripte durch sporadische Fehler unterbrochen werden.

::: warning
Da `x retry` ein in der Shell geschriebenes Modul ist, kann es im Vergleich zu binären Lösungen auch Befehle wiederholen, die als POSIX-Shell-Funktionen geschrieben sind; bei Funktionen, die über Alias definiert sind, oder wenn x-cmd in einer Nicht-POSIX-Shell als externer Befehl läuft, wird die Sache allerdings etwas komplizierter
:::

## Grundlegende Nutzung von `x retry`

`x retry` bietet die folgenden häufigen Optionen, um das Wiederholungsverhalten zu steuern:

::::ul
:::li `-i|--interval <seconds>`
Setzt das Wiederholungsintervall in Sekunden. Standardwert sind 5 Sekunden
:::

:::li `-m|--max <max retry>`
Legt die maximale Anzahl der Wiederholungen fest. Standardwert ist -1, also unbegrenzte Wiederholungen. Bei 3 werden einschließlich des ersten Durchlaufs höchstens 3 Versuche unternommen
:::
::::

**Beispiel:**

Angenommen, wir müssen den Befehl `ls /nonexistent` wiederholen, bis er erfolgreich ist:

```sh
x retry ls /nonexistent
```

`x retry` wiederholt den Befehl `ls /nonexistent` standardmäßig in Abständen von 5 Sekunden, bis der Befehl erfolgreich ist (Rückgabewert 0).

```sh
x retry -i 2 -m 3 ls /nonexistent
```

Wiederholt den Befehl `ls /nonexistent` im Abstand von 2 Sekunden und versucht es höchstens 3 Mal.

## Hinweise

### Endlosschleifen vermeiden

Wenn ein Befehl niemals erfolgreich sein kann, gerät `x retry` möglicherweise in eine Endlosschleife. Deshalb empfiehlt es sich, eine maximale Anzahl der Wiederholungen festzulegen, um das zu vermeiden.

::: info
Wir setzen aus folgenden drei Gründen standardmäßig unbegrenzte Wiederholungen voraus:
1. Wir können keinen für alle Szenarien allgemeingültigen Wert für die maximale Anzahl der Wiederholungen finden.
2. Bei interaktiver Nutzung werden die meisten erst retry verwenden, eine Weile zuschauen und sich dann mit Strg-c entscheiden zu beenden; oder sie gehen eine Weile weg und schauen danach nach dem Ergebnis. In beiden Fällen müssen die Anzahl der Wiederholungen weder festgelegt noch durchdacht werden; diese Nutzungsweise hat die geringste kognitive Belastung; natürlich setzen wir voraus, dass die Nutzer vernünftig handeln und nicht endlos gefährliche Befehle wiederholen.
3. Außerdem gilt: Wenn Nutzer beim Skriptprogrammieren keine unbegrenzten Wiederholungen erwarten, sollten sie die maximale Anzahl der Wiederholungen ausdrücklich festlegen, statt sich auf das Standardverhalten des Moduls zu verlassen, um mögliche Kompatibilitätsprobleme zu vermeiden. Wir legen standardmäßig unbegrenzte Wiederholungen fest, damit die Nutzer in Skriptaufrufumgebungen die maximale Anzahl der Wiederholungen klar angeben.
:::

### Idempotenz des Befehls

Stelle sicher, dass der zu wiederholende Befehl idempotent ist – das heißt, dass mehrfaches Ausführen zum selben Ergebnis führt wie ein einzelnes Ausführen. Andernfalls können unerwartete Nebenwirkungen auftreten.

## Zusammenfassung

`x retry` ist ein einfaches, aber mächtiges Werkzeug für Befehlswiederholungen, das uns dabei hilft, die Robustheit und Zuverlässigkeit von Skripten zu verbessern. Mit sinnvoll konfigurierten Wiederholungsintervallen und maximalen Wiederholungsanzahlen können wir verschiedene sporadische Fehler problemlos abfangen und sicherstellen, dass Skripte reibungslos laufen.
