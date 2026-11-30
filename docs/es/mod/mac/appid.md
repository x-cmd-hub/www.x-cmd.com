---
url: /es/mod/mac/appid.md
---
# x mac appid

Listar todas las aplicaciones instaladas en el directorio /Applications junto con sus App ID

## Ejemplos

Listar las aplicaciones instaladas en el directorio /Applications

```sh
x mac appid ls
```

Encontrar el App ID de Docker Desktop

```sh
x mac appid get Docker.app
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac appid ls](#x-mac-appid-ls) | Listar los App ID de todas las aplicaciones |
| [x mac appid get](#x-mac-appid-get) | Obtener el App ID de una aplicación específica |


### x mac appid ls

Listar los App ID de todas las aplicaciones


- **Uso**:

```sh
x mac appid ls
```

### x mac appid get

Obtener el App ID de una aplicación específica


- **Uso**:

```sh
x mac appid get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la aplicación |
