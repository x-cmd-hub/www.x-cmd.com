---
url: /pt-pt/mod/shodan/alert.md
---
# x shodan alert

Gestão de alertas

## Exemplos

Interface interativa para visualizar os detalhes de um alerta de rede

```sh
x shodan alert ls
```

Tabela de terminal para visualizar os detalhes de um alerta de rede

```sh
x shodan alert ll
```

Eliminar alerta com base no ID do alerta

```sh
x shodan alert rm <alert ID>
```

Alterar o endereço IP associado ao alerta para 1.1.1.1

```sh
x shodan alert edit <alert ID> 1.1.1.1
```

Obter os detalhes de um alerta de rede

```sh
x shodan alert info <alert ID>
```

Criar um alerta Shodan chamado "google" para o host de destino 8.8.8.8. O alerta expirará após 300 segundos

```sh
x shodan alert create google 8.8.8.8 --expire 300
```

Ver os nomes dos acionadores disponíveis, regras de correspondência e descrições

```sh
x shodan alert trigger ls
```

Apresentar dados com tabela de terminal

```sh
x shodan alert trigger ll
```

Adicionar o acionador especificado ao &lt;Alert ID&gt; indicado. Este acionador monitorizará a porta 22 do host de destino 8.8.8.8.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Disparar um alerta quando &lt;trigger name&gt; for detetado

```sh
x shodan alert trigger enable <Alert ID> <trigger name>
```

Remover da whitelist; voltar a receber notificações para o acionador especificado

```sh
x shodan alert trigger rm <Alert ID> <trigger name>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shodan alert ls](#x-shodan-alert-ls) | Interface interativa para visualizar os detalhes de um alerta de rede |
| [x shodan alert ll](#x-shodan-alert-ll) | Tabela de terminal para visualizar os detalhes de um alerta de rede |
| [x shodan alert info](#x-shodan-alert-info) | Obter os detalhes de um alerta de rede |
| [x shodan alert create](#x-shodan-alert-create) | Criar um alerta para monitorizar um intervalo de rede |
| [x shodan alert rm](#x-shodan-alert-rm) | Eliminar um alerta |
| [x shodan alert edit](#x-shodan-alert-edit) | Editar as redes monitorizadas num alerta |
| [x shodan alert trigger](#x-shodan-alert-trigger) | Gestão de acionadores |


### x shodan alert ls

Interface interativa para visualizar os detalhes de um alerta de rede


- **Utilização**:

```sh
x shodan alert ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Saída de dados JSON em bruto |
| `--csv` | Saída de dados CSV em bruto |
| `--app` | Apresentar dados com interface interativa |


### x shodan alert ll

Tabela de terminal para visualizar os detalhes de um alerta de rede


- **Utilização**:

```sh
x shodan alert ll
```

### x shodan alert info

Obter os detalhes de um alerta de rede


- **Utilização**:

```sh
x shodan alert info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Um ID de alerta |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Saída de dados JSON em bruto |
| `--csv` | Saída de dados CSV em bruto |
| `--app` | Apresentar dados com tabela de terminal |


### x shodan alert create

Criar um alerta para monitorizar um intervalo de rede


- **Utilização**:

```sh
x shodan alert create [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do alerta |
| `#2` | Endereço IP |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--expire` | Número de segundos em que o alerta deve permanecer ativo |
| `--json` | Saída de dados JSON em bruto |
| `--app` | Apresentar dados em formato YAML |


### x shodan alert rm

Eliminar um alerta


- **Utilização**:

```sh
x shodan alert rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Um ID de alerta |


### x shodan alert edit

Editar as redes monitorizadas num alerta


- **Utilização**:

```sh
x shodan alert edit|ed [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Um ID de alerta |
| `#2` | Endereço IP |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Saída de dados JSON em bruto |
| `--app` | Ignorar o serviço especificado quando ele corresponder ao acionador. |


### x shodan alert trigger

Gestão de acionadores


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x shodan alert trigger add](#x-shodan-alert-trigger-add) | Adicionar à whitelist; ignorar o serviço especificado quando ele corresponder ao acionador. |
| [x shodan alert trigger rm](#x-shodan-alert-trigger-rm) | Remover da whitelist; voltar a receber notificações para o acionador especificado |
| [x shodan alert trigger enable](#x-shodan-alert-trigger-enable) | Ativar um acionador; receber notificações quando o acionador especificado for atingido |
| [x shodan alert trigger disable](#x-shodan-alert-trigger-disable) | Desativar um acionador; parar de receber notificações para o acionador especificado |
| [x shodan alert trigger ls](#x-shodan-alert-trigger-ls) | Obter uma lista de acionadores disponíveis |
| [x shodan alert trigger ll](#x-shodan-alert-trigger-ll) | Apresentar dados com tabela de terminal |


### x shodan alert trigger add

Adicionar à whitelist; ignorar o serviço especificado quando ele corresponder ao acionador.


- **Utilização**:

```sh
x shodan alert trigger add <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Um ID de alerta |
| `#2` | Nome do acionador |
| `#3` | Serviço especificado no formato "ip:porta" (ex. "1.1.1.1:80") |


### x shodan alert trigger rm

Remover da whitelist; voltar a receber notificações para o acionador especificado


- **Utilização**:

```sh
x shodan alert trigger rm <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Um ID de alerta |
| `#2` | Nome do acionador |


### x shodan alert trigger enable

Ativar um acionador; receber notificações quando o acionador especificado for atingido


- **Utilização**:

```sh
x shodan alert trigger enable <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Um ID de alerta |
| `#2` | Nome do acionador |


### x shodan alert trigger disable

Desativar um acionador; parar de receber notificações para o acionador especificado


- **Utilização**:

```sh
x shodan alert trigger disable <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Um ID de alerta |
| `#2` | Nome do acionador |


### x shodan alert trigger ls

Obter uma lista de acionadores disponíveis


- **Utilização**:

```sh
x shodan alert trigger ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Saída de dados JSON em bruto |
| `--csv` | Saída de dados CSV em bruto |
| `--app` | Apresentar dados com interface interativa |


### x shodan alert trigger ll

Apresentar dados com tabela de terminal


- **Utilização**:

```sh
x shodan alert trigger ll
```