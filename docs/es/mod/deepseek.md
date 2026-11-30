---
url: /es/mod/deepseek.md
---
# x deepseek

Usar el modelo de IA DeepSeek


::: tip
- Obtén la clave API de DeepSeek: https://platform.deepseek.com/api-keys
- En el entorno interactivo usa `x deepseek init` para inicializar la configuración. La configuración se guardará localmente.
- Ejecuta el comando `x deepseek --cfg apikey=<apikey>` para añadir una clave de acceso.
:::


## Ejemplos

Probar el uso del modelo DeepSeek V3

```sh
@ds "What is the history of the Great Wall?"
```

Probar el uso del modelo de razonamiento de DeepSeek

```sh
@ds --model deepseek-reasoner "How many Rs are there in the word strawberry?"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x deepseek init](/es/mod/deepseek/init.md) | Inicializar la configuración en modo interactivo |
| [x deepseek --cfg](/es/mod/deepseek/--cfg.md) | Gestionar elementos de configuración como apikey y model |
| [x deepseek --cur](/es/mod/deepseek/--cur.md) | Gestión de valores predeterminados de la sesión actual |
| [x deepseek b](/es/mod/deepseek/b.md) | Obtener el saldo actual del usuario |
