---
url: /pl/mod/claw/cron.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> cron

Zarządzanie zadaniami cyklicznymi (opakowanie x cron)


::: tip 'x claw cron' opakowuje 'x cron'.
Wszystkie podpolecenia oprócz 'add' są przekazywane bezpośrednio.

'add' wykonuje podstawową walidację: ostrzega, gdy polecenie nie zaczyna się od 'x claw agentrequest'.

Przestrzeń nazw jest zarządzana wewnętrznie; NIE próbuj jej nadpisywać.
:::

::: tip
Przed dodaniem pierwszego zadania potwierdź strefę czasową użytkownika i w razie potrzeby użyj podpolecenia tz.
:::


## Przykłady

Przykład: codziennie o 9:00 wysyłaj poranny raport przez WeChat (wiadomość zawiera Goal/Tools/Steps/Output/Delivery)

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

Przykład: ustaw strefę czasową na UTC+8 (CST-8)

```sh
x claw cron tz CST-8
```

Przykład: codziennie o 2:00 uruchamiaj skrypt kopii zapasowej wygenerowany przez Agenta

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

Przykład: codziennie o 8:00 wysyłaj prognozę pogody dla dzielnicy Baiyun w Guangzhou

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

Przykład: usuń zadanie morning-report

```sh
x claw cron rm --name "morning-report"
```

Przykład: wypisz wszystkie zaplanowane zadania

```sh
x claw cron ls
```

Przykład: sprawdź, czy wyrażenie pasuje do bieżącego czasu

```sh
x claw cron match "0 9 * * *"
```

Przykład: natychmiast wykonaj zadanie morning-report

```sh
x claw cron exec --name "morning-report"
```

Przykład: ustaw strefę czasową na Asia/Shanghai

```sh
x claw cron tz Asia/Shanghai
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claw cron add](#x-claw-cron-add) | Dodaje zaplanowane zadanie. 2. argument MUSI być wykonywalnym ciągiem poleceń. |
| [x claw cron rm](#x-claw-cron-rm) | Usuń zaplanowane zadanie |
| [x claw cron ls](#x-claw-cron-ls) | Wypisz wszystkie zadania |
| [x claw cron match](#x-claw-cron-match) | Sprawdź, czy dany czas pasuje do wyrażenia cron |
| [x claw cron run](#x-claw-cron-run) | Uruchom demona cron w pierwszym planie |
| [x claw cron exec](#x-claw-cron-exec) | Wykonaj bezpośrednio polecenie zadania (pomiń harmonogram, do testów) |
| [x claw cron tz](#x-claw-cron-tz) | Ustaw lub wyświetl strefę czasową |
| [x claw cron history](#x-claw-cron-history) | Pokaż szczegóły wykonania zadania (bez znacznika czasu pokazuje ostatnie uruchomienie) |


### x claw cron add

Dodaje zaplanowane zadanie. 2. argument MUSI być wykonywalnym ciągiem poleceń.



::: tip 2. argument (polecenie) MUSI być wykonywalnym ciągiem znaków, a nie interaktywną komendą TTY.
Aby powiadomić użytkownika lub uruchomić agenta AI, użyj 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; '&lt;msg&gt;''.

&lt;msg&gt; trafia do NOWEGO agenta o ZERO pamięci, więc MUSI zawierać: Goal, Tools, Steps, Output i Delivery.

Dla zadań samodzielnych (bez agenta/wiadomości) użyj dowolnego wykonywalnego polecenia, np. 'bash /path/to/agent-generated-backup.sh'.
:::

::: tip
Przed dodaniem pierwszego zadania potwierdź strefę czasową użytkownika i w razie potrzeby użyj podpolecenia tz.
:::


- **Przykłady**:

Przykład: codziennie o 9:00 wysyłaj poranny raport przez WeChat (wiadomość zawiera Goal/Tools/Steps/Output/Delivery)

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

Przykład: codziennie o 2:00 uruchamiaj skrypt kopii zapasowej wygenerowany przez Agenta

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

Przykład: codziennie o 8:00 wysyłaj prognozę pogody dla dzielnicy Baiyun w Guangzhou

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

- **Użycie**:

```sh
x claw cron add [FLAGS] <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Wyrażenie cron (np. '0 9 * * *') |
| `#2` | Polecenie do wykonania. Zwykle 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; "&lt;msg&gt;"',
aby uruchomić agenta AI i powiadomić użytkownika. Jeśli agent/wiadomość nie są potrzebne, nadal musi to być polecenie wykonywalne (nie interaktywne).
 |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--name` | Nazwa zadania (musi być unikalna) |
| `--desc` | Opis zadania |
| `--once` | Uruchom raz i automatycznie usuń po wykonaniu |


### x claw cron rm

Usuń zaplanowane zadanie


- **Przykłady**:

Przykład: usuń zadanie morning-report

```sh
x claw cron rm --name "morning-report"
```

- **Użycie**:

```sh
x claw cron rm [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--name` | Nazwa zadania |


### x claw cron ls

Wypisz wszystkie zadania


- **Przykłady**:

Przykład: wypisz wszystkie zaplanowane zadania

```sh
x claw cron ls
```

- **Użycie**:

```sh
x claw cron ls
```

### x claw cron match

Sprawdź, czy dany czas pasuje do wyrażenia cron


- **Przykłady**:

Przykład: sprawdź, czy wyrażenie pasuje do bieżącego czasu

```sh
x claw cron match "0 9 * * *"
```

- **Użycie**:

```sh
x claw cron match
```

### x claw cron run

Uruchom demona cron w pierwszym planie


- **Przykłady**:

Przykład: uruchom demona cron w pierwszym planie

```sh
x claw cron run
```

- **Użycie**:

```sh
x claw cron run
```

### x claw cron exec

Wykonaj bezpośrednio polecenie zadania (pomiń harmonogram, do testów)


- **Przykłady**:

Przykład: natychmiast wykonaj zadanie morning-report

```sh
x claw cron exec --name "morning-report"
```

- **Użycie**:

```sh
x claw cron exec [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--name` | Nazwa zadania |


### x claw cron tz

Ustaw lub wyświetl strefę czasową


- **Przykłady**:

Przykład: ustaw strefę czasową na Asia/Shanghai

```sh
x claw cron tz Asia/Shanghai
```

- **Użycie**:

```sh
x claw cron tz
```

### x claw cron history

Pokaż szczegóły wykonania zadania (bez znacznika czasu pokazuje ostatnie uruchomienie)


- **Przykłady**:

Przykład: pokaż szczegóły ostatniego uruchomienia zadania morning-report

```sh
x claw cron history morning-report
```

Przykład: pokaż szczegóły wykonania morning-report przy wskazanym znaczniku czasu

```sh
x claw cron history morning-report 1752300000
```

- **Użycie**:

```sh
x claw cron history <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa zadania |
| `#2` | Znacznik czasu wykonania (epoka unix), pomiń, aby pokazać ostatnie uruchomienie |
