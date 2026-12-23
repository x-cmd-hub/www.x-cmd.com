---
url: /mod/shodan/host.md
---
# x shodan host

View and search domain information

## Examples

Use Shodan to download some data related to Apple. (The default is the x_shodan_data.json file.)

```sh
x shodan download --limit 10 apple
```

Extract port information from the downloaded data and output the results in CSV format.

```sh
x shodan host csv -f x_shodan_data.json port
```

List the information of the given host (8.8.8.8) using the Shodan tool

```sh
x shodan host ls 8.8.8.8
```

Use Shodan to search for baidu.com and filter the results by the facet (dimension) "80"

```sh
x shodan search --facet 80 baidu.com
```

returns the total number of results

```sh
x shodan host count google.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan host ls](#x-shodan-host-ls) | Intertactive UI for viewing information |
| [x shodan host ll](#x-shodan-host-ll) | Terminal table for viewing information |
| [x shodan host csv](#x-shodan-host-csv) | Convert JSON data to CSV format and extract relevant information |
| [x shodan host count](#x-shodan-host-count) | returns the total number of results |
| [x shodan host search](#x-shodan-host-search) | Search host in Shodan |
| [x shodan host download](#x-shodan-host-download) | Download search results and save them in a JSON file |


### x shodan host ls

Intertactive UI for viewing information


- **Usage**:

```sh
x shodan host ls
```

### x shodan host ll

Terminal table for viewing information


- **Usage**:

```sh
x shodan host ll
```

### x shodan host csv

Convert JSON data to CSV format and extract relevant information


- **Usage**:

```sh
x shodan host csv [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-f`, `--filename` |  | json 文件路径和压缩包的路径 |


### x shodan host count

returns the total number of results


- **Usage**:

```sh
x shodan host count
```

### x shodan host search

Search host in Shodan


- **Usage**:

```sh
x shodan host search [FLAGS] [SUB_COMMAND] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Shodan search query |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--facet` | A comma-separated list of properties to get summary information on |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x shodan host search facet](#x-shodan-host-search-facet) | List all search facets |
| [x shodan host search filter](#x-shodan-host-search-filter) | List all filtering options available during search |


### x shodan host search facet

List all search facets


- **Usage**:

```sh
x shodan host search facet
```

### x shodan host search filter

List all filtering options available during search


- **Usage**:

```sh
x shodan host search filter
```

### x shodan host download

Download search results and save them in a JSON file


- **Usage**:

```sh
x shodan host download [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | search query |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--limit` | Maximum number of items to download. |
| `--all` | Download all |
| `--file` | File name |
