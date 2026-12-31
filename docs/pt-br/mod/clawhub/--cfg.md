---
url: /pt-br/mod/clawhub/--cfg.md
---
# x clawhub --cfg

Gerenciar itens de configuração (ver/definir/excluir)

## Exemplo

Exibir a configuração atual do módulo clawhub.

```sh
x clawhub --cfg cat
```

Voltar ao site principal (útil quando a sincronização do espelho está atrasada)

```sh
x clawhub --cfg endpoint="https://clawhub.ai"
```

## Uso

```sh
x clawhub --cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x clawhub --cfg clear](#x-clawhub-cfg-clear) | Limpa todos os valores padrão definidos na sessão atual e restaura o valor padrão do registro de configuração |
| [x clawhub --cfg cat](#x-clawhub-cfg-cat) | Listar todos os valores atuais da sessão |


### x clawhub --cfg clear

Limpa todos os valores padrão definidos na sessão atual e restaura o valor padrão do registro de configuração


- **Uso**:

```sh
x clawhub --cfg clear
```

### x clawhub --cfg cat

Listar todos os valores atuais da sessão


- **Uso**:

```sh
x clawhub --cfg cat
```