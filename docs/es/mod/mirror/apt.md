---
url: /es/mod/mirror/apt.md
---
# x mirror apt

Configurar el espejo de apt para debian/ubuntu

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mirror apt ls](#x-mirror-apt-ls) | Listar las fuentes de espejo disponibles |
| [x mirror apt current](#x-mirror-apt-current) | Obtener la URL de la fuente de espejo actual |
| [x mirror apt set](#x-mirror-apt-set) | Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela |
| [x mirror apt unset](#x-mirror-apt-unset) | Restaurando la configuración del espejo |


### x mirror apt ls

Listar las fuentes de espejo disponibles


- **Uso**:

```sh
x mirror apt ls
```

### x mirror apt current

Obtener la URL de la fuente de espejo actual


- **Uso**:

```sh
x mirror apt current
```

### x mirror apt set

Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela


- **Uso**:

```sh
x mirror apt set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la fuente de espejo |


### x mirror apt unset

Restaurando la configuración del espejo


- **Uso**:

```sh
x mirror apt unset
```