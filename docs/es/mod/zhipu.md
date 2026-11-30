---
url: /es/mod/zhipu.md
---
# x zhipu

Usar el modelo de IA de Zhipu


::: tip
- Sitio web oficial de Zhipu: https://bigmodel.cn
- Obtener la clave API de Zhipu: https://bigmodel.cn/usercenter/proj-mgmt/apikeys
- En el entorno interactivo, use `x zhipu init` para inicializar la configuración. La configuración se guardará localmente.
- Ejecute el comando `x zhipu --cfg apikey=<apikey>` para agregar una apikey de acceso.
:::


## Ejemplos

Probar con los modelos de IA de Zhipu

```sh
@glm "What is the history of the Great Wall?"
@glm --model glm-4.7 "How many Rs are there in the word strawberry?"'

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x zhipu init](/es/mod/zhipu/init.md) | Inicializar la configuración en modo interactivo |
| [x zhipu --cfg](/es/mod/zhipu/--cfg.md) | Gestionar elementos de configuración como apikey y model |
| [x zhipu --cur](/es/mod/zhipu/--cur.md) | Gestión de valores predeterminados de la sesión actual |
