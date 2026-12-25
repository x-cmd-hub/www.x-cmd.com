---
url: /pt-pt/mod/worker/stop.md
---
# x worker stop

Parar o processo worker especificado e remover o seu ficheiro de estado


::: tip
O processo bloqueou? Aumenta --timeout (predefinição 3s); o SIGKILL é acionado após o tempo limite. Os logs e os ficheiros cmd são preservados
:::


## Utilização

```sh
x worker stop [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace |
| `--name` |  | Especificar o nome do worker |
| `--timeout` |  | Segundos de espera pelo SIGTERM antes de forçar SIGKILL |
