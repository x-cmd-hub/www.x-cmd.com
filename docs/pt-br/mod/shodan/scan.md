---
url: /pt-br/mod/shodan/scan.md
---
# x shodan scan

Gerenciamento de varreduras

## Exemplo

Obter a lista de todas as varreduras criadas com interface interativa

```sh
x shodan scan ls
```

Obter a lista de todas as varreduras criadas em uma tabela de terminal

```sh
x shodan scan ll
```

Obter informações da varredura com base no ID fornecido.

```sh
x shodan scan info <scan ID>
```

Listar todas as portas que o Shodan está rastreando na Internet

```sh
x shodan scan port
```

Listar todos os protocolos que podem ser usados ao realizar varreduras de Internet sob demanda via Shodan

```sh
x shodan scan protocol
```

Obter informações de porta para os endereços IP 8.8.8.8 e 1.1.1.1 nas portas 53/dns-udp e 443/https

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Rastrear a Internet para a porta 443 e o protocolo https usando o Shodan

```sh
x shodan scan add --protocol https --port 443
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shodan scan ls](#x-shodan-scan-ls) | Obter a lista de todas as varreduras criadas com interface interativa |
| [x shodan scan ll](#x-shodan-scan-ll) | Obter a lista de todas as varreduras criadas em uma tabela de terminal |
| [x shodan scan port](#x-shodan-scan-port) | Listar todas as portas que o Shodan está rastreando na Internet |
| [x shodan scan protocol](#x-shodan-scan-protocol) | Listar todos os protocolos que podem ser usados ao realizar varreduras de Internet sob demanda via Shodan |
| [x shodan scan info](#x-shodan-scan-info) | Obter informações da varredura com base no ID fornecido. |
| [x shodan scan create](#x-shodan-scan-create) | Solicitar ao Shodan que rastreie um IP ou um bloco de rede |
| [x shodan scan add](#x-shodan-scan-add) | Rastrear a Internet para uma porta e protocolo específicos usando o Shodan |


### x shodan scan ls

Obter a lista de todas as varreduras criadas com interface interativa


- **Uso**:

```sh
x shodan scan ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json` | Exibir dados JSON brutos |
| `--csv` | Exibir dados CSV brutos |
| `--app` | Exibir dados com interface interativa |


### x shodan scan ll

Obter a lista de todas as varreduras criadas em uma tabela de terminal


- **Uso**:

```sh
x shodan scan ll
```

### x shodan scan port

Listar todas as portas que o Shodan está rastreando na Internet


- **Uso**:

```sh
x shodan scan port
```

### x shodan scan protocol

Listar todos os protocolos que podem ser usados ao realizar varreduras de Internet sob demanda via Shodan


- **Uso**:

```sh
x shodan scan protocol
```

### x shodan scan info

Obter informações da varredura com base no ID fornecido.


- **Uso**:

```sh
x shodan scan info
```

### x shodan scan create

Solicitar ao Shodan que rastreie um IP ou um bloco de rede


- **Uso**:

```sh
x shodan scan create <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Fornecer um IP |


### x shodan scan add

Rastrear a Internet para uma porta e protocolo específicos usando o Shodan


- **Uso**:

```sh
x shodan scan add [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--protocol` |  | O nome do protocolo que deve ser usado para consultar a porta |
| `--port` |  | A porta pela qual o Shodan deve rastrear a Internet. |
