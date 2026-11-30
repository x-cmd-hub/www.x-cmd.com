---
url: /mod/shodan/cpe.md
---
# x shodan cpe

retrieve a CPE 2.3 dictionary based on a specified product.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan cpe search](#x-shodan-cpe-search) | Retrieve a CPE 2.3 dictionary based on a specified product |
| [x shodan cpe count](#x-shodan-cpe-count) | View the number of eligible |


### x shodan cpe search

Retrieve a CPE 2.3 dictionary based on a specified product


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x shodan cpe search --product](#x-shodan-cpe-search-product) | The name of the product for CVE information retrieval. |
| [x shodan cpe search --skip](#x-shodan-cpe-search-skip) | Number of CVEs to skip in the result set. (Default is 0) |
| [x shodan cpe search --limit](#x-shodan-cpe-search-limit) | The maximum number of CVEs to return in a single query (Default is 1000) |


### x shodan cpe search --product

The name of the product for CVE information retrieval.


- **Usage**:

```sh
x shodan cpe search --product <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The name of the product |


### x shodan cpe search --skip

Number of CVEs to skip in the result set. (Default is 0)


- **Usage**:

```sh
x shodan cpe search --skip <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Number |


### x shodan cpe search --limit

The maximum number of CVEs to return in a single query (Default is 1000)


- **Usage**:

```sh
x shodan cpe search --limit <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Number |


### x shodan cpe count

View the number of eligible


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x shodan cpe count --product](#x-shodan-cpe-count-product) | The name of the product for CVE information retrieval. |


### x shodan cpe count --product

The name of the product for CVE information retrieval.


- **Usage**:

```sh
x shodan cpe count --product <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The name of the product |
