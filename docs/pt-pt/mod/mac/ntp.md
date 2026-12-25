---
url: /pt-pt/mod/mac/ntp.md
---
# x mac ntp

Gerir as definições do Protocolo de Tempo de Rede (NTP)

## Exemplos

Mostrar o estado atual do NTP

```sh
x mac ntp status
```

Ativar a sincronização de hora pela rede para permitir que o sistema sincronize a hora automaticamente

```sh
x mac ntp enable
```

Definir o servidor NTP como time.asia.apple.com

```sh
x mac ntp set time.asia.apple.com
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac ntp status](#x-mac-ntp-status) | Mostrar o estado atual do NTP, incluindo se está ativado e o servidor de tempo configurado |
| [x mac ntp enable](#x-mac-ntp-enable) | Ativar a sincronização de hora pela rede para permitir que o sistema sincronize a hora automaticamente |
| [x mac ntp disable](#x-mac-ntp-disable) | Desativar a sincronização de hora pela rede e interromper as atualizações automáticas de hora |
| [x mac ntp set](#x-mac-ntp-set) | Definir o endereço do servidor NTP |


### x mac ntp status

Mostrar o estado atual do NTP, incluindo se está ativado e o servidor de tempo configurado


- **Utilização**:

```sh
x mac ntp status
```

### x mac ntp enable

Ativar a sincronização de hora pela rede para permitir que o sistema sincronize a hora automaticamente


- **Utilização**:

```sh
x mac ntp enable
```

### x mac ntp disable

Desativar a sincronização de hora pela rede e interromper as atualizações automáticas de hora


- **Utilização**:

```sh
x mac ntp disable
```

### x mac ntp set

Definir o endereço do servidor NTP


- **Utilização**:

```sh
x mac ntp set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | endereço do servidor NTP |
