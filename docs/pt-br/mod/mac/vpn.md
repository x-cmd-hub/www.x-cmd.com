---
url: /pt-br/mod/mac/vpn.md
---
# x mac vpn

Gerenciar conexões VPN

## Exemplo

Listar todas as conexões VPN disponíveis

```sh
x mac vpn ls
```

Iniciar a conexão VPN chamada MyVPN

```sh
x mac vpn start MyVPN
```

Parar a conexão VPN chamada MyVPN

```sh
x mac vpn stop MyVPN
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac vpn ls](#x-mac-vpn-ls) | Listar as conexões VPN disponíveis |
| [x mac vpn status](#x-mac-vpn-status) | Verificar o status de uma conexão VPN especificada |
| [x mac vpn show](#x-mac-vpn-show) | Mostrar a configuração de uma conexão VPN especificada |
| [x mac vpn start](#x-mac-vpn-start) | Iniciar uma conexão VPN especificada |
| [x mac vpn stop](#x-mac-vpn-stop) | Parar uma conexão VPN especificada |


### x mac vpn ls

Listar as conexões VPN disponíveis


- **Uso**:

```sh
x mac vpn ls
```

### x mac vpn status

Verificar o status de uma conexão VPN especificada


- **Uso**:

```sh
x mac vpn status <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da VPN |


### x mac vpn show

Mostrar a configuração de uma conexão VPN especificada


- **Uso**:

```sh
x mac vpn show <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da VPN |


### x mac vpn start

Iniciar uma conexão VPN especificada


- **Uso**:

```sh
x mac vpn start <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da VPN |


### x mac vpn stop

Parar uma conexão VPN especificada


- **Uso**:

```sh
x mac vpn stop <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da VPN |
