---
url: /pt-br/mod/mistral/--cfg.md
---
# x mistral --cfg

Gerenciar itens de configuração como apikey, etc.

## Exemplo

Definir o modelo padrão como mistral-small.

```sh
x mistral --cfg model="mistral-small"
```

Exibir a configuração atual do módulo mistral.

```sh
x mistral --cfg cat
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mistral --cfg cat](#x-mistral-cfg-cat) | Exibir o item de configuração |
| [x mistral --cfg apikey=](#x-mistral-cfg-apikey) | apikey |
| [x mistral --cfg model=](#x-mistral-cfg-model) | escolha do modelo（padrão mistral-pro） |
| [x mistral --cfg maxtoken=](#x-mistral-cfg-maxtoken) | Definir o número máximo de tokens, não é necessário |
| [x mistral --cfg set](#x-mistral-cfg-set) | Definir a configuração do mistral |
| [x mistral --cfg rm](#x-mistral-cfg-rm) | Remover o item de configuração especificado |


### x mistral --cfg cat

Exibir o item de configuração


- **Uso**:

```sh
x mistral --cfg cat
```

### x mistral --cfg apikey=

apikey


- **Uso**:

```sh
x mistral --cfg apikey=
```

### x mistral --cfg model=

escolha do modelo（padrão mistral-pro）


- **Uso**:

```sh
x mistral --cfg model=
```

### x mistral --cfg maxtoken=

Definir o número máximo de tokens, não é necessário


- **Uso**:

```sh
x mistral --cfg maxtoken=
```

### x mistral --cfg set

Definir a configuração do mistral


- **Uso**:

```sh
x mistral --cfg set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x mistral --cfg set apikey=](#x-mistral-cfg-set-apikey) | apikey |
| [x mistral --cfg set model=](#x-mistral-cfg-set-model) | escolha do modelo（padrão mistral-pro） |
| [x mistral --cfg set maxtoken=](#x-mistral-cfg-set-maxtoken) | Definir o número máximo de tokens, não é necessário |


### x mistral --cfg set apikey=

apikey


- **Uso**:

```sh
x mistral --cfg set apikey=
```

### x mistral --cfg set model=

escolha do modelo（padrão mistral-pro）


- **Uso**:

```sh
x mistral --cfg set model=
```

### x mistral --cfg set maxtoken=

Definir o número máximo de tokens, não é necessário


- **Uso**:

```sh
x mistral --cfg set maxtoken=
```

### x mistral --cfg rm

Remover o item de configuração especificado


- **Uso**:

```sh
x mistral --cfg rm
```