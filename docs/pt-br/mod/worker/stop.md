---
url: /pt-br/mod/worker/stop.md
---
# x worker stop

Parar o processo worker especificado e remover seu arquivo de estado


::: tip
O processo travou? Aumente --timeout (padrão 3s); o SIGKILL é acionado após o tempo limite. Os logs e os arquivos cmd são preservados
:::


## Uso

```sh
x worker stop [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace |
| `--name` |  | Especificar o nome do worker |
| `--timeout` |  | Segundos de espera pelo SIGTERM antes de forçar SIGKILL |
