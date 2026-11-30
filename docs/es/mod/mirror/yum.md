---
url: /es/mod/mirror/yum.md
---
# x mirror yum

Configurar el espejo de yum para centos/redhat

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mirror yum ls](#x-mirror-yum-ls) | Listar las fuentes de espejo disponibles |
| [x mirror yum current](#x-mirror-yum-current) | Obtener la URL de la fuente de espejo actual |
| [x mirror yum set](#x-mirror-yum-set) | Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela |
| [x mirror yum unset](#x-mirror-yum-unset) | Restablecer la fuente al original oficial |


### x mirror yum ls

Listar las fuentes de espejo disponibles


- **Uso**:

```sh
x mirror yum ls
```

### x mirror yum current

Obtener la URL de la fuente de espejo actual


- **Uso**:

```sh
x mirror yum current
```

### x mirror yum set

Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela


- **Uso**:

```sh
x mirror yum set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la fuente de espejo |


### x mirror yum unset

Restablecer la fuente al original oficial


- **Uso**:

```sh
x mirror yum unset
```