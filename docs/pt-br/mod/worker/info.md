---
url: /pt-br/mod/worker/info.md
---
# x worker info

Mostrar os detalhes do worker


::: tip
A saída inclui PID, hora de início e estado (ongoing/done); útil em scripts para verificar se um worker ainda está ativo
:::


## Uso

```sh
x worker info [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace |
| `--name` |  | Especificar o nome do worker |
