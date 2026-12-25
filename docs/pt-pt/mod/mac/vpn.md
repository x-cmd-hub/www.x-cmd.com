---
url: /pt-pt/mod/mac/vpn.md
---
# x mac vpn

Gerir ligações VPN

## Exemplos

Listar todas as ligações VPN disponíveis

```sh
x mac vpn ls
```

Iniciar a ligação VPN chamada MyVPN

```sh
x mac vpn start MyVPN
```

Parar a ligação VPN chamada MyVPN

```sh
x mac vpn stop MyVPN
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac vpn ls](#x-mac-vpn-ls) | Listar as ligações VPN disponíveis |
| [x mac vpn status](#x-mac-vpn-status) | Verificar o estado de uma ligação VPN especificada |
| [x mac vpn show](#x-mac-vpn-show) | Mostrar a configuração de uma ligação VPN especificada |
| [x mac vpn start](#x-mac-vpn-start) | Iniciar uma ligação VPN especificada |
| [x mac vpn stop](#x-mac-vpn-stop) | Parar uma ligação VPN especificada |


### x mac vpn ls

Listar as ligações VPN disponíveis


- **Utilização**:

```sh
x mac vpn ls
```

### x mac vpn status

Verificar o estado de uma ligação VPN especificada


- **Utilização**:

```sh
x mac vpn status <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da VPN |


### x mac vpn show

Mostrar a configuração de uma ligação VPN especificada


- **Utilização**:

```sh
x mac vpn show <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da VPN |


### x mac vpn start

Iniciar uma ligação VPN especificada


- **Utilização**:

```sh
x mac vpn start <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da VPN |


### x mac vpn stop

Parar uma ligação VPN especificada


- **Utilização**:

```sh
x mac vpn stop <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da VPN |
