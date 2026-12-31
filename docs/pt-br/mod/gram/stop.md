---
url: /pt-br/mod/gram/stop.md
---
# x gram stop

Encerrar todos os processos de agente cortando as conexões HTTP/HTTPS (equivalente a stop 2), arquivar todos os diretórios de memória dos agentes e então remover os diretórios originais.

## Uso

```sh
x gram stop|kill <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia (0-5)<br>`0` &#124; `1` &#124; `2` &#124; `3` &#124; `4` ... |
