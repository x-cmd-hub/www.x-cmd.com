---
url: /pt-pt/mod/kimi/--cfg.md
---
# x kimi --cfg

Gestão de configuração, permite gerir a apikey, o proxy predefinido dos pedidos, etc.

## Exemplos

Mostrar a configuração atual do módulo kimi.

```sh
x kimi --cfg cat
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x kimi --cfg cat](#x-kimi-cfg-cat) | Apresentar os itens de configuração |
| [x kimi --cfg apikey=](#x-kimi-cfg-apikey) | apikey |
| [x kimi --cfg model=](#x-kimi-cfg-model) | Escolha do modelo (predefinição kimi-for-code) |
| [x kimi --cfg maxtoken=](#x-kimi-cfg-maxtoken) | Definir o token máximo, não necessário |
| [x kimi --cfg set](#x-kimi-cfg-set) | Definir a configuração do kimi code |


### x kimi --cfg cat

Apresentar os itens de configuração


- **Utilização**:

```sh
x kimi --cfg|cfg cat
```

### x kimi --cfg apikey=

apikey


- **Utilização**:

```sh
x kimi --cfg|cfg apikey=
```

### x kimi --cfg model=

Escolha do modelo (predefinição kimi-for-code)


- **Utilização**:

```sh
x kimi --cfg|cfg model=
```

### x kimi --cfg maxtoken=

Definir o token máximo, não necessário


- **Utilização**:

```sh
x kimi --cfg|cfg maxtoken=
```

### x kimi --cfg set

Definir a configuração do kimi code


- **Utilização**:

```sh
x kimi --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x kimi --cfg set apikey=](#x-kimi-cfg-set-apikey) | apikey |
| [x kimi --cfg set model=](#x-kimi-cfg-set-model) | Escolha do modelo (predefinição kimi-for-code) |
| [x kimi --cfg set maxtoken=](#x-kimi-cfg-set-maxtoken) | Definir o token máximo, não necessário |


### x kimi --cfg set apikey=

apikey


- **Utilização**:

```sh
x kimi --cfg|cfg set apikey=
```

### x kimi --cfg set model=

Escolha do modelo (predefinição kimi-for-code)


- **Utilização**:

```sh
x kimi --cfg|cfg set model=
```

### x kimi --cfg set maxtoken=

Definir o token máximo, não necessário


- **Utilização**:

```sh
x kimi --cfg|cfg set maxtoken=
```