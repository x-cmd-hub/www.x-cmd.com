---
url: /es/mod/env/depend.md
---
# x env depend

Comprobar las dependencias de los paquetes

## Ejemplos

Encontrar qué paquetes instalados dependen de node

```sh
x env depend dependency node
```

Encontrar las dependencias del paquete ts-node

```sh
x env depend dependent ts-node
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x env depend dependent](#x-env-depend-dependent) | Encontrar las dependencias de un paquete especificado |
| [x env depend dependency](#x-env-depend-dependency) | Encontrar los paquetes instalados que dependen de un software especificado |


### x env depend dependent

Encontrar las dependencias de un paquete especificado


- **Uso**:

```sh
x env depend dependent
```

### x env depend dependency

Encontrar los paquetes instalados que dependen de un software especificado


- **Uso**:

```sh
x env depend dependency
```