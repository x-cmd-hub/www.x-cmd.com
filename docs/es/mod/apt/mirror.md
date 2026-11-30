---
url: /es/mod/apt/mirror.md
---
# x apt mirror

Configurar el espejo de apt para Debian/Ubuntu

## Ejemplos

Establecer la fuente del espejo de apt en el espejo de la Universidad de Tsinghua (TUNA)

```sh
x apt mirror set tuna
```

Listar las fuentes de espejo disponibles

```sh
x apt mirror ls
```

Restaurar la configuración del espejo

```sh
x apt mirror unset
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x apt mirror ls](#x-apt-mirror-ls) | Listar las fuentes de espejo disponibles |
| [x apt mirror current](#x-apt-mirror-current) | Obtener la url de la fuente de espejo actual |
| [x apt mirror set](#x-apt-mirror-set) | Establecer la fuente de espejo: seleccione una de las fuentes actuales y luego configúrela |
| [x apt mirror unset](#x-apt-mirror-unset) | Restaurar la configuración del espejo |


### x apt mirror ls

Listar las fuentes de espejo disponibles


- **Uso**:

```sh
x apt mirror ls
```

### x apt mirror current

Obtener la url de la fuente de espejo actual


- **Uso**:

```sh
x apt mirror current
```

### x apt mirror set

Establecer la fuente de espejo: seleccione una de las fuentes actuales y luego configúrela


- **Uso**:

```sh
x apt mirror set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la fuente de espejo |


### x apt mirror unset

Restaurar la configuración del espejo


- **Uso**:

```sh
x apt mirror unset
```