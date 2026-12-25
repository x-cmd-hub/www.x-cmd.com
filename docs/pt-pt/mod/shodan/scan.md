---
url: /pt-pt/mod/shodan/scan.md
---
# x shodan scan

Gestão de análises

## Exemplos

Obter a lista de todas as análises criadas com interface interativa

```sh
x shodan scan ls
```

Obter a lista de todas as análises criadas numa tabela de terminal

```sh
x shodan scan ll
```

Obter informações da análise com base no ID fornecido.

```sh
x shodan scan info <scan ID>
```

Listar todas as portas que o Shodan está a rastrear na Internet

```sh
x shodan scan port
```

Listar todos os protocolos que podem ser usados ao realizar análises de Internet a pedido através do Shodan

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shodan scan ls](#x-shodan-scan-ls) | Obter a lista de todas as análises criadas com interface interativa |
| [x shodan scan ll](#x-shodan-scan-ll) | Obter a lista de todas as análises criadas numa tabela de terminal |
| [x shodan scan port](#x-shodan-scan-port) | Listar todas as portas que o Shodan está a rastrear na Internet |
| [x shodan scan protocol](#x-shodan-scan-protocol) | Listar todos os protocolos que podem ser usados ao realizar análises de Internet a pedido através do Shodan |
| [x shodan scan info](#x-shodan-scan-info) | Obter informações da análise com base no ID fornecido. |
| [x shodan scan create](#x-shodan-scan-create) | Pedir ao Shodan que rastreie um IP ou um bloco de rede |
| [x shodan scan add](#x-shodan-scan-add) | Rastrear a Internet para uma porta e um protocolo específicos usando o Shodan |


### x shodan scan ls

Obter a lista de todas as análises criadas com interface interativa


- **Utilização**:

```sh
x shodan scan ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Mostrar dados JSON em bruto |
| `--csv` | Apresentar dados CSV em bruto |
| `--app` | Apresentar dados com interface interativa |


### x shodan scan ll

Obter a lista de todas as análises criadas numa tabela de terminal


- **Utilização**:

```sh
x shodan scan ll
```

### x shodan scan port

Listar todas as portas que o Shodan está a rastrear na Internet


- **Utilização**:

```sh
x shodan scan port
```

### x shodan scan protocol

Listar todos os protocolos que podem ser usados ao realizar análises de Internet a pedido através do Shodan


- **Utilização**:

```sh
x shodan scan protocol
```

### x shodan scan info

Obter informações da análise com base no ID fornecido.


- **Utilização**:

```sh
x shodan scan info
```

### x shodan scan create

Pedir ao Shodan que rastreie um IP ou um bloco de rede


- **Utilização**:

```sh
x shodan scan create <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Fornecer um IP |


### x shodan scan add

Rastrear a Internet para uma porta e um protocolo específicos usando o Shodan


- **Utilização**:

```sh
x shodan scan add [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--protocol` |  | O nome do protocolo que deve ser usado para consultar a porta |
| `--port` |  | A porta pela qual o Shodan deve rastrear a Internet. |
