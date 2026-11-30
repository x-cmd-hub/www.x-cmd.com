---
url: /es/mod/mirror/cargo.md
---
# x mirror cargo

Configurar el espejo de cargo para el desarrollo de Rust

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mirror cargo ls](#x-mirror-cargo-ls) | Listar las fuentes de espejo disponibles |
| [x mirror cargo current](#x-mirror-cargo-current) | Obtener la URL de la fuente de espejo actual |
| [x mirror cargo set](#x-mirror-cargo-set) | Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela |
| [x mirror cargo unset](#x-mirror-cargo-unset) | Restablecer la fuente al original oficial |


### x mirror cargo ls

Listar las fuentes de espejo disponibles


- **Uso**:

```sh
x mirror cargo ls
```

### x mirror cargo current

Obtener la URL de la fuente de espejo actual


- **Uso**:

```sh
x mirror cargo current
```

### x mirror cargo set

Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela


- **Uso**:

```sh
x mirror cargo set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la fuente de espejo |


### x mirror cargo unset

Restablecer la fuente al original oficial


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mirror cargo unset ls](#x-mirror-cargo-unset-ls) | Listar las fuentes de reversión disponibles |


### x mirror cargo unset ls

Listar las fuentes de reversión disponibles


- **Uso**:

```sh
x mirror cargo unset ls
```