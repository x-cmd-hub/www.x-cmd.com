---
url: /es/mod/mac/tidsudo.md
---
# x mac tidsudo

Gestionar la compatibilidad con TouchID para la autenticación de sudo

## Ejemplos

Usar la huella dactilar (TouchID) para la autenticación de sudo y recurrir a la verificación por contraseña si falla

```sh
x mac tidsudo enable
```

Comprobar el estado actual de la autenticación TouchID

```sh
x mac tidsudo status
```

Deshabilitar TouchID para la autenticación de sudo y volver a la verificación solo con contraseña

```sh
x mac tidsudo disable
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac tidsudo status](#x-mac-tidsudo-status) | Comprobar si TouchID está habilitado para la autenticación de sudo |
| [x mac tidsudo enable](#x-mac-tidsudo-enable) | Usar la huella dactilar (TouchID) para la autenticación de sudo y recurrir a la verificación por contraseña si falla |
| [x mac tidsudo disable](#x-mac-tidsudo-disable) | Deshabilitar TouchID para la autenticación de sudo y volver a la verificación solo con contraseña |


### x mac tidsudo status

Comprobar si TouchID está habilitado para la autenticación de sudo


- **Uso**:

```sh
x mac tidsudo status
```

### x mac tidsudo enable

Usar la huella dactilar (TouchID) para la autenticación de sudo y recurrir a la verificación por contraseña si falla


- **Uso**:

```sh
x mac tidsudo enable
```

### x mac tidsudo disable

Deshabilitar TouchID para la autenticación de sudo y volver a la verificación solo con contraseña


- **Uso**:

```sh
x mac tidsudo disable
```