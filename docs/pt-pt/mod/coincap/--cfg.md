---
url: /pt-pt/mod/coincap/--cfg.md
---
# x coincap --cfg

Gerir itens de configuração como apikey, etc.


::: info
- apikey: Configurar a chave de API do CoinCap
- proxy: Configurar o proxy de rede para pedidos à API
:::


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x coincap --cfg cat](#x-coincap-cfg-cat) | Apresentar os itens de configuração |
| [x coincap --cfg apikey=](#x-coincap-cfg-apikey) | apikey |
| [x coincap --cfg proxy=](#x-coincap-cfg-proxy) | definir proxy |
| [x coincap --cfg set](#x-coincap-cfg-set) | Definir a configuração do CoinCap |


### x coincap --cfg cat

Apresentar os itens de configuração


- **Utilização**:

```sh
x coincap --cfg cat
```

### x coincap --cfg apikey=

apikey


- **Utilização**:

```sh
x coincap --cfg apikey=
```

### x coincap --cfg proxy=

definir proxy


- **Utilização**:

```sh
x coincap --cfg proxy=
```

### x coincap --cfg set

Definir a configuração do CoinCap


- **Utilização**:

```sh
x coincap --cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x coincap --cfg set apikey=](#x-coincap-cfg-set-apikey) | apikey |
| [x coincap --cfg set proxy=](#x-coincap-cfg-set-proxy) | configuração de proxy |


### x coincap --cfg set apikey=

apikey


- **Utilização**:

```sh
x coincap --cfg set apikey=
```

### x coincap --cfg set proxy=

configuração de proxy


- **Utilização**:

```sh
x coincap --cfg set proxy=
```