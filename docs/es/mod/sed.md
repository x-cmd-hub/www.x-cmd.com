---
url: /es/mod/sed.md
---
# x sed

sed (Stream Editor) es una potente herramienta de procesamiento de texto que admite el procesamiento de grandes cantidades de texto de forma secuencial. Es adecuada para operaciones como buscar, reemplazar, insertar y eliminar contenido de archivos.

Este módulo utiliza principalmente fzf para previsualizar interactivamente los cambios en el contenido del texto, permitiendo a los usuarios ver dinámicamente los efectos de los cambios de expresión y mostrar diferencias contextuales en el texto.

En la ventana de vista previa de fzf, puede usar la tecla `ctrl-s` para aprovechar diff y ver diferencias contextuales dentro del contenido del texto.

## Ejemplos

Ejemplo: Ver interactivamente los efectos de buscar y reemplazar texto con expresiones

```sh
x sed <test.txt
```

Ejemplo: Previsualizar cambios en el archivo test.txt usando fzf

```sh
x sed --fzfapp test.txt
```

Ejemplo: Reemplazar 'world' con 'universe'

```sh
echo "hello world" | x sed 's/world/universe/'
```

Ejemplo: Reemplazar globalmente todos los 'foo' por 'bar' en el archivo

```sh
x sed 's/foo/bar/g' file.txt
```

Ejemplo: Imprimir las líneas 2 a 5 del archivo

```sh
x sed -n '2,5p' file.txt
```

Ejemplo: Eliminar las líneas que contienen pattern

```sh
x sed '/pattern/d' file.txt
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x sed --fzfapp](/es/mod/sed/--fzfapp.md) | Usar fzf para proporcionar una aplicación interactiva para sed |
| [x sed --cmd](/es/mod/sed/--cmd.md) | Ejecutar directamente el comando sed |
