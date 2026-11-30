---
url: /es/mod/apk/mirror.md
---
# x apk mirror

Configurar el espejo de apk para debian/ubuntu

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x apk mirror ls](#x-apk-mirror-ls) | Listar las fuentes de espejo disponibles |
| [x apk mirror current](#x-apk-mirror-current) | Obtener la url de la fuente de espejo actual |
| [x apk mirror set](#x-apk-mirror-set) | Establecer la fuente de espejo: seleccione una de las fuentes actuales y luego configúrela |
| [x apk mirror unset](#x-apk-mirror-unset) | Restablecer la fuente al original oficial |


### x apk mirror ls

Listar las fuentes de espejo disponibles


- **Uso**:

```sh
x apk mirror ls
```

### x apk mirror current

Obtener la url de la fuente de espejo actual


- **Uso**:

```sh
x apk mirror current
```

### x apk mirror set

Establecer la fuente de espejo: seleccione una de las fuentes actuales y luego configúrela


- **Uso**:

```sh
x apk mirror set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la fuente de espejo |


### x apk mirror unset

Restablecer la fuente al original oficial


- **Uso**:

```sh
x apk mirror unset
```