---
url: /es/start/integrity-guarantee.md
---

# Usamos `hashsum` para garantizar la integridad del código de versión

```sh
{
    x sha512 "$___X_CMD_ROOT_CODE/X"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/mod"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/adv"
} | x sha512
```

Este valor define la suma de verificación de la versión actual. Puedes compararlo con el archivo `version_sum` del directorio `$___X_CMD_ROOT_METADATA`. Si no coincide, significa que el código de la versión actual ha sido manipulado.

También puedes comprobar directamente la integridad de la versión actual con `x version verify`.
