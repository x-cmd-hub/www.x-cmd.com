---
url: /es/mod/yum/mirror.md
---
# x yum mirror

Establecer el espejo de yum para Debian/Ubuntu

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x yum mirror ls](#x-yum-mirror-ls) | Listar los servidores espejo disponibles |
| [x yum mirror current](#x-yum-mirror-current) | Obtener la URL del servidor espejo actual |
| [x yum mirror set](#x-yum-mirror-set) | Establecer el servidor espejo, elegir uno de los actuales y aplicarlo |
| [x yum mirror unset](#x-yum-mirror-unset) | Restablecer la fuente a la oficial original |


### x yum mirror ls

Listar los servidores espejo disponibles


- **Uso**:

```sh
x yum mirror|--xmirror ls
```

### x yum mirror current

Obtener la URL del servidor espejo actual


- **Uso**:

```sh
x yum mirror|--xmirror current
```

### x yum mirror set

Establecer el servidor espejo, elegir uno de los actuales y aplicarlo


- **Uso**:

```sh
x yum mirror|--xmirror set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre del servidor espejo |


### x yum mirror unset

Restablecer la fuente a la oficial original


- **Uso**:

```sh
x yum mirror|--xmirror unset
```