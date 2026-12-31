---
url: /pt-br/mod/coincap/--cfg.md
---
# x coincap --cfg

Gerenciar itens de configuração como apikey, etc.


::: info
- apikey: Configurar a chave de API do CoinCap
- proxy: Configurar o proxy de rede para requisições à API
:::


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x coincap --cfg cat](#x-coincap-cfg-cat) | Exibir os itens de configuração |
| [x coincap --cfg apikey=](#x-coincap-cfg-apikey) | apikey |
| [x coincap --cfg proxy=](#x-coincap-cfg-proxy) | definir proxy |
| [x coincap --cfg set](#x-coincap-cfg-set) | Definir a configuração do CoinCap |


### x coincap --cfg cat

Exibir os itens de configuração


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

definir proxy


- **Uso**:

```sh
x coincap --cfg proxy=
```

### x coincap --cfg set

Definir a configuração do CoinCap


- **Uso**:

```sh
x coincap --cfg set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x coincap --cfg set apikey=](#x-coincap-cfg-set-apikey) | apikey |
| [x coincap --cfg set proxy=](#x-coincap-cfg-set-proxy) | configuração de proxy |


### x coincap --cfg set apikey=

apikey


- **Uso**:

```sh
x coincap --cfg set apikey=
```

### x coincap --cfg set proxy=

configuração de proxy


- **Uso**:

```sh
x coincap --cfg set proxy=
```