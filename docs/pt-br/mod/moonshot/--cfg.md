---
url: /pt-br/mod/moonshot/--cfg.md
---
# x moonshot --cfg

Gerenciar itens de configuração como apikey, etc.

## Exemplo

Definir o modelo padrão como kimi-k2-0711-preview.

```sh
x moonshot --cfg model="kimi-k2-0711-preview "
```

Exibir a configuração atual do módulo moonshot.

```sh
x moonshot --cfg cat
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x moonshot --cfg cat](#x-moonshot-cfg-cat) | Exibir o item de configuração |
| [x moonshot --cfg apikey=](#x-moonshot-cfg-apikey) | apikey |
| [x moonshot --cfg model=](#x-moonshot-cfg-model) | escolha do modelo (padrão kimi-latest) |
| [x moonshot --cfg maxtoken=](#x-moonshot-cfg-maxtoken) | Definir o número máximo de tokens, não é necessário |
| [x moonshot --cfg set](#x-moonshot-cfg-set) | Definir a configuração do moonshot |
| [x moonshot --cfg rm](#x-moonshot-cfg-rm) | Remover o item de configuração especificado |


### x moonshot --cfg cat

Exibir o item de configuração


- **Uso**:

```sh
x moonshot --cfg|cfg cat
```

### x moonshot --cfg apikey=

apikey


- **Uso**:

```sh
x moonshot --cfg|cfg apikey=
```

### x moonshot --cfg model=

escolha do modelo (padrão kimi-latest)


- **Uso**:

```sh
x moonshot --cfg|cfg model=
```

### x moonshot --cfg maxtoken=

Definir o número máximo de tokens, não é necessário


- **Uso**:

```sh
x moonshot --cfg|cfg maxtoken=
```

### x moonshot --cfg set

Definir a configuração do moonshot


- **Uso**:

```sh
x moonshot --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x moonshot --cfg set apikey=](#x-moonshot-cfg-set-apikey) | apikey |
| [x moonshot --cfg set model=](#x-moonshot-cfg-set-model) | escolha do modelo (padrão kimi-latest) |
| [x moonshot --cfg set maxtoken=](#x-moonshot-cfg-set-maxtoken) | Definir o número máximo de tokens, não é necessário |


### x moonshot --cfg set apikey=

apikey


- **Uso**:

```sh
x moonshot --cfg|cfg set apikey=
```

### x moonshot --cfg set model=

escolha do modelo (padrão kimi-latest)


- **Uso**:

```sh
x moonshot --cfg|cfg set model=
```

### x moonshot --cfg set maxtoken=

Definir o número máximo de tokens, não é necessário


- **Uso**:

```sh
x moonshot --cfg|cfg set maxtoken=
```

### x moonshot --cfg rm

Remover o item de configuração especificado


- **Uso**:

```sh
x moonshot --cfg|cfg rm
```