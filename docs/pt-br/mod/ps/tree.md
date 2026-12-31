---
url: /pt-br/mod/ps/tree.md
---
# x ps tree

Exibir a árvore de processos usando travessia BFS.

Suporta vários formatos de saída e pode detectar automaticamente com base no stdout.

## Exemplo

Exemplo: exibir a árvore de processos do PID 1 (saída TSV padrão)

```sh
x ps tree 1
```

Exemplo: saída no formato CSV

```sh
x ps tree 1 --csv
```

Exemplo: exibir apenas os PIDs dos processos filhos

```sh
x ps tree 1 --pidlist
```

Exemplo: saída invertida (da folha para a raiz)

```sh
x ps tree 1 --reverse
```

Exemplo: exibir com interface de usuário interativa

```sh
x ps tree 1 --app
```

## Uso

```sh
x ps tree <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | PID raiz para a travessia da árvore (padrão: 1) |
