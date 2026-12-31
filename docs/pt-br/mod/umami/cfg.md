---
url: /pt-br/mod/umami/cfg.md
---
# x umami cfg

Gerenciar a configuração do módulo umami

## Uso

```sh
x umami cfg|--cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x umami cfg cat](#x-umami-cfg-cat) | Exibir o item de configuração |
| [x umami cfg set](#x-umami-cfg-set) | Configurar o módulo Umami |


### x umami cfg cat

Exibir o item de configuração


- **Uso**:

```sh
x umami cfg|--cfg cat
```

### x umami cfg set

Configurar o módulo Umami


- **Exemplo**:

Definir o token de acesso

```sh
x umami cfg set token=<your-token>
```

Definir o token e o endpoint

```sh
x umami cfg set token=<token> endpoint=<endpoint>
```

Definir o token com um perfil

```sh
x umami cfg set token=<token> --profile myprofile
```

Exibir a configuração atual

```sh
x umami cfg cat
```

- **Uso**:

```sh
x umami cfg|--cfg set <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |
