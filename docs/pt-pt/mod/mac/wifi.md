---
url: /pt-pt/mod/mac/wifi.md
---
# x mac wifi

Gestão do Wi-Fi

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac wifi scan](#x-mac-wifi-scan) | Verificar todas as interfaces wifi e as redes wifi disponíveis por perto |
| [x mac wifi status](#x-mac-wifi-status) | Obter o estado do Wi-Fi |
| [x mac wifi enable](#x-mac-wifi-enable) | Ativar wifi |
| [x mac wifi disable](#x-mac-wifi-disable) | Desativar wifi |
| [x mac wifi connect](#x-mac-wifi-connect) | Ligar-se à rede wifi especificada |
| [x mac wifi prefer](#x-mac-wifi-prefer) | Gestão das redes Wi-Fi preferidas/memorizadas |
| [x mac wifi proxy](#x-mac-wifi-proxy) | Gerir as definições de proxy da rede Wi-Fi |


### x mac wifi scan

Verificar todas as interfaces wifi e as redes wifi disponíveis por perto


- **Utilização**:

```sh
x mac wifi scan
```

### x mac wifi status

Obter o estado do Wi-Fi


- **Utilização**:

```sh
x mac wifi status
```

### x mac wifi enable

Ativar wifi


- **Utilização**:

```sh
x mac wifi enable
```

### x mac wifi disable

Desativar wifi


- **Utilização**:

```sh
x mac wifi disable
```

### x mac wifi connect

Ligar-se à rede wifi especificada


- **Utilização**:

```sh
x mac wifi connect <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do wifi |
| `#2` | palavra-passe do wifi |


### x mac wifi prefer

Gestão das redes Wi-Fi preferidas/memorizadas


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mac wifi prefer ls](#x-mac-wifi-prefer-ls) | Listar as redes wifi preferidas/memorizadas |
| [x mac wifi prefer forget](#x-mac-wifi-prefer-forget) | Esquecer a rede wifi preferida/memorizada |


### x mac wifi prefer ls

Listar as redes wifi preferidas/memorizadas


- **Utilização**:

```sh
x mac wifi prefer ls
```

### x mac wifi prefer forget

Esquecer a rede wifi preferida/memorizada


- **Utilização**:

```sh
x mac wifi prefer forget <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do wifi |


### x mac wifi proxy

Gerir as definições de proxy da rede Wi-Fi


- **Exemplos**:

Ver o estado atual do proxy da rede Wi-Fi

```sh
x mac wifi proxy
```

Ativar o proxy da rede Wi-Fi e definir o proxy para 127.0.0.1:8080

```sh
x mac wifi proxy enable 127.0.0.1:8080
```

Ativar o proxy da rede Wi-Fi e definir o proxy para 127.0.0.1:8080

```sh
x mac wifi proxy enable 8080
```

Desativar o proxy da rede Wi-Fi

```sh
x mac wifi proxy disable
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mac wifi proxy status](#x-mac-wifi-proxy-status) | Ver o estado atual do proxy da rede Wi-Fi |
| [x mac wifi proxy enable](#x-mac-wifi-proxy-enable) | Ativar o proxy da rede Wi-Fi e definir o servidor e a porta do proxy |
| [x mac wifi proxy disable](#x-mac-wifi-proxy-disable) | Desativar o proxy da rede Wi-Fi |


### x mac wifi proxy status

Ver o estado atual do proxy da rede Wi-Fi


- **Utilização**:

```sh
x mac wifi proxy status
```

### x mac wifi proxy enable

Ativar o proxy da rede Wi-Fi e definir o servidor e a porta do proxy


- **Utilização**:

```sh
x mac wifi proxy enable <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O servidor e a porta do proxy devem estar no formato &lt;server ip&gt;:&lt;port&gt;, ou apenas &lt;port&gt; |


### x mac wifi proxy disable

Desativar o proxy da rede Wi-Fi


- **Utilização**:

```sh
x mac wifi proxy disable
```