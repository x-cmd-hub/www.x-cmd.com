---
url: /es/mod/deepseek/cookbook-1.md
---

# x deepseek - Integra el servicio de IA de DeepSeek en la línea de comandos

## Consigue la API KEY de DeepSeek

Para los usuarios nuevos, `DeepSeek` ofrece una cuota de API gratuita de `10` RMB para que pruebes su servicio de IA.

::: tip
Después de registrarte e iniciar sesión en tu cuenta de DeepSeek, puedes conseguir la API Key en https://platform.deepseek.com/api_keys
:::

Después de registrarte e iniciar sesión en tu `DeepSeek`, puedes conseguir la `DeepSeek API Key` en [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys).

Los pasos para obtenerla son estos:

::::ol
:::li Visita la página de API Keys
Abre la página web [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys)
:::

:::li Crea una API Key nueva
Haz clic en la opción `API keys` del menú de la izquierda -> Haz clic en el botón `Create new API key`
![deepseek.api_key_1.webp](/es/image/mod/deepseek.api_key_1.webp)
:::

:::li Escribe el nombre y créala
Rellena el campo `Name` del formulario emergente -> Haz clic en el botón `Create API key`
![deepseek.api_key_2.webp](/es/image/mod/deepseek.api_key_2.webp)
:::

:::li Copia la API Key
Tras crearla correctamente, haz clic en el botón `Copy` para copiar las `API keys` al portapapeles
![deepseek.api_key_3.webp](/es/image/mod/deepseek.api_key_3.webp)
:::
::::

::: warning
Guarda tu API Key en un lugar seguro y evita que se filtre
:::

## Inicializa la configuración de deepseek en x-cmd

`x-cmd` ofrece comandos sencillos para configurar el servicio `DeepSeek` y acceder desde la línea de comandos a las funciones de `AI` de `DeepSeek`.

Ejecuta el siguiente comando para completar la configuración en un momento:

```sh
x deepseek init
```

![init.webp](/es/image/mod/deepseek.init.webp)

Al ejecutar este comando verás una interfaz de configuración TUI. En ella solo tienes que pegar la `DeepSeek API Key` que has obtenido en el sitio indicado, moverte hasta `execute` y pulsar Enter para completar la configuración inicial.

## Usa el servicio de IA de DeepSeek

`x-cmd` ofrece el comando `@ds` para usar el servicio de `AI` de `DeepSeek` en la línea de comandos.

::::ul
:::li Obtén ayuda y respuestas al instante
```sh
@ds "Un comando: cambiar el propietario de un archivo"
```
![deepseek.chat_1](/es/image/mod/deepseek.chat_1.en.webp)
:::

:::li Interpreta archivos de código
```sh
@ds -f ./code.py "Comprueba si el código tiene problemas potenciales"
```
![deepseek.chat_2](/es/image/mod/deepseek.chat_2.en.webp)
:::

:::li Analiza los resultados de un comando
```sh
jq --help | @ds
jq --help | @ds "Cómo extraer los valores de campos concretos de archivos JSON"
```
![deepseek.chat_3](/es/image/mod/deepseek.chat_3.en.webp)
:::
::::

Puedes integrar `DeepSeek AI` en tu flujo de trabajo con los métodos anteriores, así que tendrás `DeepSeek AI` a mano en cualquier momento de tu trabajo de desarrollo.

---

[Más] Si quieres saber más del módulo deepseek, visita el sitio web oficial de x-cmd - x-cmd.com/mod/deepseek
