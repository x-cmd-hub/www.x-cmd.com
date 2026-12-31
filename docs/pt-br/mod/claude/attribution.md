---
url: /pt-br/mod/claude/attribution.md
---
# x claude attribution

Gerenciar a configuração de atribuição de conteúdo gerado por IA

## Exemplo

Defina a mensagem de atribuição de IA padrão

```sh
x claude attr use
```

Definir a atribuição padrão como a mensagem Co-Authored-By especificada

```sh
x claude attr use --msg "Co-Authored-By: deepseek <noreply@x-cmd.com>"
```

Definir globalmente a mensagem de atribuição de IA

```sh
x claude attr use -g
```

Exibir a configuração de atribuição atual

```sh
x claude attr cat
```

Exibir a configuração de atribuição global

```sh
x claude attr cat -g
```

Remover a configuração de atribuição

```sh
x claude attr rm
```

Remova a configuração global de atribuição

```sh
x claude attr rm -g
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x claude attribution use](#x-claude-attribution-use) | Definir a mensagem de atribuição do commit |
| [x claude attribution rm](#x-claude-attribution-rm) | Remover a configuração de atribuição do commit |
| [x claude attribution cat](#x-claude-attribution-cat) | Exibir o arquivo de configuração de atribuição atual |


### x claude attribution use

Definir a mensagem de atribuição do commit


- **Uso**:

```sh
x claude attribution|attr use|set [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--co`, `--co-author` |  | Especificar o nome do coautor |
| `--msg` |  |  |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-g`, `--global` | Definir a atribuição no ambiente de usuário global |


### x claude attribution rm

Remover a configuração de atribuição do commit


- **Uso**:

```sh
x claude attribution|attr rm [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-g`, `--global` | Remover a atribuição do ambiente global do usuário |


### x claude attribution cat

Exibir o arquivo de configuração de atribuição atual


- **Uso**:

```sh
x claude attribution|attr cat [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-g`, `--global` | Exibir a atribuição do ambiente global do usuário |
