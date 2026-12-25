---
url: /pt-pt/mod/clawhub/--cfg.md
---
# x clawhub --cfg

Gerir itens de configuração (ver/definir/eliminar)

## Exemplos

Apresentar a configuração atual do módulo clawhub.

```sh
x clawhub --cfg cat
```

Voltar ao site principal (útil quando a sincronização do espelho está atrasada)

```sh
x clawhub --cfg endpoint="https://clawhub.ai"
```

## Utilização

```sh
x clawhub --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x clawhub --cfg clear](#x-clawhub-cfg-clear) | Limpa todos os valores predefinidos definidos na sessão atual e restaura o valor predefinido do registo de configuração |
| [x clawhub --cfg cat](#x-clawhub-cfg-cat) | Listar todos os valores atuais da sessão |


### x clawhub --cfg clear

Limpa todos os valores predefinidos definidos na sessão atual e restaura o valor predefinido do registo de configuração


- **Utilização**:

```sh
x clawhub --cfg clear
```

### x clawhub --cfg cat

Listar todos os valores atuais da sessão


- **Utilização**:

```sh
x clawhub --cfg cat
```