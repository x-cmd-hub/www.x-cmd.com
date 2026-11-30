---
url: /es/mod/jina.md
---
# x jina

CLI para jina.ai, que ofrece funciones para obtener el contenido de sitios web, generar datos vectoriales, etc.


::: tip
- Obtener la clave de API de jina: https://jina.ai/embeddings/#apiform
- En el entorno interactivo usa `x jina init` para inicializar la configuración. La configuración se guardará localmente.
- Ejecuta el comando `x jina --cfg apikey=<apikey>` para añadir la clave de API.
:::


## Ejemplos

Recuperar el contenido del sitio web x-cmd, devuelto en formato Markdown; forma abreviada de 'x jina reader https://x-cmd.com'

```sh
x jina https://x-cmd.com
```

Recuperar el contenido del sitio web x-cmd, devuelto en formato HTML

```sh
x jina reader --html https://x-cmd.com
```

Listar todos los modelos de embedding

```sh
x jina embed model ls
```

Generar datos vectoriales para la cadena 'how are you'

```sh
x jina embed generate how are you
```

Generar datos vectoriales para la cadena 'license file'

```sh
x jina embed generate --file ./license
```

Generar datos vectoriales para la cadena "how are you" mediante streaming

```sh
echo how are you | x jina embed generate -
```

Dividir el archivo LICENSE usando el delimitador '\n' y encontrar las tres oraciones con mayor similitud respecto a la representación vectorial de 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Descubrir qué archivo, entre el archivo a y el archivo b, tiene la mayor similitud con el contenido de 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

Listar todos los modelos de reranker

```sh
x jina reranker model ls
```
## Introducción



Sobre la base de la interfaz de la empresa jina.ai, el módulo Jina ofrece principalmente las siguientes funcionalidades:


- Web Reader
- Text Embedding
- Information rerank



## Características clave

Gracias a la funcionalidad Reader del módulo Jina, damos a los grandes modelos de IA la capacidad de obtener contenido web de forma cómoda y en tiempo real.

Tanto si se trata de modelos locales como llmf y ollama, como de modelos en la nube como ChatGPT, Kimi y Gemini, todos pueden obtener el contenido de un sitio web y procesarlo en tiempo real.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x jina init](/es/mod/jina/init.md) | Inicializar la configuración en modo interactivo |
| [x jina --cfg](/es/mod/jina/--cfg.md) | Gestionar elementos de configuración como apikey, etc. |
| [x jina embedding](/es/mod/jina/embedding.md) | Representar el significado del texto mediante vectores |
| [x jina reranker](/es/mod/jina/reranker.md) | Generar datos de reranker |
| [x jina reader](/es/mod/jina/reader.md) | Obtener datos del sitio web |
| [x jina search](/es/mod/jina/search.md) | Buscar la consulta en la web y devolver los cinco mejores resultados |
