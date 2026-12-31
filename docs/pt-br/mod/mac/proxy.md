---
url: /pt-br/mod/mac/proxy.md
---
# x mac proxy

Gerenciar as configurações de proxy da rede Wi-Fi. Atalho para 'x mac wifi proxy'.

## Exemplo

Ver o status atual do proxy da rede Wi-Fi

```sh
m proxy
```

Ativar o proxy da rede Wi-Fi e definir o proxy para 127.0.0.1:8080

```sh
m proxy enable 127.0.0.1:8080
```

Ativar o proxy da rede Wi-Fi e definir o proxy para 127.0.0.1:8080

```sh
m proxy enable 8080
```

Desativar o proxy da rede Wi-Fi

```sh
m proxy disable
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac proxy status](#x-mac-proxy-status) | Ver o status atual do proxy da rede Wi-Fi |
| [x mac proxy enable](#x-mac-proxy-enable) | Ativar o proxy da rede Wi-Fi e definir o servidor e a porta do proxy |
| [x mac proxy disable](#x-mac-proxy-disable) | Desativar o proxy da rede Wi-Fi |


### x mac proxy status

Ver o status atual do proxy da rede Wi-Fi


- **Uso**:

```sh
x mac proxy status
```

### x mac proxy enable

Ativar o proxy da rede Wi-Fi e definir o servidor e a porta do proxy


- **Uso**:

```sh
x mac proxy enable <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O servidor e a porta do proxy devem estar no formato &lt;server ip&gt;:&lt;port&gt;, ou apenas &lt;port&gt; |


### x mac proxy disable

Desativar o proxy da rede Wi-Fi


- **Uso**:

```sh
x mac proxy disable
```