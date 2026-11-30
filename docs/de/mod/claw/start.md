---
url: /de/mod/claw/start.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> start

Den Hintergrunddienst von x claw starten


::: tip Startet nur den x-claw-service-Daemon; es wird keine IM-Plattform automatisch verbunden.
Nach dem Start verbinden Sie eine Plattform mit `x claw connect <im>`, z. B.:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    Wenn aktive IM-Chats vorhanden sind, hält der Dienst-Heartbeat sie am Leben.



    Andernfalls wird eine empfohlene, bereite Plattform protokolliert.
:::


## Beispiele

Szenario: Den Hintergrunddienst claw starten

```sh
x claw start
```

Szenario: WeChat nach dem Start des Dienstes manuell verbinden

```sh
x claw connect weixin
```

Szenario: Alle Feishu-Gruppen nach dem Start des Dienstes manuell verbinden

```sh
x claw connect feishu:groups
```

## Verwendung

```sh
x claw start
```