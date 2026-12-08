---
url: /pl/mod/weixin/listen.md
---
# x weixin listen

Długie odpytywanie wiadomości WeChat

## Przykłady

Rozpocznij nasłuch wiadomości

```sh
x weixin listen poll
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x weixin listen poll](#x-weixin-listen-poll) | Długie odpytywanie nowych wiadomości |


### x weixin listen poll

Długie odpytywanie nowych wiadomości


- **Użycie**:

```sh
x weixin listen poll [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Limit czasu odpytywania w milisekundach |
