---
url: /es/mod/coincap/--cfg.md
---
# x coincap --cfg

Gestionar elementos de configuración como apikey, etc.


::: info
- apikey: Configurar la clave de API de CoinCap
- proxy: Configurar el proxy de red para las solicitudes a la API
:::


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x coincap --cfg cat](#x-coincap-cfg-cat) | Mostrar los elementos de configuración |
| [x coincap --cfg apikey=](#x-coincap-cfg-apikey) | apikey |
| [x coincap --cfg proxy=](#x-coincap-cfg-proxy) | configurar proxy |
| [x coincap --cfg set](#x-coincap-cfg-set) | Configurar CoinCap |


### x coincap --cfg cat

Mostrar los elementos de configuración


- **Uso**:

```sh
x coincap --cfg cat
```

### x coincap --cfg apikey=

apikey


- **Uso**:

```sh
x coincap --cfg apikey=
```

### x coincap --cfg proxy=

configurar proxy


- **Uso**:

```sh
x coincap --cfg proxy=
```

### x coincap --cfg set

Configurar CoinCap


- **Uso**:

```sh
x coincap --cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x coincap --cfg set apikey=](#x-coincap-cfg-set-apikey) | apikey |
| [x coincap --cfg set proxy=](#x-coincap-cfg-set-proxy) | configuración de proxy |


### x coincap --cfg set apikey=

apikey


- **Uso**:

```sh
x coincap --cfg set apikey=
```

### x coincap --cfg set proxy=

configuración de proxy


- **Uso**:

```sh
x coincap --cfg set proxy=
```