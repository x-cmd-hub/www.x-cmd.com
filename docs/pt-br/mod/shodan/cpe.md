---
url: /pt-br/mod/shodan/cpe.md
---
# x shodan cpe

Recuperar um dicionário CPE 2.3 com base em um produto especificado

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shodan cpe search](#x-shodan-cpe-search) | Obter um dicionário CPE 2.3 com base em um produto especificado |
| [x shodan cpe count](#x-shodan-cpe-count) | Ver o número de itens elegíveis |


### x shodan cpe search

Obter um dicionário CPE 2.3 com base em um produto especificado


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x shodan cpe search --product](#x-shodan-cpe-search-product) | O nome do produto para recuperação de informações de CVE. |
| [x shodan cpe search --skip](#x-shodan-cpe-search-skip) | Número de CVEs a ignorar no conjunto de resultados. (O padrão é 0) |
| [x shodan cpe search --limit](#x-shodan-cpe-search-limit) | O número máximo de CVEs retornados em uma única consulta (O padrão é 1000) |


### x shodan cpe search --product

O nome do produto para recuperação de informações de CVE.


- **Uso**:

```sh
x shodan cpe search --product <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do produto |


### x shodan cpe search --skip

Número de CVEs a ignorar no conjunto de resultados. (O padrão é 0)


- **Uso**:

```sh
x shodan cpe search --skip <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número |


### x shodan cpe search --limit

O número máximo de CVEs retornados em uma única consulta (O padrão é 1000)


- **Uso**:

```sh
x shodan cpe search --limit <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número |


### x shodan cpe count

Ver o número de itens elegíveis


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x shodan cpe count --product](#x-shodan-cpe-count-product) | O nome do produto para recuperação de informações de CVE. |


### x shodan cpe count --product

O nome do produto para recuperação de informações de CVE.


- **Uso**:

```sh
x shodan cpe count --product <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do produto |
