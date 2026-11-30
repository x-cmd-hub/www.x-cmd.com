---
url: /es/mod/kev/cookbook-1.md
---

# x kev - Herramienta de consulta de vulnerabilidades explotadas conocidas (KEV)

## Introducción

El módulo `x kev` es una herramienta de línea de comandos para consultar el catálogo de vulnerabilidades explotadas conocidas (Known Exploited Vulnerabilities, KEV). Ofrece dos funciones principales: listar todas las vulnerabilidades KEV y listar las N vulnerabilidades KEV más relevantes.

## Uso

El módulo `x kev` admite los siguientes subcomandos:

### Comando `ls`

Lista todas las vulnerabilidades del catálogo KEV.

```bash
x kev ls
```

Este comando imprime toda la información de las vulnerabilidades del catálogo KEV.

### Comando `top`

Lista las N vulnerabilidades más relevantes del catálogo KEV.

```bash
x kev top <number>
```

`<number>` es el número de vulnerabilidades a listar. Por ejemplo, para listar las 100 vulnerabilidades más relevantes:

```bash
x kev top 100
```

Este comando imprime la información de las N vulnerabilidades más relevantes del catálogo KEV.

## Ejemplos de uso

Estos son algunos ejemplos de uso del módulo `x kev`:

::::ul
:::li Listar todas las vulnerabilidades KEV
```bash
x kev ls
```
Este comando lista todas las vulnerabilidades del catálogo KEV.
:::

:::li Listar las 100 vulnerabilidades KEV más relevantes
```bash
x kev top 100
```
Este comando lista las 100 vulnerabilidades con mayor impacto del catálogo KEV.
:::
::::

::: tip
El catálogo KEV proviene de CISA (Cybersecurity and Infrastructure Security Agency) e incluye información sobre vulnerabilidades cuya explotación en el mundo real ha sido confirmada.
:::

## Más información

Visita nuestra página [https://x-cmd.com](https://x-cmd.com) para saber más.
