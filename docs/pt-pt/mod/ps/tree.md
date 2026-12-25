---
url: /pt-pt/mod/ps/tree.md
---
# x ps tree

Apresentar a árvore de processos usando travessia BFS.

Suporta vários formatos de saída e pode detetar automaticamente com base no stdout.

## Exemplos

Exemplo: apresentar a árvore de processos do PID 1 (saída TSV por defeito)

```sh
x ps tree 1
```

Exemplo: saída no formato CSV

```sh
x ps tree 1 --csv
```

Exemplo: apresentar apenas os PIDs dos processos filhos

```sh
x ps tree 1 --pidlist
```

Exemplo: saída invertida (da folha para a raiz)

```sh
x ps tree 1 --reverse
```

Exemplo: apresentar com interface de utilizador interativa

```sh
x ps tree 1 --app
```

## Utilização

```sh
x ps tree <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | PID raiz para a travessia da árvore (por defeito: 1) |
