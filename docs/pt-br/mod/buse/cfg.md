---
url: /pt-br/mod/buse/cfg.md
---
# x buse cfg

Gerenciar os arquivos de configuração e as preferências do módulo buse

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x buse cfg clear](#x-buse-cfg-clear) | Limpar todos os valores padrão da sessão e restaurar os valores padrão do arquivo de configuração |
| [x buse cfg cat](#x-buse-cfg-cat) | Mostrar todos os valores padrão atuais da sessão |
| [x buse cfg set](#x-buse-cfg-set) | Definir os valores padrão da sessão buse atual usada pelo módulo |


### x buse cfg clear

Limpar todos os valores padrão da sessão e restaurar os valores padrão do arquivo de configuração


- **Uso**:

```sh
x buse cfg|--cfg clear
```

### x buse cfg cat

Mostrar todos os valores padrão atuais da sessão


- **Uso**:

```sh
x buse cfg|--cfg cat
```

### x buse cfg set

Definir os valores padrão da sessão buse atual usada pelo módulo


- **Uso**:

```sh
x buse cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x buse cfg set model=](#x-buse-cfg-set-model) | Modelo a usar |
| [x buse cfg set headless=](#x-buse-cfg-set-headless) | Ativar ou desativar o modo headless do navegador |
| [x buse cfg set mcp=](#x-buse-cfg-set-mcp) | Ativar ou desativar o modo de servidor MCP |


### x buse cfg set model=

Modelo a usar


- **Uso**:

```sh
x buse cfg|--cfg set model=
```

### x buse cfg set headless=

Ativar ou desativar o modo headless do navegador


- **Uso**:

```sh
x buse cfg|--cfg set headless=
```

### x buse cfg set mcp=

Ativar ou desativar o modo de servidor MCP


- **Uso**:

```sh
x buse cfg|--cfg set mcp=
```