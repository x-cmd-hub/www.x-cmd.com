---
url: /pt-br/mod/umami/event.md
---
# x umami event

Obter dados de eventos

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x umami event ls](#x-umami-event-ls) | Obtém a contagem de registros de eventos e chaves de campo do site em um intervalo de tempo específico |
| [x umami event field](#x-umami-event-field) | Obtém a contagem de registros de chaves e valores de campo do site em um intervalo de tempo específico |
| [x umami event stat](#x-umami-event-stat) | Obtém um resumo de eventos, campos e registros do site em um intervalo de tempo específico |


### x umami event ls

Obtém a contagem de registros de eventos e chaves de campo do site em um intervalo de tempo específico


- **Exemplo**:

Obter lista de eventos (tabela interativa por padrão)

```sh
x umami event ls x-cmd
```

Obter eventos em formato CSV

```sh
x umami event ls x-cmd --csv
```

Obter eventos em formato JSON

```sh
x umami event ls x-cmd --raw
```

Obter eventos em um intervalo de tempo

```sh
x umami event ls x-cmd --startAt 0 --endAt 9999999999999
```

Filtrar por nome do evento

```sh
x umami event ls x-cmd --event pageview
```

- **Uso**:

```sh
x umami event ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |


### x umami event field

Obtém a contagem de registros de chaves e valores de campo do site em um intervalo de tempo específico


- **Exemplo**:

Obter estatísticas de campos de eventos (tabela interativa por padrão)

```sh
x umami event field x-cmd
```

Obter estatísticas de campos em formato CSV

```sh
x umami event field x-cmd --csv
```

Obter estatísticas de campos em formato JSON

```sh
x umami event field x-cmd --raw
```

Obter estatísticas de campos em um intervalo de tempo

```sh
x umami event field x-cmd --startAt 0 --endAt 9999999999999
```

- **Uso**:

```sh
x umami event field <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |


### x umami event stat

Obtém um resumo de eventos, campos e registros do site em um intervalo de tempo específico


- **Exemplo**:

Obter resumo das estatísticas de eventos

```sh
x umami event stat x-cmd
```

Obter estatísticas em formato JSON

```sh
x umami event stat x-cmd --json
```

Obter estatísticas em um intervalo de tempo

```sh
x umami event stat x-cmd --startAt 0 --endAt 9999999999999
```

- **Uso**:

```sh
x umami event stat <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |
