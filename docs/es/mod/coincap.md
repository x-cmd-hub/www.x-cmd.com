---
url: /es/mod/coincap.md
---
# x coincap

CoinCap es una plataforma que ofrece precios en tiempo real de más de 1.000 criptomonedas.

Con la API de CoinCap, este módulo lleva las extensas fuentes de datos de CoinCap directamente a la terminal.

Ofrece una experiencia interactiva inmersiva (TUI) y capacidades flexibles de consulta de datos, con salida en JSON/CSV para facilitar el desarrollo de scripts y el análisis automatizado.


::: tip
Obtener la apikey de CoinCap: https://pro.coincap.io/dashboard
:::


## Ejemplos

Ejemplo: obtener datos de mercado cripto en tiempo real de CoinCap

```sh
x coincap
```

Ejemplo: ver datos en tiempo real en una app interactiva

```sh
x coincap --app
```

Ejemplo: emitir datos de mercado en formato JSON

```sh
x coincap --json
```

Ejemplo: emitir datos de mercado en formato CSV

```sh
x coincap --csv
```

Ejemplo: inicializar la configuración de la API de forma interactiva

```sh
x coincap init
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x coincap init](/es/mod/coincap/init.md) | Inicializar la configuración en modo interactivo |
| [x coincap --cfg](/es/mod/coincap/--cfg.md) | Gestionar elementos de configuración como apikey, etc. |
| [x coincap --cur](/es/mod/coincap/--cur.md) | Gestión de valores predeterminados de la sesión actual |
