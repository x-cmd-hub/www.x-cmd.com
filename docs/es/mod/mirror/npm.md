---
url: /es/mod/mirror/npm.md
---
# x mirror npm

Configurar el espejo de npm para el desarrollo de Javascript/Typescript

## Ejemplos

Listar las fuentes de espejo de npm disponibles

```sh
x mirror npm ls
```

Obtener la URL de la fuente de espejo que usa npm actualmente

```sh
x mirror npm current
```

Configurar npm para que use la fuente de espejo de Alibaba Cloud

```sh
x mirror npm set npmmirror
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mirror npm ls](#x-mirror-npm-ls) | Listar las fuentes de espejo disponibles |
| [x mirror npm set](#x-mirror-npm-set) | Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela |
| [x mirror npm current](#x-mirror-npm-current) | Obtener la URL de la fuente de espejo actual |
| [x mirror npm unset](#x-mirror-npm-unset) | Restablecer la fuente al original oficial |


### x mirror npm ls

Listar las fuentes de espejo disponibles


- **Uso**:

```sh
x mirror npm ls
```

### x mirror npm set

Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela


- **Uso**:

```sh
x mirror npm set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la fuente de espejo |


### x mirror npm current

Obtener la URL de la fuente de espejo actual


- **Uso**:

```sh
x mirror npm current
```

### x mirror npm unset

Restablecer la fuente al original oficial


- **Uso**:

```sh
x mirror npm unset
```