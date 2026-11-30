---
url: /es/mod/dnf/mirror.md
---
# x dnf mirror

Establecer el espejo de dnf para Debian/Ubuntu

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x dnf mirror ls](#x-dnf-mirror-ls) | Listar las fuentes de espejo disponibles |
| [x dnf mirror current](#x-dnf-mirror-current) | Obtener la URL de la fuente de espejo actual |
| [x dnf mirror set](#x-dnf-mirror-set) | Establecer la fuente de espejo: seleccione una de las fuentes actuales y aplíquela |
| [x dnf mirror unset](#x-dnf-mirror-unset) | Restablecer la fuente a la fuente oficial original |


### x dnf mirror ls

Listar las fuentes de espejo disponibles


- **Uso**:

```sh
x dnf mirror ls
```

### x dnf mirror current

Obtener la URL de la fuente de espejo actual


- **Uso**:

```sh
x dnf mirror current
```

### x dnf mirror set

Establecer la fuente de espejo: seleccione una de las fuentes actuales y aplíquela


- **Uso**:

```sh
x dnf mirror set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la fuente del espejo |


### x dnf mirror unset

Restablecer la fuente a la fuente oficial original


- **Uso**:

```sh
x dnf mirror unset
```