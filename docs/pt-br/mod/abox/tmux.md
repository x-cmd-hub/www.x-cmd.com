---
url: /pt-br/mod/abox/tmux.md
---
# x abox tmux

Conectar ao contêiner via tmux


::: tip Inicia uma sessão tmux no contêiner, adequada a tarefas interativas longas.
Se nenhum nome de contêiner for especificado, conecta por padrão ao contêiner chamado "abox-0".
:::


## Exemplo

Conectar ao contêiner padrão via tmux

```sh
x abox tmux
```

Conectar ao contêiner chamado mybox via tmux (forma abreviada)

```sh
x abox t mybox
```

Conectar ao contêiner chamado mybox via tmux e iniciar uma sessão tmux chamada claude

```sh
x abox t mybox:claude
```

## Uso

```sh
x abox tmux|t <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contêiner (opcional, padrão abox-0) |
