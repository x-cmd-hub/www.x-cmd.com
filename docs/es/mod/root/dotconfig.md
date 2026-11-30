---
url: /es/mod/root/dotconfig.md
---
# x root dotconfig

Mapear la configuración de módulos de x-cmd a ~/.config para facilitar la sincronización global con herramientas como chezmoi

## Ejemplos

Activar el enlace dotconfig y mover la configuración a ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

Ver el estado actual del enlace dotconfig

```sh
x root dotconfig status
```

Comprobar si dotconfig está activado

```sh
x root dotconfig isactivated
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x root dotconfig activate](#x-root-dotconfig-activate) | Activar el enlace dotconfig: mover el directorio de configuración a ~/.config/x-cmd-cfg y crear un enlace simbólico |
| [x root dotconfig isactivated](#x-root-dotconfig-isactivated) | Comprobar si el enlace dotconfig está activado |
| [x root dotconfig status](#x-root-dotconfig-status) | Mostrar el estado actual del enlace dotconfig |


### x root dotconfig activate

Activar el enlace dotconfig: mover el directorio de configuración a ~/.config/x-cmd-cfg y crear un enlace simbólico


- **Uso**:

```sh
x root dotconfig activate
```

### x root dotconfig isactivated

Comprobar si el enlace dotconfig está activado


- **Uso**:

```sh
x root dotconfig isactivated
```

### x root dotconfig status

Mostrar el estado actual del enlace dotconfig


- **Uso**:

```sh
x root dotconfig status
```