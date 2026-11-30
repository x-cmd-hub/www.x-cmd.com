---
url: /de/mod/weixin/listen.md
---
# x weixin listen

Long-Polling für WeChat-Nachrichten

## Beispiele

Nachrichtenempfang starten

```sh
x weixin listen poll
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x weixin listen poll](#x-weixin-listen-poll) | Long-Polling für neue Nachrichten |


### x weixin listen poll

Long-Polling für neue Nachrichten


- **Verwendung**:

```sh
x weixin listen poll [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Zeitlimit für die Abfrage in Millisekunden |
