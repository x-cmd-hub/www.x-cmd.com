---
url: /pt-pt/mod/mac/fw.md
---
# x mac fw

Gerir a firewall

## Exemplos

Apresentar informações da firewall

```sh
x mac fw info
```

Ativar a firewall

```sh
x mac fw enable
```

Adicionar a aplicação Raycast às regras da firewall

```sh
x mac fw app add /Applications/Raycast.app
```

Ativar o modo furtivo para impedir que o host responda a ping e a determinadas análises

```sh
x mac fw stealth enable
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac fw info](#x-mac-fw-info) | Apresentar informações da firewall |
| [x mac fw enable](#x-mac-fw-enable) | Ativar a firewall |
| [x mac fw disable](#x-mac-fw-disable) | Desativar a firewall |
| [x mac fw blockall](#x-mac-fw-blockall) | Controlar o modo "Block All Connections" da firewall |
| [x mac fw app](#x-mac-fw-app) | Gerir aplicações nas regras da firewall |
| [x mac fw logging](#x-mac-fw-logging) | Gestão do registo da firewall |
| [x mac fw stealth](#x-mac-fw-stealth) | Gerir o modo furtivo da firewall |


### x mac fw info

Apresentar informações da firewall


- **Utilização**:

```sh
x mac fw info
```

### x mac fw enable

Ativar a firewall


- **Utilização**:

```sh
x mac fw enable
```

### x mac fw disable

Desativar a firewall


- **Utilização**:

```sh
x mac fw disable
```

### x mac fw blockall

Controlar o modo "Block All Connections" da firewall


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mac fw blockall enable](#x-mac-fw-blockall-enable) | Ativar o modo "Block All Incoming Connections" para rejeitar todas as ligações de entrada |
| [x mac fw blockall disable](#x-mac-fw-blockall-disable) | Desativar o modo "Block All Incoming Connections" para permitir as ligações autorizadas |
| [x mac fw blockall status](#x-mac-fw-blockall-status) | Verificar o estado atual do modo "Block All Incoming Connections" |


### x mac fw blockall enable

Ativar o modo "Block All Incoming Connections" para rejeitar todas as ligações de entrada


- **Utilização**:

```sh
x mac fw blockall enable
```

### x mac fw blockall disable

Desativar o modo "Block All Incoming Connections" para permitir as ligações autorizadas


- **Utilização**:

```sh
x mac fw blockall disable
```

### x mac fw blockall status

Verificar o estado atual do modo "Block All Incoming Connections"


- **Utilização**:

```sh
x mac fw blockall status
```

### x mac fw app

Gerir aplicações nas regras da firewall


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mac fw app ls](#x-mac-fw-app-ls) | Listar as aplicações geridas pela firewall |
| [x mac fw app add](#x-mac-fw-app-add) | Adicionar uma aplicação às regras da firewall |
| [x mac fw app rm](#x-mac-fw-app-rm) | Remover uma aplicação especificada das regras da firewall |


### x mac fw app ls

Listar as aplicações geridas pela firewall


- **Utilização**:

```sh
x mac fw app ls
```

### x mac fw app add

Adicionar uma aplicação às regras da firewall


- **Utilização**:

```sh
x mac fw app add <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da aplicação |


### x mac fw app rm

Remover uma aplicação especificada das regras da firewall


- **Utilização**:

```sh
x mac fw app rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da aplicação |


### x mac fw logging

Gestão do registo da firewall


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mac fw logging status](#x-mac-fw-logging-status) | Apresentar o estado atual e as opções de registo |
| [x mac fw logging enable](#x-mac-fw-logging-enable) | Ativar o registo |
| [x mac fw logging disable](#x-mac-fw-logging-disable) | Desativar o registo |
| [x mac fw logging opt](#x-mac-fw-logging-opt) | Opções para modificar os registos de log |


### x mac fw logging status

Apresentar o estado atual e as opções de registo


- **Utilização**:

```sh
x mac fw logging status
```

### x mac fw logging enable

Ativar o registo


- **Utilização**:

```sh
x mac fw logging enable
```

### x mac fw logging disable

Desativar o registo


- **Utilização**:

```sh
x mac fw logging disable
```

### x mac fw logging opt

Opções para modificar os registos de log


- **Utilização**:

```sh
x mac fw logging opt <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Opções de registo da firewall<br>`throttled` &#124; `brief` &#124; `detail` |


### x mac fw stealth

Gerir o modo furtivo da firewall


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mac fw stealth status](#x-mac-fw-stealth-status) | Verificar o estado atual do modo furtivo |
| [x mac fw stealth enable](#x-mac-fw-stealth-enable) | Ativar o modo furtivo para impedir que o host responda a ping e a determinadas análises |
| [x mac fw stealth disable](#x-mac-fw-stealth-disable) | Desativar o modo furtivo |


### x mac fw stealth status

Verificar o estado atual do modo furtivo


- **Utilização**:

```sh
x mac fw stealth status
```

### x mac fw stealth enable

Ativar o modo furtivo para impedir que o host responda a ping e a determinadas análises


- **Utilização**:

```sh
x mac fw stealth enable
```

### x mac fw stealth disable

Desativar o modo furtivo


- **Utilização**:

```sh
x mac fw stealth disable
```