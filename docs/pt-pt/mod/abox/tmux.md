---
url: /pt-pt/mod/abox/tmux.md
---
# x abox tmux

Ligar ao contentor via tmux


::: tip Inicia uma sessão tmux no contentor, adequada a tarefas interativas longas.
Se não for especificado nenhum nome de contentor, liga por defeito ao contentor chamado "abox-0".
:::


## Exemplos

Ligar ao contentor predefinido via tmux

```sh
x abox tmux
```

Ligar ao contentor chamado mybox via tmux (forma abreviada)

```sh
x abox t mybox
```

Ligar ao contentor chamado mybox via tmux e iniciar uma sessão tmux chamada claude

```sh
x abox t mybox:claude
```

## Utilização

```sh
x abox tmux|t <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contentor (opcional, predefinição abox-0) |
