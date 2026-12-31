---
url: /pt-br/mod/kimi/--cfg.md
---
# x kimi --cfg

Gerenciamento de configuração, permite gerenciar apikey, proxy padrão de requisições, etc.

## Exemplo

Exibir a configuração atual do módulo kimi.

```sh
x kimi --cfg cat
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x kimi --cfg cat](#x-kimi-cfg-cat) | Exibir os itens de configuração |
| [x kimi --cfg apikey=](#x-kimi-cfg-apikey) | apikey |
| [x kimi --cfg model=](#x-kimi-cfg-model) | Escolha do modelo (padrão kimi-for-code) |
| [x kimi --cfg maxtoken=](#x-kimi-cfg-maxtoken) | Definir o token máximo, não necessário |
| [x kimi --cfg set](#x-kimi-cfg-set) | Definir a configuração do kimi code |


### x kimi --cfg cat

Exibir os itens de configuração


- **Uso**:

```sh
x kimi --cfg|cfg cat
```

### x kimi --cfg apikey=

apikey


- **Uso**:

```sh
x kimi --cfg|cfg apikey=
```

### x kimi --cfg model=

Escolha do modelo (padrão kimi-for-code)


- **Uso**:

```sh
x kimi --cfg|cfg model=
```

### x kimi --cfg maxtoken=

Definir o token máximo, não necessário


- **Uso**:

```sh
x kimi --cfg|cfg maxtoken=
```

### x kimi --cfg set

Definir a configuração do kimi code


- **Uso**:

```sh
x kimi --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x kimi --cfg set apikey=](#x-kimi-cfg-set-apikey) | apikey |
| [x kimi --cfg set model=](#x-kimi-cfg-set-model) | Escolha do modelo (padrão kimi-for-code) |
| [x kimi --cfg set maxtoken=](#x-kimi-cfg-set-maxtoken) | Definir o token máximo, não necessário |


### x kimi --cfg set apikey=

apikey


- **Uso**:

```sh
x kimi --cfg|cfg set apikey=
```

### x kimi --cfg set model=

Escolha do modelo (padrão kimi-for-code)


- **Uso**:

```sh
x kimi --cfg|cfg set model=
```

### x kimi --cfg set maxtoken=

Definir o token máximo, não necessário


- **Uso**:

```sh
x kimi --cfg|cfg set maxtoken=
```