---
url: /pt-pt/mod/buse/cfg.md
---
# x buse cfg

Gerir os ficheiros de configuração e as preferências do módulo buse

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x buse cfg clear](#x-buse-cfg-clear) | Limpar todos os valores predefinidos da sessão e repor os valores predefinidos do ficheiro de configuração |
| [x buse cfg cat](#x-buse-cfg-cat) | Mostrar todos os valores predefinidos atuais da sessão |
| [x buse cfg set](#x-buse-cfg-set) | Definir os valores predefinidos da sessão buse atual usada pelo módulo |


### x buse cfg clear

Limpar todos os valores predefinidos da sessão e repor os valores predefinidos do ficheiro de configuração


- **Utilização**:

```sh
x buse cfg|--cfg clear
```

### x buse cfg cat

Mostrar todos os valores predefinidos atuais da sessão


- **Utilização**:

```sh
x buse cfg|--cfg cat
```

### x buse cfg set

Definir os valores predefinidos da sessão buse atual usada pelo módulo


- **Utilização**:

```sh
x buse cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x buse cfg set model=](#x-buse-cfg-set-model) | Modelo a usar |
| [x buse cfg set headless=](#x-buse-cfg-set-headless) | Ativar ou desativar o modo headless do navegador |
| [x buse cfg set mcp=](#x-buse-cfg-set-mcp) | Ativar ou desativar o modo de servidor MCP |


### x buse cfg set model=

Modelo a usar


- **Utilização**:

```sh
x buse cfg|--cfg set model=
```

### x buse cfg set headless=

Ativar ou desativar o modo headless do navegador


- **Utilização**:

```sh
x buse cfg|--cfg set headless=
```

### x buse cfg set mcp=

Ativar ou desativar o modo de servidor MCP


- **Utilização**:

```sh
x buse cfg|--cfg set mcp=
```