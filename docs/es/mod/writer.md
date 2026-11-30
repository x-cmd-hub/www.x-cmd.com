---
url: /es/mod/writer.md
---
# x writer

Usar modelos de IA para procesar texto

## Ejemplos

Traducir al chino usando IA

```sh
echo hello world | @zh
```

Traducir al chino usando IA

```sh
@zh hello world
```

Traducir al español usando IA

```sh
x writer tran -f ./txt  -c  "Translate to spanish"
```

Generar un resumen del texto en chino

```sh
cat ./txt | @zh abs
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x writer init](/es/mod/writer/init.md) | Inicializar la configuración del proxy en modo interactivo |
| [x writer --cfg](/es/mod/writer/--cfg.md) | Gestión de la configuración del modelo de IA y el comportamiento predeterminado |
| [x writer abs](/es/mod/writer/abs.md) | Redactar resúmenes del texto |
| [x writer refine](/es/mod/writer/refine.md) | Refinar el texto |
| [x writer expand](/es/mod/writer/expand.md) | Expandir el texto |
| [x writer tran](/es/mod/writer/tran.md) | Traducir el texto |
| [x writer explain](/es/mod/writer/explain.md) | Explicar el texto |
| [x writer polish](/es/mod/writer/polish.md) | Pulir el texto para que las frases sean más elegantes y agradables |
