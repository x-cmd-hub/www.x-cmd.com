---
url: /pt-pt/mod/umami/cfg.md
---
# x umami cfg

Gerir a configuração do módulo umami

## Utilização

```sh
x umami cfg|--cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x umami cfg cat](#x-umami-cfg-cat) | Mostrar o item de configuração |
| [x umami cfg set](#x-umami-cfg-set) | Configurar o módulo Umami |


### x umami cfg cat

Mostrar o item de configuração


- **Utilização**:

```sh
x umami cfg|--cfg cat
```

### x umami cfg set

Configurar o módulo Umami


- **Exemplos**:

Definir o token de acesso

```sh
x umami cfg set token=<your-token>
```

Definir o token e o endpoint

```sh
x umami cfg set token=<token> endpoint=<endpoint>
```

Definir o token com um profile

```sh
x umami cfg set token=<token> --profile myprofile
```

Apresentar a configuração atual

```sh
x umami cfg cat
```

- **Utilização**:

```sh
x umami cfg|--cfg set <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |
