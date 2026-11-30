---
url: /es/mod/cd/--history.md
---
# x cd --history

Gestión del historial

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cd --history ls](#x-cd-history-ls) | Listar todas las rutas del historial |
| [x cd --history top](#x-cd-history-top) | Añadir la ruta especificada al principio del historial |
| [x cd --history rm](#x-cd-history-rm) | Eliminar la ruta especificada del historial |
| [x cd --history head](#x-cd-history-head) | Imprimir las primeras líneas del historial en stdout |
| [x cd --history clear](#x-cd-history-clear) | Borrar el historial |
| [x cd --history trim](#x-cd-history-trim) | Recortar el historial, eliminar los registros de rutas no válidas |
| [x cd --history which](#x-cd-history-which) | Obtener la ubicación actual del archivo de historial |


### x cd --history ls

Listar todas las rutas del historial


- **Uso**:

```sh
x cd --history ls
```

### x cd --history top

Añadir la ruta especificada al principio del historial


- **Uso**:

```sh
x cd --history top <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del directorio |


### x cd --history rm

Eliminar la ruta especificada del historial


- **Uso**:

```sh
x cd --history rm <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | Ruta del directorio |


### x cd --history head

Imprimir las primeras líneas del historial en stdout


- **Uso**:

```sh
x cd --history head <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Líneas |


### x cd --history clear

Borrar el historial


- **Uso**:

```sh
x cd --history clear
```

### x cd --history trim

Recortar el historial, eliminar los registros de rutas no válidas


- **Uso**:

```sh
x cd --history trim
```

### x cd --history which

Obtener la ubicación actual del archivo de historial


- **Uso**:

```sh
x cd --history which
```