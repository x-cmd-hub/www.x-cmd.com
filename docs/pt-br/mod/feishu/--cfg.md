---
url: /pt-br/mod/feishu/--cfg.md
---
# x feishu --cfg

Gerenciar a configuração do Feishu


::: info
Instruções para obter o URL do webhook do bot de grupo do Feishu: https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot#7a28964d
:::


## Exemplo

Configurar a URL do webhook para a inicialização padrão

```sh
x feishu --cfg webhook=<webhook_url>
```

## Uso

```sh
x feishu --cfg [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | `webhook=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x feishu --cfg set](#x-feishu-cfg-set) | Definir a configuração do Feishu |
| [x feishu --cfg get](#x-feishu-cfg-get) | Exibir a configuração do Feishu |


### x feishu --cfg set

Definir a configuração do Feishu


- **Uso**:

```sh
x feishu --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `webhook=` |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu --cfg set webhook=](#x-feishu-cfg-set-webhook) | URL do webhook |


### x feishu --cfg set webhook=

URL do webhook


- **Uso**:

```sh
x feishu --cfg set webhook=
```

### x feishu --cfg get

Exibir a configuração do Feishu


- **Uso**:

```sh
x feishu --cfg get [OPTIONS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Chave de configuração. Vazio exibe todas<br>`webhook` |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
