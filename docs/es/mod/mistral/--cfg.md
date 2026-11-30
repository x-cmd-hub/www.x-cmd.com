---
url: /es/mod/mistral/--cfg.md
---
# x mistral --cfg

Gestionar elementos de configuración como apikey, etc.

## Ejemplos

Establecer el modelo por defecto a mistral-small.

```sh
x mistral --cfg model="mistral-small"
```

Mostrar la configuración actual del módulo mistral.

```sh
x mistral --cfg cat
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mistral --cfg cat](#x-mistral-cfg-cat) | Mostrar el elemento de configuración |
| [x mistral --cfg apikey=](#x-mistral-cfg-apikey) | apikey |
| [x mistral --cfg model=](#x-mistral-cfg-model) | elección del modelo（por defecto mistral-pro） |
| [x mistral --cfg maxtoken=](#x-mistral-cfg-maxtoken) | Establecer el número máximo de tokens, no es necesario |
| [x mistral --cfg set](#x-mistral-cfg-set) | Configurar los ajustes de mistral |
| [x mistral --cfg rm](#x-mistral-cfg-rm) | Eliminar el elemento de configuración especificado |


### x mistral --cfg cat

Mostrar el elemento de configuración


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

elección del modelo（por defecto mistral-pro）


- **Uso**:

```sh
x mistral --cfg model=
```

### x mistral --cfg maxtoken=

Establecer el número máximo de tokens, no es necesario


- **Uso**:

```sh
x mistral --cfg maxtoken=
```

### x mistral --cfg set

Configurar los ajustes de mistral


- **Uso**:

```sh
x mistral --cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mistral --cfg set apikey=](#x-mistral-cfg-set-apikey) | apikey |
| [x mistral --cfg set model=](#x-mistral-cfg-set-model) | elección del modelo（por defecto mistral-pro） |
| [x mistral --cfg set maxtoken=](#x-mistral-cfg-set-maxtoken) | Establecer el número máximo de tokens, no es necesario |


### x mistral --cfg set apikey=

apikey


- **Uso**:

```sh
x mistral --cfg set apikey=
```

### x mistral --cfg set model=

elección del modelo（por defecto mistral-pro）


- **Uso**:

```sh
x mistral --cfg set model=
```

### x mistral --cfg set maxtoken=

Establecer el número máximo de tokens, no es necesario


- **Uso**:

```sh
x mistral --cfg set maxtoken=
```

### x mistral --cfg rm

Eliminar el elemento de configuración especificado


- **Uso**:

```sh
x mistral --cfg rm
```