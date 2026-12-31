---
url: /pt-br/mod/weixin/listen.md
---
# x weixin listen

Long polling de mensagens do WeChat

## Exemplo

Começar a escutar mensagens

```sh
x weixin listen poll
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x weixin listen poll](#x-weixin-listen-poll) | Long polling de novas mensagens |


### x weixin listen poll

Long polling de novas mensagens


- **Uso**:

```sh
x weixin listen poll [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tempo limite da sondagem em milissegundos |
