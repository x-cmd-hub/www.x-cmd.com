---
url: /es/mod/umami/cfg.md
---
# x umami cfg

Gestionar la configuración del módulo umami

## Uso

```sh
x umami cfg|--cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x umami cfg cat](#x-umami-cfg-cat) | Mostrar el elemento de configuración |
| [x umami cfg set](#x-umami-cfg-set) | Configurar el módulo Umami |


### x umami cfg cat

Mostrar el elemento de configuración


- **Uso**:

```sh
x umami cfg|--cfg cat
```

### x umami cfg set

Configurar el módulo Umami


- **Ejemplos**:

Establecer el token de acceso

```sh
x umami cfg set token=<your-token>
```

Establecer el token y el endpoint

```sh
x umami cfg set token=<token> endpoint=<endpoint>
```

Establecer el token con un perfil

```sh
x umami cfg set token=<token> --profile myprofile
```

Mostrar la configuración actual

```sh
x umami cfg cat
```

- **Uso**:

```sh
x umami cfg|--cfg set <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |
