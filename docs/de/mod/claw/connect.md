---
url: /de/mod/claw/connect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> connect

Mit IM-Plattform(en) verbinden und den Kanal für die Nachrichtenüberwachung aktivieren. Mehrere Plattformen gleichzeitig werden unterstützt.


::: tip
Stellt vor dem Verbinden automatisch sicher, dass der entsprechende IM-Hintergrunddienst gestartet ist. Der Hintergrunddienst wird beim Verbinden automatisch gestartet und beim Trennen automatisch beendet.
:::

::: tip
Beim Verbinden mit einer Feishu-Gruppe ist die chatid die Gruppen-ID, die mit oc_ beginnt. Mit `x feishu group ls` lassen sich verfügbare Gruppen und ihre IDs auflisten. Stelle sicher, dass die Feishu-App zuerst konfiguriert ist (x feishu init).
:::

::: tip
Aktive Verbindungen mit `x claw connect --ls` anzeigen
:::


## Beispiele

Szenario: Nach dem Start des Dienstes WeChat, Telegram und alle Feishu-Gruppen auf einmal verbinden

```sh
x claw connect weixin telegram feishu:groups
```

Szenario: Bei Bedarf eine bestimmte Feishu-Gruppe verbinden (z. B. für eine gezielte Unterhaltung)

```sh
x claw connect feishu:oc_xxx
```

Szenario: Nur WeChat verbinden, geeignet für Setups mit einer einzigen Plattform

```sh
x claw connect weixin
```

Szenario: Prüfen, welche IM-Verbindungen derzeit aktiv sind

```sh
x claw connect --ls
```

## Verwendung

```sh
x claw connect [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | IM-Plattformkennung, mehrere möglich. Das Format ist `im` oder `im:chatid`.
weixin, telegram, qywx können direkt verwendet werden; feishu benötigt eine chatid, z. B. `feishu:groups` oder `feishu:oc_xxx`.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ls` | Listet die derzeit aktiven Verbindungen auf |
