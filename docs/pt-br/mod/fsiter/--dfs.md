---
url: /pt-br/mod/fsiter/--dfs.md
---
# x fsiter --dfs

Travessia em profundidade da árvore de diretórios

## Uso

```sh
x fsiter --dfs <#1> <#2> <#3> <#4>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório inicial |
| `#2` | Profundidade inicial (0 por padrão, nível atual) |
| `#3` | Profundidade máxima a partir da inicial (0 por padrão = apenas filhos diretos) |
| `#4` | Comando de retorno de chamada executado para cada item |
