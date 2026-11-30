---
url: /es/mod/moonshot.md
---
# x moonshot

Usa los servicios de IA proporcionados por Moonshot, el gran modelo de Moonshot se llama Kimi


::: tip
- Obtener la clave API de Moonshot: https://platform.moonshot.cn/console/api-keys
- En un entorno interactivo, use `x moonshot init` para inicializar la configuración. La configuración se guardará localmente.
- También puede ejecutar `x moonshot --cfg apikey=<apikey>` para añadir la clave de acceso.
:::


## Ejemplos

Traducir el contenido del archivo al chino

```sh
x moonshot chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Traducir el contenido del archivo al chino (usando un alias)

```sh
@kimi --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Calcular el número de tokens consumidos

```sh
x moonshot chat request --count --file ./abstract.cn.md "Translate to chinese"
```

Listar todos los modelos

```sh
x moonshot model ls
```
## Introducción



El módulo Moonshot es la herramienta de línea de comandos para el modelo Moonshot Kimi, impulsado por x-cmd e implementado principalmente con posix shell, awk y curl.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x moonshot init](/es/mod/moonshot/init.md) | Inicializar la configuración en modo interactivo |
| [x moonshot --cur](/es/mod/moonshot/--cur.md) | Gestión de los valores predeterminados de la sesión actual |
| [x moonshot --cfg](/es/mod/moonshot/--cfg.md) | Gestionar elementos de configuración como apikey, etc. |
| [x moonshot chat](/es/mod/moonshot/chat.md) | Chatear con moonshot |
| [x moonshot file](/es/mod/moonshot/file.md) | Gestión de archivos |
| [x moonshot balance](/es/mod/moonshot/balance.md) | Consulta del saldo de la cuenta |
| [x moonshot model](/es/mod/moonshot/model.md) | Visualización y gestión de modelos |
