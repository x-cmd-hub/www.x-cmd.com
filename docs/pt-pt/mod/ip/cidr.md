---
url: /pt-pt/mod/ip/cidr.md
---
# x ip cidr

Mostra as informações relacionadas com CIDR

## Exemplos

Mostra as informações de classe e CIDR para a rede 192.168.1.0/24.

```sh
x ip cidr 192.168.1.0/24
```

Mostra as informações de classe e CIDR para a rede 192.168.1.0/24.

```sh
x ip 192.168.1.0/24
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ip cidr ls](#x-ip-cidr-ls) | Ilustra a utilização dos blocos de endereços definidos na RFC 3330 |
| [x ip cidr info](#x-ip-cidr-info) | Mostra os atributos de classificação do endereço IP, juntamente com o seu endereço de sub-rede e o número de IPs nessa sub-rede. |


### x ip cidr ls

Ilustra a utilização dos blocos de endereços definidos na RFC 3330


- **Exemplos**:

Os blocos de endereços definidos na RFC 3330 e os seus propósitos foram apresentados numa aplicação de tabela interativa.

```sh
x ip cidr ls
```

Os blocos de endereços definidos na RFC 3330 e as suas utilizações são enviados para um pipe (com saída automática em formato TSV) e depois o awk imprime as colunas 1 e 3.

```sh
x ip cidr ls | awk -F '\t' '{ print $1, $3 }'
```

Os blocos de endereços definidos na RFC 3330 e os seus propósitos foram apresentados no formato CSV.

```sh
x ip cidr ls --csv
```

- **Utilização**:

```sh
x ip cidr ls
```

### x ip cidr info

Mostra os atributos de classificação do endereço IP, juntamente com o seu endereço de sub-rede e o número de IPs nessa sub-rede.


- **Utilização**:

```sh
x ip cidr info
```