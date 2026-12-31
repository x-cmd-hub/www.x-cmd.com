---
url: /pt-br/mod/gcal/cfg.md
---
# x gcal cfg

Gerenciar arquivos de configuração e preferências, como o código do país e o tipo de calendário

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gcal cfg clear](#x-gcal-cfg-clear) | Limpar todos os valores padrão definidos na sessão atual e voltar aos valores padrão do registro de configuração |
| [x gcal cfg cat](#x-gcal-cfg-cat) | Listar todos os valores atuais da sessão |
| [x gcal cfg set](#x-gcal-cfg-set) | Definir os valores padrão para a sessão atual, incluindo o código do país e o tipo de calendário |


### x gcal cfg clear

Limpar todos os valores padrão definidos na sessão atual e voltar aos valores padrão do registro de configuração


- **Uso**:

```sh
x gcal cfg|--cfg clear
```

### x gcal cfg cat

Listar todos os valores atuais da sessão


- **Uso**:

```sh
x gcal cfg|--cfg cat
```

### x gcal cfg set

Definir os valores padrão para a sessão atual, incluindo o código do país e o tipo de calendário


- **Uso**:

```sh
x gcal cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gcal cfg set cc=](#x-gcal-cfg-set-cc) | Código de país padrão para os calendários de feriados |
| [x gcal cfg set type=](#x-gcal-cfg-set-type) | Tipo de formato de calendário |


### x gcal cfg set cc=

Código de país padrão para os calendários de feriados


- **Uso**:

```sh
x gcal cfg|--cfg set cc=
```

### x gcal cfg set type=

Tipo de formato de calendário


- **Uso**:

```sh
x gcal cfg|--cfg set type=
```