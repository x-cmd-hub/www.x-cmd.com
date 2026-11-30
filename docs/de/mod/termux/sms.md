---
url: /de/mod/termux/sms.md
---
# x termux sms

Verwaltung von SMS auf dem Mobilgerät.

## Beispiele

eine SMS senden

```sh
x termux sms send -n <telephone number> <content>
```

SMS-Inhalte lesen und auflisten

```sh
x termux sms ls
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x termux sms send](#x-termux-sms-send) | eine SMS senden. |
| [x termux sms ls](#x-termux-sms-ls) | SMS-Inhalte lesen und auflisten (standardmäßig mit fzf zur Verschönerung). |


### x termux sms send

eine SMS senden.


- **Verwendung**:

```sh
x termux sms send <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | SMS-Inhalt. |


### x termux sms ls

SMS-Inhalte lesen und auflisten (standardmäßig mit fzf zur Verschönerung).


- **Verwendung**:

```sh
x termux sms ls
```