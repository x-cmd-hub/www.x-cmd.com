---
url: /pt-pt/mod/feishu/--cfg.md
---
# x feishu --cfg

Gerir a configuração do Feishu


::: info
Instruções para obter o URL do webhook do bot de grupo do Feishu: https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot#7a28964d
:::


## Exemplos

Configurar o URL do webhook para a inicialização predefinida

```sh
x feishu --cfg webhook=<webhook_url>
```

## Utilização

```sh
x feishu --cfg [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | `webhook=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x feishu --cfg set](#x-feishu-cfg-set) | Definir a configuração do Feishu |
| [x feishu --cfg get](#x-feishu-cfg-get) | Apresentar a configuração do Feishu |


### x feishu --cfg set

Definir a configuração do Feishu


- **Utilização**:

```sh
x feishu --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | `webhook=` |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu --cfg set webhook=](#x-feishu-cfg-set-webhook) | URL do webhook |


### x feishu --cfg set webhook=

URL do webhook


- **Utilização**:

```sh
x feishu --cfg set webhook=
```

### x feishu --cfg get

Apresentar a configuração do Feishu


- **Utilização**:

```sh
x feishu --cfg get [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Chave de configuração. Vazio mostra todas<br>`webhook` |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
