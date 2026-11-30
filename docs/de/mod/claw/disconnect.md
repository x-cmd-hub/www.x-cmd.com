---
url: /de/mod/claw/disconnect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> disconnect

Verbindung zu IM-Plattform(en) trennen und die Nachrichtenüberwachung beenden. Mehrere Plattformen gleichzeitig werden unterstützt.

## Beispiele

Szenario: WeChat-, Telegram- und Feishu-Gruppen vorübergehend trennen, während der Dienst weiterläuft

```sh
x claw disconnect weixin telegram feishu:groups
```

Szenario: Nur eine bestimmte Feishu-Gruppe trennen, ohne andere zu beeinflussen

```sh
x claw disconnect feishu:oc_xxx
```

Szenario: Alle WeChat-Verbindungen vollständig trennen

```sh
x claw disconnect weixin
```

## Verwendung

```sh
x claw disconnect <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | IM-Plattformkennung, mehrere erlaubt. Gleiches Format wie connect: `im` oder `im:chatid`.

    Wird chatid weggelassen, werden alle Verbindungen dieser Plattform getrennt.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |
