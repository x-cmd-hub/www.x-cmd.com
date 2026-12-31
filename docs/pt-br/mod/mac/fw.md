---
url: /pt-br/mod/mac/fw.md
---
# x mac fw

Gerenciar o firewall

## Exemplo

Exibir informações do firewall

```sh
x mac fw info
```

Ativar o firewall

```sh
x mac fw enable
```

Adicionar o aplicativo Raycast às regras do firewall

```sh
x mac fw app add /Applications/Raycast.app
```

Ativar o modo furtivo para impedir que o host responda a ping e a determinadas varreduras

```sh
x mac fw stealth enable
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac fw info](#x-mac-fw-info) | Exibir informações do firewall |
| [x mac fw enable](#x-mac-fw-enable) | Ativar o firewall |
| [x mac fw disable](#x-mac-fw-disable) | Desativar o firewall |
| [x mac fw blockall](#x-mac-fw-blockall) | Controlar o modo "Block All Connections" do firewall |
| [x mac fw app](#x-mac-fw-app) | Gerenciar aplicativos nas regras do firewall |
| [x mac fw logging](#x-mac-fw-logging) | Gerenciamento do registro do firewall |
| [x mac fw stealth](#x-mac-fw-stealth) | Gerenciar o modo furtivo do firewall |


### x mac fw info

Exibir informações do firewall


- **Uso**:

```sh
x mac fw info
```

### x mac fw enable

Ativar o firewall


- **Uso**:

```sh
x mac fw enable
```

### x mac fw disable

Desativar o firewall


- **Uso**:

```sh
x mac fw disable
```

### x mac fw blockall

Controlar o modo "Block All Connections" do firewall


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x mac fw blockall enable](#x-mac-fw-blockall-enable) | Ativar o modo "Block All Incoming Connections" para rejeitar todas as conexões de entrada |
| [x mac fw blockall disable](#x-mac-fw-blockall-disable) | Desativar o modo "Block All Incoming Connections" para permitir as conexões permitidas |
| [x mac fw blockall status](#x-mac-fw-blockall-status) | Verificar o status atual do modo "Block All Incoming Connections" |


### x mac fw blockall enable

Ativar o modo "Block All Incoming Connections" para rejeitar todas as conexões de entrada


- **Uso**:

```sh
x mac fw blockall enable
```

### x mac fw blockall disable

Desativar o modo "Block All Incoming Connections" para permitir as conexões permitidas


- **Uso**:

```sh
x mac fw blockall disable
```

### x mac fw blockall status

Verificar o status atual do modo "Block All Incoming Connections"


- **Uso**:

```sh
x mac fw blockall status
```

### x mac fw app

Gerenciar aplicativos nas regras do firewall


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x mac fw app ls](#x-mac-fw-app-ls) | Listar os aplicativos gerenciados pelo firewall |
| [x mac fw app add](#x-mac-fw-app-add) | Adicionar um aplicativo às regras do firewall |
| [x mac fw app rm](#x-mac-fw-app-rm) | Remover um aplicativo especificado das regras do firewall |


### x mac fw app ls

Listar os aplicativos gerenciados pelo firewall


- **Uso**:

```sh
x mac fw app ls
```

### x mac fw app add

Adicionar um aplicativo às regras do firewall


- **Uso**:

```sh
x mac fw app add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do aplicativo |


### x mac fw app rm

Remover um aplicativo especificado das regras do firewall


- **Uso**:

```sh
x mac fw app rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do aplicativo |


### x mac fw logging

Gerenciamento do registro do firewall


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x mac fw logging status](#x-mac-fw-logging-status) | Exibir o status atual e as opções de registro |
| [x mac fw logging enable](#x-mac-fw-logging-enable) | Ativar o registro |
| [x mac fw logging disable](#x-mac-fw-logging-disable) | Desativar o registro |
| [x mac fw logging opt](#x-mac-fw-logging-opt) | Opções para modificar os registros de log |


### x mac fw logging status

Exibir o status atual e as opções de registro


- **Uso**:

```sh
x mac fw logging status
```

### x mac fw logging enable

Ativar o registro


- **Uso**:

```sh
x mac fw logging enable
```

### x mac fw logging disable

Desativar o registro


- **Uso**:

```sh
x mac fw logging disable
```

### x mac fw logging opt

Opções para modificar os registros de log


- **Uso**:

```sh
x mac fw logging opt <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Opções de registro do firewall<br>`throttled` &#124; `brief` &#124; `detail` |


### x mac fw stealth

Gerenciar o modo furtivo do firewall


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x mac fw stealth status](#x-mac-fw-stealth-status) | Verificar o status atual do modo furtivo |
| [x mac fw stealth enable](#x-mac-fw-stealth-enable) | Ativar o modo furtivo para impedir que o host responda a ping e a determinadas varreduras |
| [x mac fw stealth disable](#x-mac-fw-stealth-disable) | Desativar o modo furtivo |


### x mac fw stealth status

Verificar o status atual do modo furtivo


- **Uso**:

```sh
x mac fw stealth status
```

### x mac fw stealth enable

Ativar o modo furtivo para impedir que o host responda a ping e a determinadas varreduras


- **Uso**:

```sh
x mac fw stealth enable
```

### x mac fw stealth disable

Desativar o modo furtivo


- **Uso**:

```sh
x mac fw stealth disable
```