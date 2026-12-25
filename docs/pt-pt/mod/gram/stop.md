---
url: /pt-pt/mod/gram/stop.md
---
# x gram stop

Encerrar todos os processos de agente cortando as ligações HTTP/HTTPS (equivalente a stop 2), arquivar todos os diretórios de memória dos agentes e depois remover os diretórios originais.

## Utilização

```sh
x gram stop|kill <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia (0-5)<br>`0` &#124; `1` &#124; `2` &#124; `3` &#124; `4` ... |
