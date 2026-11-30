---
url: /es/mod/ddgo/cookbook-1.md
---

# x ddgo - Tu herramienta inteligente de búsqueda DuckDuckGo en la línea de comandos

DuckDuckGo es apreciado por muchos usuarios por sus características centradas en la privacidad. El comando `x ddgo`, como parte del ecosistema `x-cmd`, lleva las capacidades de búsqueda de DuckDuckGo directamente a tu terminal y suma la comodidad y la inteligencia artificial propias de `x-cmd`, de modo que accedes a la información web de forma eficiente y precisa desde la línea de comandos.

Ya sea para consultar algo rápido, para investigar a fondo o para dejar que la IA te ayude a filtrar y entender los resultados, `x ddgo` puede ser un asistente muy competente.

## Búsqueda básica: información al instante

El uso más básico es directo: solo añade tus palabras clave después de `x ddgo`.

```sh
x ddgo bash
```

![ddgo.1_1](/es/image/mod/ddgo.1_1.webp)

Al ejecutarse, `x ddgo` se conecta a DuckDuckGo para buscar. Si tu terminal es un entorno interactivo, por defecto muestra los resultados en una interfaz de "aplicación" limpia e interactiva, que suele incluir títulos, resúmenes y enlaces. Si está en un entorno no interactivo (por ejemplo, con la salida encadenada por una tubería), por defecto los devuelve en formato YAML.

![ddgo.1_2](/es/image/mod/ddgo.1_2.webp)

::: tip
Esta interfaz interactiva por defecto resulta cómoda de usar. Puedes recorrer los resultados con facilidad y hacer acciones posteriores, como abrir enlaces o copiar contenido al portapapeles.
:::

## Control preciso del número de resultados: la opción `--top`

A veces no necesitas una enorme cantidad de resultados, solo los más relevantes. `x ddgo` ofrece la opción `--top`, que te permite indicar cuántos resultados quieres.

Por ejemplo, si quieres los 10 primeros resultados sobre "bash":

```sh
x ddgo --top 10 bash
```

![ddgo.1_3](/es/image/mod/ddgo.1_3.webp)

Esto te ayuda a centrarte más rápido en la información más relevante y ahorra tiempo de filtrado.

## Con IA: filtrado inteligente y lectura de resultados (`--ai`)

Uno de los puntos fuertes de `x ddgo` son sus capacidades de IA integradas. Con la opción `--ai` puedes meter a la IA en el flujo de procesamiento de los resultados, para que evalúe la relevancia de la información y genere resúmenes.

- Cuando usas `x ddgo --ai <tu consulta>`:
    1. `x ddgo` hace primero una búsqueda normal en DuckDuckGo.
    2. Después pasa los resultados obtenidos a un modelo de IA (como Gemini u OpenAI GPT).
    3. El modelo de IA analiza cada resultado, asigna una puntuación de relevancia (1-5, con 5 como la más alta) y genera un titular breve y un comentario que explican en qué se basa su valoración.
    4. Finalmente, esos resultados procesados y mejorados por la IA se te presentan en una aplicación de tabla interactiva, ordenados por defecto según la puntuación de la IA, para que veas de un vistazo cuáles considera más relevantes.

Prueba este comando para notar la diferencia que aporta la IA:

```sh
x ddgo --ai bash
```

![ddgo.1_4](/es/image/mod/ddgo.1_4.webp)

En esa tabla interactiva ves con claridad la valoración de la IA para cada resultado: la puntuación, el titular y el comentario generados por la IA, además del título, el resumen y el enlace originales del resultado. Es muy útil para filtrar rápidamente el contenido de calidad entre mucha información.

## Búsqueda avanzada y salida con formato: `dump` y las opciones de salida

El subcomando `dump` de `x ddgo` (que suele ser también el comportamiento por defecto) es el núcleo para ejecutar búsquedas y devolver los resultados. Combinado con sintaxis de búsqueda concretas y opciones de formato de salida, te permite cubrir necesidades de búsqueda más avanzadas.

Por ejemplo, si quieres buscar contenido sobre `jq` en el sitio web `x-cmd.com` y quieres los resultados en formato JSON:

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

![ddgo.1_5](/es/image/mod/ddgo.1_5.webp)

Aquí, `site:x-cmd.com` es la sintaxis de búsqueda estándar de DuckDuckGo para limitar el alcance de la búsqueda. La opción `--json` indica el formato de salida.

Además de `--json`, el comando `dump` admite varios formatos de salida para cubrir distintas necesidades:

::::ul
:::li `--yml`
Salida en formato YAML
:::

:::li `--csv`
Salida en formato CSV
:::

:::li `--raw`
Salida de los datos HTML/texto en bruto obtenidos de DuckDuckGo (tras el análisis inicial)
:::

:::li `--llm`
Salida en un formato apto para introducirlo directamente en un modelo de lenguaje grande (LLM) y seguir procesándolo
:::

:::li `--app` (por defecto cuando la salida va a una TTY)
Se muestra como una aplicación TUI interactiva
:::
::::

::: tip
También puedes usar la opción `--nocache` para asegurarte de obtener siempre los resultados más recientes desde la red en lugar de usar la caché local.
:::

## Resumen

`x ddgo` no es solo un cliente de línea de comandos de DuckDuckGo. Gracias a su integración profunda con `x-cmd`, y sobre todo a la incorporación de capacidades de IA, ofrece una experiencia de búsqueda en la terminal potente, inteligente y muy personalizable. Tanto para consultas del día a día como para una búsqueda exhaustiva de información, `x ddgo` merece la pena.
