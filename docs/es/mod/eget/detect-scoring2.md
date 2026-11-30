---
url: /es/mod/eget/detect-scoring2.md
---
# x eget detect-scoring2

Ejecutar BISCORING (puntuación bidireccional entre plataformas): solo cuenta los assets diseñados para la plataforma objetivo y rechaza los fallbacks con conflicto duro


::: tip Misma forma que `detect-test` pero usa BISCORING: cada asset se puntúa frente a las 6 plataformas; un candidato de la plataforma objetivo solo cuenta si su puntuación en esa plataforma es igual a su máximo multiplataforma (el asset fue DISEÑADO para esa plataforma).
Para casos donde el upstream no publicó un binario (p. ej. h5i en darwin/amd64), la puntuación de una sola plataforma muestra un fallback con conflicto duro y puntuación 5; scoring2 falla correctamente, dejando ver la carencia del upstream.

El algoritmo por defecto de `x eget download` / `resolve` sigue siendo scoring; establece `___X_CMD_EGET_DETECT_MODE=scoring2` para cambiarlo.
:::


## Ejemplos

Ver el resultado de BISCORING para h5i (debería fallar en Intel Mac)

```sh
x eget detect-scoring2 h5i-dev/h5i
```

BISCORING en darwin/arm64 (debería elegir aarch64-apple-darwin)

```sh
x eget detect-scoring2 -s darwin/arm64 h5i-dev/h5i
```

## Uso

```sh
x eget detect-scoring2 [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-s`, `--system` |  | Plataforma de destino (por defecto, el sistema actual) |
| `-t`, `--tag` |  | Especificar la etiqueta de versión del release |
