---
url: /es/mod/gemini.md
---
# x gemini

Usar modelos de Gemini AI


::: tip
- Obtener la clave de API de Gemini: https://aistudio.google.com/app/api-keys
- En el entorno interactivo, use `x gemini init` para inicializar la configuración. La configuración se guardará localmente.
- Ejecute el comando `x gemini --cfg apikey=<apikey>` para agregar una clave de acceso.
- Se puede usar rápidamente mediante el comando @gemini
- Nota: el módulo gemini de x-cmd (incluido @gemini) se basa en la API de Gemini, no en el gemini-cli oficial de Google. Para usar la CLI oficial, ejecute `x env use gemini-cli` y luego use el comando `gemini`
:::


## Ejemplos

Generar mensajes de commit de Git

```sh
git diff | @gemini generate a suitable Git commit message that follows the Conventional Commits format
```

Traducir el contenido del archivo al chino (usando alias)

```sh
@gemini --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Subir una imagen a la IA y generar contenido (usando alias)

```sh
@gemini --file pic.jpg  what is it
```

Traducir el contenido del archivo al chino

```sh
x gemini chat request --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Calcular el número de tokens consumidos

```sh
x gemini chat request --count --file ./abstract.en.md Translate to chinese
```

Listar todos los modelos

```sh
x gemini model ls
```

Chatear basándose en el contenido de Wikipedia sobre CentOS

```sh
x wkp extract CentOS | @gemini
```
## Introducción



El módulo Gemini es la herramienta de línea de comandos para el gran modelo Gemini de Google, impulsado por x-cmd e implementado principalmente con posix shell, awk y curl.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gemini init](/es/mod/gemini/init.md) | Inicializar la configuración en modo interactivo |
| [x gemini --cfg](/es/mod/gemini/--cfg.md) | Gestionar elementos de configuración como apikey, etc. |
| [x gemini --cur](/es/mod/gemini/--cur.md) | Gestión de valores predeterminados de la sesión actual |
| [x gemini model](/es/mod/gemini/model.md) | Obtener información del modelo |
| [x gemini chat](/es/mod/gemini/chat.md) | Chatear con gemini |
| [x gemini gg](/es/mod/gemini/gg.md) | Invocar la herramienta de búsqueda de Google en Gemini AI, no generar la URL de la fuente del resultado de búsqueda de forma predeterminada |
| [x gemini cli](/es/mod/gemini/cli.md) | Usar la CLI de Gemini publicada oficialmente por Google |
