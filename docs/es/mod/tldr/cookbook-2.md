---
url: /es/mod/tldr/cookbook-2.md
---

# TLDR en la era de la IA

Ahora mismo hay un montón de soluciones para consultar y generar comandos usando grandes modelos de lenguaje (LLM).

Por ejemplo, el [módulo co `alias ,=co`](/es/mod/co.md) o [`@gemini`](/es/mod/gemini.md) que ofrece x-cmd pueden generar comandos inteligentes:

```bash
, crea un repositorio de gitlab
```

```bash
@gemini crea un repositorio de gitlab
```

## Evita las alucinaciones del LLM: combínalo con TLDR para mayor fiabilidad

Para algunos comandos poco habituales o complejos, los LLM pueden generar comandos incorrectos o "alucinados". En esos casos puedes aportar el contenido autoritativo de TLDR como conocimiento adicional para el LLM, lo que mejora la precisión de los resultados generados.

```bash
x tldr gh-issue | @gemini -p "crea todos los issues etiquetados como beginner"
```

## Como base de conocimiento: filtra y entiende comandos relacionados en segundos

TLDR es también una excelente base de conocimiento sobre comandos. Puedes usar la búsqueda difusa para filtrar y entender rápidamente los comandos relacionados:

```bash
x tldr fz
```

## Mejora la búsqueda difusa con motores de búsqueda

También puedes combinarlo con motores de búsqueda para mejorar aún más la experiencia de la búsqueda difusa:

```bash
x tldr bing
```
