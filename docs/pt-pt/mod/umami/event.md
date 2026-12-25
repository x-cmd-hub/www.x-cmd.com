---
url: /pt-pt/mod/umami/event.md
---
# x umami event

Obter dados de eventos

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x umami event ls](#x-umami-event-ls) | Obtém a contagem de registos de eventos e chaves de campo do site num intervalo de tempo específico |
| [x umami event field](#x-umami-event-field) | Obtém a contagem de registos de chaves e valores de campo do site num intervalo de tempo específico |
| [x umami event stat](#x-umami-event-stat) | Obtém um resumo de eventos, campos e registos do site num intervalo de tempo específico |


### x umami event ls

Obtém a contagem de registos de eventos e chaves de campo do site num intervalo de tempo específico


- **Exemplos**:

Obter lista de eventos (tabela interativa por predefinição)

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

Obter eventos num intervalo de tempo

```sh
x umami event ls x-cmd --startAt 0 --endAt 9999999999999
```

Filtrar por nome do evento

```sh
x umami event ls x-cmd --event pageview
```

- **Utilização**:

```sh
x umami event ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |


### x umami event field

Obtém a contagem de registos de chaves e valores de campo do site num intervalo de tempo específico


- **Exemplos**:

Obter estatísticas de campos de eventos (tabela interativa por predefinição)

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

Obter estatísticas de campos num intervalo de tempo

```sh
x umami event field x-cmd --startAt 0 --endAt 9999999999999
```

- **Utilização**:

```sh
x umami event field <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |


### x umami event stat

Obtém um resumo de eventos, campos e registos do site num intervalo de tempo específico


- **Exemplos**:

Obter resumo das estatísticas de eventos

```sh
x umami event stat x-cmd
```

Obter estatísticas em formato JSON

```sh
x umami event stat x-cmd --json
```

Obter estatísticas num intervalo de tempo

```sh
x umami event stat x-cmd --startAt 0 --endAt 9999999999999
```

- **Utilização**:

```sh
x umami event stat <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | site &lt;name&gt; ou .id=&lt;websiteId&gt; |
