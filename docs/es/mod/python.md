---
url: /es/mod/python.md
---
# x python

Comando python mejorado


::: info Extiende las opciones de 'python'.
Consulte el sitio web https://docs.python.org/ para obtener más información.

Consulte `x python --help` para obtener más información.
:::

## Introducción



El módulo Python se dedica a mejorar la experiencia de los usuarios de Python en la línea de comandos.



## Buscamos consistencia



Nos esfuerzo por mantener la coherencia con el comando Python. Sin embargo, las mejoras pueden provocar diferencias, por ejemplo:


1. `x python me:hi.py`: el módulo Python intentará descargar el archivo del hub al directorio local antes de ejecutarlo.
2. Debido a la mejora del punto 1, si quieres ejecutar el archivo `me:hi.py` de la carpeta actual, solo puedes hacerlo anteponiendo `./`: `x python ./me:hi.py`.
3. Consideramos extremadamente raro que los nombres de directorio contengan ":" y por eso lo diseñamos así.



## Añadir funcionalidad de GPT



Si quieres saber cómo lograr una determinada función con el comando Python, puedes usar "co" (copilot, abreviado como `,`). Por ejemplo, `x python , Cómo levantar un servidor HTTP que sirva todo el contenido que hay en $HOME` devuelve `python -m http.server --directory "$HOME"`.



Si necesitas consultar el código correspondiente, puedes usar "coco" (code copilot, abreviado como `,,`):


1. `x python ,, Pon los nombres de archivo del directorio $HOME en un dict`.
2. Usamos el intérprete local de Python para hacer lint y comprobar que la sintaxis sea correcta. Si hay algún problema, los usuarios pueden empaquetar el problema y el código para devolverlos a GPT y volver a preguntar.

## Uso

```sh
x python <#1> <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Script de python |
| `#n` | Extiende los subcomandos u opciones de `python` |
