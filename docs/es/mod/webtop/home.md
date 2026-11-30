---
url: /es/mod/webtop/home.md
---
# x webtop home

Gestión del mapeo del directorio HOME para el contenedor webtop

## Ejemplos

Muéstrame la ruta asignada para el directorio HOME del contenedor webtop

```sh
x webtop home get
```

Ir al directorio HOME asignado al contenedor x-webtop-40000

```sh
x webtop home cd x-webtop-40000
```

Eliminar el mapeo del directorio HOME del contenedor x-webtop-40000

```sh
x webtop home rm x-webtop-40000
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x webtop home get](#x-webtop-home-get) | Muéstrame la ruta asignada para el directorio HOME del contenedor webtop |
| [x webtop home cd](#x-webtop-home-cd) | Ir al directorio HOME asignado al contenedor webtop |
| [x webtop home ls](#x-webtop-home-ls) | Comprueba el directorio HOME asignado al contenedor webtop (las aplicaciones interactivas están habilitadas de forma predeterminada) |
| [x webtop home rm](#x-webtop-home-rm) | Eliminar el mapeo del directorio HOME del contenedor webtop |


### x webtop home get

Muéstrame la ruta asignada para el directorio HOME del contenedor webtop


- **Uso**:

```sh
x webtop home get
```

### x webtop home cd

Ir al directorio HOME asignado al contenedor webtop


- **Uso**:

```sh
x webtop home cd <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Contenedores webtop |


### x webtop home ls

Comprueba el directorio HOME asignado al contenedor webtop (las aplicaciones interactivas están habilitadas de forma predeterminada)


- **Uso**:

```sh
x webtop home ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--app` | Activar la aplicación interactiva |
| `--raw` | Mostrar los datos originales |


### x webtop home rm

Eliminar el mapeo del directorio HOME del contenedor webtop


- **Uso**:

```sh
x webtop home rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Contenedores webtop |
