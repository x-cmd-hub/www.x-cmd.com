---
url: /pt-br/mod/mac/wifi.md
---
# x mac wifi

Gerenciamento do Wi-Fi

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac wifi scan](#x-mac-wifi-scan) | Verificar todas as interfaces wifi e as redes wifi disponíveis por perto |
| [x mac wifi status](#x-mac-wifi-status) | Obter o estado do Wi-Fi |
| [x mac wifi enable](#x-mac-wifi-enable) | Ativar wifi |
| [x mac wifi disable](#x-mac-wifi-disable) | Desativar wifi |
| [x mac wifi connect](#x-mac-wifi-connect) | Conectar-se à rede wifi especificada |
| [x mac wifi prefer](#x-mac-wifi-prefer) | Wi-Fi preferidos/lembrados gerenciados |
| [x mac wifi proxy](#x-mac-wifi-proxy) | Gerenciar as configurações de proxy da rede Wi-Fi |


### x mac wifi scan

Verificar todas as interfaces wifi e as redes wifi disponíveis por perto


- **Uso**:

```sh
x mac wifi scan
```

### x mac wifi status

Obter o estado do Wi-Fi


- **Uso**:

```sh
x mac wifi status
```

### x mac wifi enable

Ativar wifi


- **Uso**:

```sh
x mac wifi enable
```

### x mac wifi disable

Desativar wifi


- **Uso**:

```sh
x mac wifi disable
```

### x mac wifi connect

Conectar-se à rede wifi especificada


- **Uso**:

```sh
x mac wifi connect <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do wifi |
| `#2` | senha do wifi |


### x mac wifi prefer

Wi-Fi preferidos/lembrados gerenciados


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x mac wifi prefer ls](#x-mac-wifi-prefer-ls) | Listar as redes wifi preferidas/lembradas |
| [x mac wifi prefer forget](#x-mac-wifi-prefer-forget) | Esquecer a rede wifi preferida/lembrada |


### x mac wifi prefer ls

Listar as redes wifi preferidas/lembradas


- **Uso**:

```sh
x mac wifi prefer ls
```

### x mac wifi prefer forget

Esquecer a rede wifi preferida/lembrada


- **Uso**:

```sh
x mac wifi prefer forget <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do wifi |


### x mac wifi proxy

Gerenciar as configurações de proxy da rede Wi-Fi


- **Exemplo**:

Ver o status atual do proxy da rede Wi-Fi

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

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x mac wifi proxy status](#x-mac-wifi-proxy-status) | Ver o status atual do proxy da rede Wi-Fi |
| [x mac wifi proxy enable](#x-mac-wifi-proxy-enable) | Ativar o proxy da rede Wi-Fi e definir o servidor e a porta do proxy |
| [x mac wifi proxy disable](#x-mac-wifi-proxy-disable) | Desativar o proxy da rede Wi-Fi |


### x mac wifi proxy status

Ver o status atual do proxy da rede Wi-Fi


- **Uso**:

```sh
x mac wifi proxy status
```

### x mac wifi proxy enable

Ativar o proxy da rede Wi-Fi e definir o servidor e a porta do proxy


- **Uso**:

```sh
x mac wifi proxy enable <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O servidor e a porta do proxy devem estar no formato &lt;server ip&gt;:&lt;port&gt;, ou apenas &lt;port&gt; |


### x mac wifi proxy disable

Desativar o proxy da rede Wi-Fi


- **Uso**:

```sh
x mac wifi proxy disable
```