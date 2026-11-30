---
url: /es/mod/mac/alias.md
---
# x mac alias

Establecer un alias para el comando `x mac`

## Ejemplos

Activar la función de alias, establecerlo en mcli y usar mcli en lugar de x mac en el futuro

```sh
x mac alias enable mcli
```

Activar la función de alias, si no se proporciona ningún parámetro, el valor predeterminado es m, y puedes usar m en lugar de x mac en el futuro

```sh
x mac alias enable
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac alias status](#x-mac-alias-status) | Consultar el estado actual del alias del comando `x mac` |
| [x mac alias enable](#x-mac-alias-enable) | Establecer y activar un alias para el comando `x mac` |
| [x mac alias disable](#x-mac-alias-disable) | Desactivar el alias establecido |


### x mac alias status

Consultar el estado actual del alias del comando `x mac`


- **Uso**:

```sh
x mac alias status
```

### x mac alias enable

Establecer y activar un alias para el comando `x mac`


- **Uso**:

```sh
x mac alias enable <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | alias |


### x mac alias disable

Desactivar el alias establecido


- **Uso**:

```sh
x mac alias disable
```