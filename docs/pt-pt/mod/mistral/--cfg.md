---
url: /pt-pt/mod/mistral/--cfg.md
---
# x mistral --cfg

Gerir itens de configuração como apikey, etc.

## Exemplos

Definir mistral-small como modelo predefinido.

```sh
x mistral --cfg model="mistral-small"
```

Exibir a configuração atual do módulo mistral.

```sh
x mistral --cfg cat
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mistral --cfg cat](#x-mistral-cfg-cat) | Mostrar o item de configuração |
| [x mistral --cfg apikey=](#x-mistral-cfg-apikey) | apikey |
| [x mistral --cfg model=](#x-mistral-cfg-model) | escolha do modelo (predefinição mistral-pro) |
| [x mistral --cfg maxtoken=](#x-mistral-cfg-maxtoken) | Definir o número máximo de tokens, não é necessário |
| [x mistral --cfg set](#x-mistral-cfg-set) | Definir a configuração do mistral |
| [x mistral --cfg rm](#x-mistral-cfg-rm) | Remover o item de configuração especificado |


### x mistral --cfg cat

Mostrar o item de configuração


- **Utilização**:

```sh
x mistral --cfg cat
```

### x mistral --cfg apikey=

apikey


- **Utilização**:

```sh
x mistral --cfg apikey=
```

### x mistral --cfg model=

escolha do modelo (predefinição mistral-pro)


- **Utilização**:

```sh
x mistral --cfg model=
```

### x mistral --cfg maxtoken=

Definir o número máximo de tokens, não é necessário


- **Utilização**:

```sh
x mistral --cfg maxtoken=
```

### x mistral --cfg set

Definir a configuração do mistral


- **Utilização**:

```sh
x mistral --cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mistral --cfg set apikey=](#x-mistral-cfg-set-apikey) | apikey |
| [x mistral --cfg set model=](#x-mistral-cfg-set-model) | escolha do modelo (predefinição mistral-pro) |
| [x mistral --cfg set maxtoken=](#x-mistral-cfg-set-maxtoken) | Definir o número máximo de tokens, não é necessário |


### x mistral --cfg set apikey=

apikey


- **Utilização**:

```sh
x mistral --cfg set apikey=
```

### x mistral --cfg set model=

escolha do modelo (predefinição mistral-pro)


- **Utilização**:

```sh
x mistral --cfg set model=
```

### x mistral --cfg set maxtoken=

Definir o número máximo de tokens, não é necessário


- **Utilização**:

```sh
x mistral --cfg set maxtoken=
```

### x mistral --cfg rm

Remover o item de configuração especificado


- **Utilização**:

```sh
x mistral --cfg rm
```