---
url: /pt-pt/mod/shodan/dns.md
---
# x shodan dns

Ver o DNS

## Exemplos

Obter todos os subdomínios e outros registos DNS de shodan.io

```sh
x shodan dns domain shodan.io
```

Encontrar os nomes de host definidos na lista de endereços IP para 8.8.8.8

```sh
x shodan dns rev 8.8.8.8
```

Encontrar os endereços IP dos nomes de host fornecidos google.com e facebook.com

```sh
x shodan dns res google.com facebook.com
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shodan dns domain](#x-shodan-dns-domain) | Obtém todos os subdomínios e outras entradas DNS do domínio indicado. Usa 1 crédito de consulta por pesquisa. |
| [x shodan dns resolve](#x-shodan-dns-resolve) | Consultar o endereço IP da lista de nomes de host fornecida |
| [x shodan dns reverse](#x-shodan-dns-reverse) | Consultar os nomes de host definidos para a lista de endereços IP fornecida |


### x shodan dns domain

Obtém todos os subdomínios e outras entradas DNS do domínio indicado. Usa 1 crédito de consulta por pesquisa.


- **Utilização**:

```sh
x shodan dns domain|d <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Fornece um domínio |


### x shodan dns resolve

Consultar o endereço IP da lista de nomes de host fornecida


- **Utilização**:

```sh
x shodan dns resolve|res <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Fornece um ou mais nomes de host (ex. google.com facebook.com) |


### x shodan dns reverse

Consultar os nomes de host definidos para a lista de endereços IP fornecida


- **Utilização**:

```sh
x shodan dns reverse|rev <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Fornece um ou mais IPs (ex. 8.8.8.8 1.1.1.1) |
