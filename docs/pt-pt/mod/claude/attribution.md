---
url: /pt-pt/mod/claude/attribution.md
---
# x claude attribution

Gerir a configuração de atribuição de conteúdo gerado por IA

## Exemplos

Define a mensagem de atribuição de IA predefinida

```sh
x claude attr use
```

Definir a atribuição predefinida como a mensagem Co-Authored-By especificada

```sh
x claude attr use --msg "Co-Authored-By: deepseek <noreply@x-cmd.com>"
```

Definir globalmente a mensagem de atribuição de IA

```sh
x claude attr use -g
```

Apresentar a configuração de atribuição atual

```sh
x claude attr cat
```

Apresentar a configuração de atribuição global

```sh
x claude attr cat -g
```

Remover a configuração de atribuição

```sh
x claude attr rm
```

Remove a configuração global de atribuição

```sh
x claude attr rm -g
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claude attribution use](#x-claude-attribution-use) | Definir a mensagem de atribuição do commit |
| [x claude attribution rm](#x-claude-attribution-rm) | Remover a configuração de atribuição do commit |
| [x claude attribution cat](#x-claude-attribution-cat) | Apresentar o ficheiro de configuração de atribuição atual |


### x claude attribution use

Definir a mensagem de atribuição do commit


- **Utilização**:

```sh
x claude attribution|attr use|set [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--co`, `--co-author` |  | Especificar o nome do coautor |
| `--msg` |  |  |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-g`, `--global` | Definir a atribuição no ambiente de utilizador global |


### x claude attribution rm

Remover a configuração de atribuição do commit


- **Utilização**:

```sh
x claude attribution|attr rm [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-g`, `--global` | Remover a atribuição do ambiente global do utilizador |


### x claude attribution cat

Apresentar o ficheiro de configuração de atribuição atual


- **Utilização**:

```sh
x claude attribution|attr cat [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-g`, `--global` | Apresentar a atribuição do ambiente global do utilizador |
