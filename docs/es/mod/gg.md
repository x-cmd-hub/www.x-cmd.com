---
url: /es/mod/gg.md
---
# x gg

Busca en la web usando Google Gemini AI. Combina la Búsqueda de Google con respuestas generadas por IA.

Admite varios formatos de salida (markdown, texto sin formato), citas de fuentes y selección de modelo.

Los resultados se almacenan en caché durante 1 hora de forma predeterminada.


::: tip Modos de salida:
--md: Formato Markdown (predeterminado en TTY)

--raw: Texto sin formato

--source: Incluir URLs de origen (predeterminado: modo concurrente)

--source-detail: Incluir origen con vista previa del contenido

--source-raw: Incluir solo URLs de origen

--no-source: Sin URLs de origen



Modelos: gemini-2.5-pro, gemini-2.5-flash, gemini-2.0-flash

Proveedores: gemini (predeterminado), hub
:::


## Ejemplos

Ejemplo: buscar una introducción a x-cmd

```sh
x gg "What is x-cmd?"
```

Ejemplo: buscar sin URL de origen

```sh
x gg --no-source "Who won the euro 2024?"
```

Ejemplo: obtener una respuesta con formato markdown

```sh
x gg --md "Explain quantum computing"
```

Ejemplo: obtener salida de texto sin formato

```sh
x gg --raw "Current bitcoin price"
```

Ejemplo: buscar con URL de origen

```sh
x gg --source "Latest AI news"
```

Ejemplo: buscar con contenido de origen detallado

```sh
x gg --source-detail "Python tutorial"
```

Ejemplo: usar un modelo específico para preguntas complejas

```sh
x gg --model gemini-2.5-pro "Complex math problem"
```

Ejemplo: usar el modelo flash para una respuesta más rápida

```sh
x gg --model gemini-2.5-flash "Quick answer"
```

Ejemplo: establecer el tiempo de caché en 5 minutos

```sh
x gg --cache-time 5m "Weather today"
```

Ejemplo: establecer el tiempo de caché en 1 día para contenido estable

```sh
x gg --cache-time 1d "Historical facts"
```

Ejemplo: usar el proveedor hub para la búsqueda empresarial

```sh
x gg --provider hub "Enterprise search"
```

Ejemplo: pasar texto a gg mediante una tubería para obtener una explicación

```sh
echo "Explain this code" | x gg --md
```

## Uso

```sh
x gg <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Consulta de búsqueda o contenido solicitado |
