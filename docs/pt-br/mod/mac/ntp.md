---
url: /pt-br/mod/mac/ntp.md
---
# x mac ntp

Gerenciar as configurações do Protocolo de Tempo de Rede (NTP)

## Exemplo

Mostrar o status atual do NTP

```sh
x mac ntp status
```

Ativar a sincronização de hora da rede para permitir que o sistema sincronize a hora automaticamente

```sh
x mac ntp enable
```

Definir o servidor NTP como time.asia.apple.com

```sh
x mac ntp set time.asia.apple.com
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac ntp status](#x-mac-ntp-status) | Mostrar o status atual do NTP, incluindo se está ativado e o servidor de tempo configurado |
| [x mac ntp enable](#x-mac-ntp-enable) | Ativar a sincronização de hora da rede para permitir que o sistema sincronize a hora automaticamente |
| [x mac ntp disable](#x-mac-ntp-disable) | Desativar a sincronização de hora da rede e interromper as atualizações automáticas de hora |
| [x mac ntp set](#x-mac-ntp-set) | Definir o endereço do servidor NTP |


### x mac ntp status

Mostrar o status atual do NTP, incluindo se está ativado e o servidor de tempo configurado


- **Uso**:

```sh
x mac ntp status
```

### x mac ntp enable

Ativar a sincronização de hora da rede para permitir que o sistema sincronize a hora automaticamente


- **Uso**:

```sh
x mac ntp enable
```

### x mac ntp disable

Desativar a sincronização de hora da rede e interromper as atualizações automáticas de hora


- **Uso**:

```sh
x mac ntp disable
```

### x mac ntp set

Definir o endereço do servidor NTP


- **Uso**:

```sh
x mac ntp set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | endereço do servidor NTP |
