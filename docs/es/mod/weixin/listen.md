---
url: /es/mod/weixin/listen.md
---
# x weixin listen

Sondeo largo de mensajes de WeChat

## Ejemplos

Comenzar a escuchar mensajes

```sh
x weixin listen poll
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x weixin listen poll](#x-weixin-listen-poll) | Sondeo largo de mensajes nuevos |


### x weixin listen poll

Sondeo largo de mensajes nuevos


- **Uso**:

```sh
x weixin listen poll [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tiempo de espera de sondeo en milisegundos |
