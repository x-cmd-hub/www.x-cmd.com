---
url: /pt-pt/mod/shodan/cpe.md
---
# x shodan cpe

Obter um dicionário CPE 2.3 com base num produto especificado

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shodan cpe search](#x-shodan-cpe-search) | Obter um dicionário CPE 2.3 com base num produto especificado |
| [x shodan cpe count](#x-shodan-cpe-count) | Ver o número de itens elegíveis |


### x shodan cpe search

Obter um dicionário CPE 2.3 com base num produto especificado


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x shodan cpe search --product](#x-shodan-cpe-search-product) | O nome do produto para obtenção de informações de CVE. |
| [x shodan cpe search --skip](#x-shodan-cpe-search-skip) | Número de CVEs a ignorar no conjunto de resultados. (A predefinição é 0) |
| [x shodan cpe search --limit](#x-shodan-cpe-search-limit) | O número máximo de CVEs devolvidos numa única consulta (A predefinição é 1000) |


### x shodan cpe search --product

O nome do produto para obtenção de informações de CVE.


- **Utilização**:

```sh
x shodan cpe search --product <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do produto |


### x shodan cpe search --skip

Número de CVEs a ignorar no conjunto de resultados. (A predefinição é 0)


- **Utilização**:

```sh
x shodan cpe search --skip <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número |


### x shodan cpe search --limit

O número máximo de CVEs devolvidos numa única consulta (A predefinição é 1000)


- **Utilização**:

```sh
x shodan cpe search --limit <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número |


### x shodan cpe count

Ver o número de itens elegíveis


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x shodan cpe count --product](#x-shodan-cpe-count-product) | O nome do produto para obtenção de informações de CVE. |


### x shodan cpe count --product

O nome do produto para obtenção de informações de CVE.


- **Utilização**:

```sh
x shodan cpe count --product <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do produto |
