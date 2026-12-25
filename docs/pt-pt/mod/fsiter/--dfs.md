---
url: /pt-pt/mod/fsiter/--dfs.md
---
# x fsiter --dfs

Travessia em profundidade da árvore de diretórios

## Utilização

```sh
x fsiter --dfs <#1> <#2> <#3> <#4>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório inicial |
| `#2` | Profundidade inicial (0 por predefinição, nível atual) |
| `#3` | Profundidade máxima a partir da inicial (0 por predefinição = apenas filhos diretos) |
| `#4` | Comando de retorno de chamada executado para cada item |
