---
url: /pt-br/mod/claude/statusline.md
---
# x claude statusline

Gerencie o componente da linha de status do Claude Code (equivalente a `x theme statusline`)

## Exemplo

Configurar a statusline do Claude Code com o tema el (padrão)

```sh
x claude stl setup
```

Configurar a linha de status do Claude Code com o tema "ice"

```sh
x claude stl setup --theme ice
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x claude statusline setup](#x-claude-statusline-setup) | Configurar a linha de status do Claude Code com o theme especificado |


### x claude statusline setup

Configurar a linha de status do Claude Code com o theme especificado


- **Uso**:

```sh
x claude statusline|stl setup [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--theme` |  | Especificar o tema da linha de status |
