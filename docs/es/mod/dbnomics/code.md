---
url: /es/mod/dbnomics/code.md
---
# x dbnomics code

Ver tablas de referencia de códigos para crear alias dinámicos. Detalles: x dbnomics code --help

## Ejemplos

Códigos de país (de 2 letras a 3 letras del FMI WEO, para alias imf.&lt;cc&gt;.*)

```sh
x dbnomics code region2
```

Sufijos de indicadores del FMI WEO (para alias imf.*.&lt;suffix&gt;)

```sh
x dbnomics code weoseries
```

Códigos de moneda (ISO 4217 a par BIS, para alias bis.&lt;currency&gt;)

```sh
x dbnomics code currency
```

Códigos de país de los tipos de bancos centrales (para alias bis.rate.&lt;cc&gt;)

```sh
x dbnomics code cbpol
```

Códigos de grupos económicos (para alias imf.&lt;group&gt;.*, p. ej. eu, g7, asean)

```sh
x dbnomics code weoagg
```

## Uso

```sh
x dbnomics code <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la tabla de códigos (region2, weoseries, currency, cbpol, weoagg)<br>`region2` &#124; `weoseries` &#124; `currency` &#124; `cbpol` &#124; `weoagg` |
