---
url: /es/mod/moonshot/--cfg.md
---
# x moonshot --cfg

Gestionar elementos de configuración como apikey, etc.

## Ejemplos

Establecer el modelo predeterminado en kimi-k2-0711-preview.

```sh
x moonshot --cfg model="kimi-k2-0711-preview "
```

Mostrar la configuración actual del módulo moonshot.

```sh
x moonshot --cfg cat
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x moonshot --cfg cat](#x-moonshot-cfg-cat) | Mostrar el elemento de configuración |
| [x moonshot --cfg apikey=](#x-moonshot-cfg-apikey) | apikey |
| [x moonshot --cfg model=](#x-moonshot-cfg-model) | elección de modelo (por defecto kimi-latest) |
| [x moonshot --cfg maxtoken=](#x-moonshot-cfg-maxtoken) | Establecer el número máximo de tokens, no es necesario |
| [x moonshot --cfg set](#x-moonshot-cfg-set) | Establecer la configuración de moonshot |
| [x moonshot --cfg rm](#x-moonshot-cfg-rm) | Eliminar el elemento de configuración especificado |


### x moonshot --cfg cat

Mostrar el elemento de configuración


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

elección de modelo (por defecto kimi-latest)


- **Uso**:

```sh
x moonshot --cfg|cfg model=
```

### x moonshot --cfg maxtoken=

Establecer el número máximo de tokens, no es necesario


- **Uso**:

```sh
x moonshot --cfg|cfg maxtoken=
```

### x moonshot --cfg set

Establecer la configuración de moonshot


- **Uso**:

```sh
x moonshot --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x moonshot --cfg set apikey=](#x-moonshot-cfg-set-apikey) | apikey |
| [x moonshot --cfg set model=](#x-moonshot-cfg-set-model) | elección de modelo (por defecto kimi-latest) |
| [x moonshot --cfg set maxtoken=](#x-moonshot-cfg-set-maxtoken) | Establecer el número máximo de tokens, no es necesario |


### x moonshot --cfg set apikey=

apikey


- **Uso**:

```sh
x moonshot --cfg|cfg set apikey=
```

### x moonshot --cfg set model=

elección de modelo (por defecto kimi-latest)


- **Uso**:

```sh
x moonshot --cfg|cfg set model=
```

### x moonshot --cfg set maxtoken=

Establecer el número máximo de tokens, no es necesario


- **Uso**:

```sh
x moonshot --cfg|cfg set maxtoken=
```

### x moonshot --cfg rm

Eliminar el elemento de configuración especificado


- **Uso**:

```sh
x moonshot --cfg|cfg rm
```