---
url: /mod/shodan/trend.md
---
# x shodan trend

Shodan Trends provides a month-to-month breakdown of Shodan historical results

## Examples

List all filters that can be used when searching

```sh
x shodan trend filter
```

Return a list of facets that can be used to get a breakdown of the top values for a property.

```sh
x shodan trend facets
```

Get the number of searches each month with the search criteria being port 22

```sh
x shodan trend search port:22
```

Using Shodan Trends search, search for the usage of Nginx products in specific countries

```sh
x shodan trend search -- product:nginx country
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan trend search](#x-shodan-trend-search) | Shodan Trends provides a month-to-month breakdown of Shodan historical results |


### x shodan trend search

Shodan Trends provides a month-to-month breakdown of Shodan historical results


- **Usage**:

```sh
x shodan trend search [OPTIONS] [SUB_COMMAND]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--` |  |  |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x shodan trend search filter](#x-shodan-trend-search-filter) | List all filters that can be used when searching |
| [x shodan trend search facets](#x-shodan-trend-search-facets) | Return a list of facets that can be used to get a breakdown of the top values for a property. |


### x shodan trend search filter

List all filters that can be used when searching


- **Usage**:

```sh
x shodan trend search filter [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | output raw JSON data |


### x shodan trend search facets

Return a list of facets that can be used to get a breakdown of the top values for a property.


- **Usage**:

```sh
x shodan trend search facets [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | output raw JSON data |
