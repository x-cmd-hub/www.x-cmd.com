---
url: /es/mod/webtop/--cfg.md
---
# x webtop --cfg

Gestión de la configuración

## Ejemplos

Configurar el entorno de sistema Ubuntu y el entorno de escritorio KDE predeterminados

```sh
x webtop --cfg set os=ubuntu desktop=kde
```

Ver todas las configuraciones

```sh
x webtop --cfg cat
```

## Uso

```sh
x webtop --cfg|cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x webtop --cfg cat](#x-webtop-cfg-cat) | Elemento de configuración de salida |
| [x webtop --cfg set](#x-webtop-cfg-set) | Configurar los ajustes de inicio del contenedor Webtop |
| [x webtop --cfg get](#x-webtop-cfg-get) | Mostrar la configuración de webtop |


### x webtop --cfg cat

Elemento de configuración de salida


- **Uso**:

```sh
x webtop --cfg|cfg cat
```

### x webtop --cfg set

Configurar los ajustes de inicio del contenedor Webtop


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x webtop --cfg set os=](#x-webtop-cfg-set-os) | entorno del sistema |
| [x webtop --cfg set desktop=](#x-webtop-cfg-set-desktop) | entorno de escritorio |
| [x webtop --cfg set timezone=](#x-webtop-cfg-set-timezone) | zona horaria |
| [x webtop --cfg set locale=](#x-webtop-cfg-set-locale) | configuración regional (se usa para controlar el idioma predeterminado) |
| [x webtop --cfg set user=](#x-webtop-cfg-set-user) | nombre de usuario de autenticación básica HTTP, abc es el predeterminado. |
| [x webtop --cfg set password=](#x-webtop-cfg-set-password) | contraseña de autenticación básica HTTP, abc es la predeterminada. Si no se establece, no habrá autenticación |


### x webtop --cfg set os=

entorno del sistema


- **Uso**:

```sh
x webtop --cfg|cfg set os= <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | `ubuntu` &#124; `debian` &#124; `alpine` &#124; `arch` &#124; `fedora` |


### x webtop --cfg set desktop=

entorno de escritorio


- **Uso**:

```sh
x webtop --cfg|cfg set desktop= <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | `kde` &#124; `mate` &#124; `xfce` &#124; `i3` &#124; `icewm` ... |


### x webtop --cfg set timezone=

zona horaria


- **Uso**:

```sh
x webtop --cfg|cfg set timezone= <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | `auto` |


### x webtop --cfg set locale=

configuración regional (se usa para controlar el idioma predeterminado)


- **Uso**:

```sh
x webtop --cfg|cfg set locale= <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | `auto` &#124; `en_US.UTF-8` |


### x webtop --cfg set user=

nombre de usuario de autenticación básica HTTP, abc es el predeterminado.


- **Uso**:

```sh
x webtop --cfg|cfg set user= <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg set password=

contraseña de autenticación básica HTTP, abc es la predeterminada. Si no se establece, no habrá autenticación


- **Uso**:

```sh
x webtop --cfg|cfg set password= <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg get

Mostrar la configuración de webtop


- **Uso**:

```sh
x webtop --cfg|cfg get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de configuración<br>`os` &#124; `desktop` &#124; `timezone` &#124; `locale` &#124; `user` ... |
