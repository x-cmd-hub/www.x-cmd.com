---
url: /de/mod/claw/cron.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> cron

Verwaltung geplanter Aufgaben (Kapselt x cron)


::: tip 'x claw cron' kapselt 'x cron'.
Alle Unterbefehle außer 'add' werden direkt durchgereicht.

'add' führt eine grundlegende Prüfung durch: es warnt, wenn der Befehl nicht mit 'x claw agentrequest' beginnt.

Der Namensraum wird intern verwaltet; versuche NICHT, ihn zu überschreiben.
:::

::: tip
Prüfe vor dem Hinzufügen der ersten Aufgabe die Zeitzone des Benutzers und verwende bei Bedarf den tz-Unterbefehl.
:::


## Beispiele

Beispiel: Täglich um 9 Uhr den Morgencode über WeChat senden (Nachricht enthält Goal/Tools/Steps/Output/Delivery)

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Beispiel: Zeitzone auf UTC+8 (CST-8) setzen

```sh
x claw cron tz CST-8
```

Beispiel: Täglich um 2 Uhr ein von einem Agenten erzeugtes Backup-Skript ausführen

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

Beispiel: Täglich um 8 Uhr die Wettervorhersage für Guangzhou-Baiyun senden

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Beispiel: Die Aufgabe morning-report entfernen

```sh
x claw cron rm --name "morning-report"
```

Beispiel: Alle geplanten Aufgaben auflisten

```sh
x claw cron ls
```

Beispiel: Prüfen, ob der Ausdruck auf die aktuelle Zeit passt

```sh
x claw cron match "0 9 * * *"
```

Beispiel: Die Aufgabe morning-report sofort ausführen

```sh
x claw cron exec --name "morning-report"
```

Beispiel: Zeitzone auf Asia/Shanghai setzen

```sh
x claw cron tz Asia/Shanghai
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claw cron add](#x-claw-cron-add) | Fügt einen geplanten Task hinzu. Das 2. Argument MUSS eine ausführbare Befehlszeichenkette sein. |
| [x claw cron rm](#x-claw-cron-rm) | Einen geplanten Task entfernen |
| [x claw cron ls](#x-claw-cron-ls) | Alle Aufgaben auflisten |
| [x claw cron match](#x-claw-cron-match) | Prüfen, ob eine bestimmte Zeit auf einen Cron-Ausdruck passt |
| [x claw cron run](#x-claw-cron-run) | Den Cron-Daemon im Vordergrund ausführen |
| [x claw cron exec](#x-claw-cron-exec) | Den Befehl einer Aufgabe direkt ausführen (Zeitplan ignorieren, zum Testen) |
| [x claw cron tz](#x-claw-cron-tz) | Zeitzone setzen oder anzeigen |
| [x claw cron history](#x-claw-cron-history) | Ausführungsdetails der Aufgabe anzeigen (ohne Zeitstempel wird der letzte Lauf angezeigt) |


### x claw cron add

Fügt einen geplanten Task hinzu. Das 2. Argument MUSS eine ausführbare Befehlszeichenkette sein.



::: tip Das 2. Argument (Befehl) MUSS eine ausführbare Zeichenkette sein, kein interaktives TTY-Kommando.
Um den Benutzer zu benachrichtigen oder einen KI-Agenten zu starten: 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; '&lt;msg&gt;'' verwenden.

&lt;msg&gt; geht an einen NEUEN Agenten mit NULL Speicher, daher MUSS es enthalten: Goal, Tools, Steps, Output und Delivery.

Für eigenständige Aufgaben (ohne Agent/Nachricht): einen beliebigen ausführbaren Befehl verwenden, z. B. 'bash /path/to/agent-generated-backup.sh'.
:::

::: tip
Prüfe vor dem Hinzufügen der ersten Aufgabe die Zeitzone des Benutzers und verwende bei Bedarf den tz-Unterbefehl.
:::


- **Beispiele**:

Beispiel: Täglich um 9 Uhr den Morgencode über WeChat senden (Nachricht enthält Goal/Tools/Steps/Output/Delivery)

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Beispiel: Täglich um 2 Uhr ein von einem Agenten erzeugtes Backup-Skript ausführen

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

Beispiel: Täglich um 8 Uhr die Wettervorhersage für Guangzhou-Baiyun senden

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

- **Verwendung**:

```sh
x claw cron add [FLAGS] <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Cron-Ausdruck (z. B. '0 9 * * *') |
| `#2` | Der auszuführende Befehl. Normalerweise 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; "&lt;msg&gt;"',
um einen KI-Agenten zu starten und den Benutzer zu benachrichtigen. Ohne Agent/Nachricht muss es dennoch ein ausführbarer Befehl sein (nicht interaktiv).
 |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--name` | Aufgabenname (muss eindeutig sein) |
| `--desc` | Aufgabenbeschreibung |
| `--once` | Einmal ausführen und nach der Ausführung automatisch löschen |


### x claw cron rm

Einen geplanten Task entfernen


- **Beispiele**:

Beispiel: Die Aufgabe morning-report entfernen

```sh
x claw cron rm --name "morning-report"
```

- **Verwendung**:

```sh
x claw cron rm [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--name` | Aufgabenname |


### x claw cron ls

Alle Aufgaben auflisten


- **Beispiele**:

Beispiel: Alle geplanten Aufgaben auflisten

```sh
x claw cron ls
```

- **Verwendung**:

```sh
x claw cron ls
```

### x claw cron match

Prüfen, ob eine bestimmte Zeit auf einen Cron-Ausdruck passt


- **Beispiele**:

Beispiel: Prüfen, ob der Ausdruck auf die aktuelle Zeit passt

```sh
x claw cron match "0 9 * * *"
```

- **Verwendung**:

```sh
x claw cron match
```

### x claw cron run

Den Cron-Daemon im Vordergrund ausführen


- **Beispiele**:

Beispiel: Cron-Daemon im Vordergrund starten

```sh
x claw cron run
```

- **Verwendung**:

```sh
x claw cron run
```

### x claw cron exec

Den Befehl einer Aufgabe direkt ausführen (Zeitplan ignorieren, zum Testen)


- **Beispiele**:

Beispiel: Die Aufgabe morning-report sofort ausführen

```sh
x claw cron exec --name "morning-report"
```

- **Verwendung**:

```sh
x claw cron exec [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--name` | Aufgabenname |


### x claw cron tz

Zeitzone setzen oder anzeigen


- **Beispiele**:

Beispiel: Zeitzone auf Asia/Shanghai setzen

```sh
x claw cron tz Asia/Shanghai
```

- **Verwendung**:

```sh
x claw cron tz
```

### x claw cron history

Ausführungsdetails der Aufgabe anzeigen (ohne Zeitstempel wird der letzte Lauf angezeigt)


- **Beispiele**:

Beispiel: Ausführungsdetails des letzten Laufs der Aufgabe morning-report anzeigen

```sh
x claw cron history morning-report
```

Beispiel: Ausführungsdetails von morning-report zur angegebenen Zeitmarke anzeigen

```sh
x claw cron history morning-report 1752300000
```

- **Verwendung**:

```sh
x claw cron history <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Aufgabenname |
| `#2` | Zeitstempel der Ausführung (Unix-Epoche), ohne Angabe wird der letzte Lauf angezeigt |
