---
url: /es/mod/se.md
---
# x se

Buscar y navegar por Stack Exchange

## Ejemplos

Ejemplo: Buscar preguntas sobre 'how to use jq'

```sh
x se search "how to use jq"
```

Ejemplo: Buscar preguntas de bash en Ask Ubuntu

```sh
x se :au "bash loop"
```

Ejemplo: Buscar python json en Stack Overflow

```sh
x se :so "python json"
```

Ejemplo: Obtener respuesta de la pregunta con ID 75261408

```sh
x se question 75261408
```

Ejemplo: Ver interactivamente las respuestas de la pregunta

```sh
x se question --app 75261408
```

Ejemplo: Obtener todas las respuestas de la pregunta

```sh
x se question --showall 75261408
```

Ejemplo: Obtener la respuesta por ID

```sh
x se answer 75261409
```

Ejemplo: Listar todos los sitios soportados

```sh
x se site ls
```

Ejemplo: Ver el dominio del sitio stackoverflow

```sh
x se site domain stackoverflow
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x se search](/es/mod/se/search.md) | Buscar las preguntas que cumplen ciertos criterios |
| [x se question](/es/mod/se/question.md) | Obtener la respuesta de la pregunta |
| [x se answer](/es/mod/se/answer.md) | Obtener la respuesta indicada |
| [x se site](/es/mod/se/site.md) | Ver la lista de sitios |
| [x se ddgo](/es/mod/se/ddgo.md) | Buscar información relevante en el sitio Stack Exchange con DuckDuckGo |
