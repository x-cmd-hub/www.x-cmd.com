---
url: /pt-pt/mod/weixin/listen.md
---
# x weixin listen

Long polling de mensagens do WeChat

## Exemplos

Começar a escutar mensagens

```sh
x weixin listen poll
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x weixin listen poll](#x-weixin-listen-poll) | Long polling de novas mensagens |


### x weixin listen poll

Long polling de novas mensagens


- **Utilização**:

```sh
x weixin listen poll [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tempo limite da sondagem em milissegundos |
