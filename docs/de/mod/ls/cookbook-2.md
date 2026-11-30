---
url: /de/mod/ls/cookbook-2.md
---

# x ls (2) - Systeminformationen ansehen

## Prozessinformationen ansehen

`x ls :ps` liefert eine interaktive App, mit der du alle laufenden Prozesse des aktuellen Systems samt ihren Basisinformationen (Prozess-ID, Speicherbelegung usw.) schnell siehst. Sie eignet sich für alle, die Prozesse häufig prüfen und steuern müssen.

```sh
x ls :ps
```

![x ls :ps 1](/de/image/mod/ls.2_1.webp)

![x ls :ps 2](/de/image/mod/ls.2_2.webp)

- In der interaktiven App:
   - Mit Tastenkürzeln kannst du verschiedene Prozesse durchstöbern und die Details zu jedem Prozess ansehen.
   - Nachdem du einen Prozess ausgewählt und Enter gedrückt hast, bekommst du ein Menü mit schnellen Folgeaktionen, etwa Details ansehen oder den Prozess beenden.

## CPU-Informationen ansehen

`x ls :cpu` zeigt schnell die CPU-Konfiguration und den Status des aktuellen Systems an, darunter Prozessormodell, Anzahl der Kerne, Anzahl der Threads und mehr.

```sh
x ls :cpu
```

![x ls :cpu](/de/image/mod/ls.2_3.webp)

## Informationen zum virtuellen Speicher ansehen

`x ls :mem` zeigt die Belegung des virtuellen Speichers des aktuellen Systems an, darunter Gesamtspeicher, belegter Speicher, freier Speicher und weitere Kennzahlen.

```sh
x ls :mem
```

![x ls :mem](/de/image/mod/ls.2_4.webp)

---
[Mehr] Mehr zum ls-Modul erfährst du auf der offiziellen x-cmd-Website - x-cmd.com/mod/ls
