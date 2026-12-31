---
url: /pt-br/mod/ip/cidr.md
---
# x ip cidr

Exibe as informações relacionadas ao CIDR

## Exemplo

Exibe as informações de classe e CIDR para a rede 192.168.1.0/24.

```sh
x ip cidr 192.168.1.0/24
```

Exibe as informações de classe e CIDR para a rede 192.168.1.0/24.

```sh
x ip 192.168.1.0/24
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ip cidr ls](#x-ip-cidr-ls) | Ilustra o uso dos blocos de endereço definidos na RFC 3330 |
| [x ip cidr info](#x-ip-cidr-info) | Exibe os atributos de classificação do endereço IP, junto com seu endereço de sub-rede e o número de IPs nessa sub-rede. |


### x ip cidr ls

Ilustra o uso dos blocos de endereço definidos na RFC 3330


- **Exemplo**:

Os blocos de endereço definidos na RFC 3330 e seus propósitos foram exibidos em um aplicativo de tabela interativo.

```sh
x ip cidr ls
```

Os blocos de endereço definidos na RFC 3330 e seus usos são enviados para um pipe (com saída automática em formato TSV) e então awk imprime as colunas 1 e 3.

```sh
x ip cidr ls | awk -F '\t' '{ print $1, $3 }'
```

Os blocos de endereço definidos na RFC 3330 e seus propósitos foram exibidos no formato CSV.

```sh
x ip cidr ls --csv
```

- **Uso**:

```sh
x ip cidr ls
```

### x ip cidr info

Exibe os atributos de classificação do endereço IP, junto com seu endereço de sub-rede e o número de IPs nessa sub-rede.


- **Uso**:

```sh
x ip cidr info
```