---
url: /es/mod/env/boot.md
---
# x env boot

Inyectar las variables de entorno correspondientes en la aplicación pkg especificada. Por ejemplo, JAVA_HOME de java

## Ejemplos

Inyectar variables de entorno para java, como JAVA_HOME

```sh
x env boot java
```

## Uso

```sh
x env boot <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | aplicación pkg y su versión, formato: &lt;nombre del paquete&gt;=&lt;número de versión&gt; |
