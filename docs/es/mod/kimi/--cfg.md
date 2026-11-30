---
url: /es/mod/kimi/--cfg.md
---
# x kimi --cfg

Gestión de la configuración, permite administrar el apikey, el proxy predeterminado de las solicitudes, etc.

## Ejemplos

Mostrar la configuración actual del módulo kimi.

```sh
x kimi --cfg cat
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x kimi --cfg cat](#x-kimi-cfg-cat) | Mostrar los elementos de configuración |
| [x kimi --cfg apikey=](#x-kimi-cfg-apikey) | apikey |
| [x kimi --cfg model=](#x-kimi-cfg-model) | Selección de modelo (predeterminado kimi-for-code) |
| [x kimi --cfg maxtoken=](#x-kimi-cfg-maxtoken) | Establecer el token máximo, no es necesario |
| [x kimi --cfg set](#x-kimi-cfg-set) | Establecer la configuración de kimi code |


### x kimi --cfg cat

Mostrar los elementos de configuración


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

Selección de modelo (predeterminado kimi-for-code)


- **Uso**:

```sh
x kimi --cfg|cfg model=
```

### x kimi --cfg maxtoken=

Establecer el token máximo, no es necesario


- **Uso**:

```sh
x kimi --cfg|cfg maxtoken=
```

### x kimi --cfg set

Establecer la configuración de kimi code


- **Uso**:

```sh
x kimi --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x kimi --cfg set apikey=](#x-kimi-cfg-set-apikey) | apikey |
| [x kimi --cfg set model=](#x-kimi-cfg-set-model) | Selección de modelo (predeterminado kimi-for-code) |
| [x kimi --cfg set maxtoken=](#x-kimi-cfg-set-maxtoken) | Establecer el token máximo, no es necesario |


### x kimi --cfg set apikey=

apikey


- **Uso**:

```sh
x kimi --cfg|cfg set apikey=
```

### x kimi --cfg set model=

Selección de modelo (predeterminado kimi-for-code)


- **Uso**:

```sh
x kimi --cfg|cfg set model=
```

### x kimi --cfg set maxtoken=

Establecer el token máximo, no es necesario


- **Uso**:

```sh
x kimi --cfg|cfg set maxtoken=
```