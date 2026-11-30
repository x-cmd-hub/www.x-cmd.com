---
url: /es/mod/mirror/gem.md
---
# x mirror gem

Configurar el espejo de gem para el desarrollo de Ruby

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mirror gem ls](#x-mirror-gem-ls) | Listar las fuentes de espejo disponibles |
| [x mirror gem current](#x-mirror-gem-current) | Obtener la URL de la fuente de espejo actual |
| [x mirror gem set](#x-mirror-gem-set) | Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela |
| [x mirror gem unset](#x-mirror-gem-unset) | Restablecer la fuente al original oficial |


### x mirror gem ls

Listar las fuentes de espejo disponibles


- **Uso**:

```sh
x mirror gem ls
```

### x mirror gem current

Obtener la URL de la fuente de espejo actual


- **Uso**:

```sh
x mirror gem current
```

### x mirror gem set

Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela


- **Uso**:

```sh
x mirror gem set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la fuente de espejo |


### x mirror gem unset

Restablecer la fuente al original oficial


- **Uso**:

```sh
x mirror gem unset
```