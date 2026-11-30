---
url: /es/mod/mirror/apk.md
---
# x mirror apk

Configurar el espejo de apk para alpine

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mirror apk ls](#x-mirror-apk-ls) | Listar las fuentes de espejo disponibles |
| [x mirror apk current](#x-mirror-apk-current) | Obtener la URL de la fuente de espejo actual |
| [x mirror apk set](#x-mirror-apk-set) | Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela |
| [x mirror apk unset](#x-mirror-apk-unset) | Restablecer la fuente al original oficial |


### x mirror apk ls

Listar las fuentes de espejo disponibles


- **Uso**:

```sh
x mirror apk ls
```

### x mirror apk current

Obtener la URL de la fuente de espejo actual


- **Uso**:

```sh
x mirror apk current
```

### x mirror apk set

Establecer la fuente de espejo, seleccione una de las fuentes actuales y luego configúrela


- **Uso**:

```sh
x mirror apk set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la fuente de espejo |


### x mirror apk unset

Restablecer la fuente al original oficial


- **Uso**:

```sh
x mirror apk unset
```