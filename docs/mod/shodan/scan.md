---
url: /mod/shodan/scan.md
---
# x shodan scan

Scan Management

## Examples

Get list of all the created scans with interactive UI

```sh
x shodan scan ls
```

Get list of all the created scans with terminal table

```sh
x shodan scan ll
```

Retrieve scan information based on the given ID.

```sh
x shodan scan info <scan ID>
```

List all ports that Shodan is crawling on the Internet

```sh
x shodan scan port
```

List all protocols that can be used when performing on-demand Internet scans via Shodan

```sh
x shodan scan protocol
```

Retrieve port information for the IP addresses 8.8.8.8 and 1.1.1.1 on ports 53/dns-udp and 443/https

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Crawl the Internet for a 443 port and https protocol using Shodan

```sh
x shodan scan add --protocol https --port 443
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan scan ls](#x-shodan-scan-ls) | Get list of all the created scans with interactive UI |
| [x shodan scan ll](#x-shodan-scan-ll) | Get list of all the created scans with terminal table |
| [x shodan scan port](#x-shodan-scan-port) | List all ports that Shodan is crawling on the Internet |
| [x shodan scan protocol](#x-shodan-scan-protocol) | List all protocols that can be used when performing on-demand Internet scans via Shodan |
| [x shodan scan info](#x-shodan-scan-info) | Retrieve scan information based on the given ID. |
| [x shodan scan create](#x-shodan-scan-create) | Request Shodan to crawl an IP/ netblock |
| [x shodan scan add](#x-shodan-scan-add) | Crawl the Internet for a specific port and protocol using Shodan |


### x shodan scan ls

Get list of all the created scans with interactive UI


- **Usage**:

```sh
x shodan scan ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | output raw JSON data |
| `--csv` | output raw CSV data |
| `--app` | Display data with Intertactive UI |


### x shodan scan ll

Get list of all the created scans with terminal table


- **Usage**:

```sh
x shodan scan ll
```

### x shodan scan port

List all ports that Shodan is crawling on the Internet


- **Usage**:

```sh
x shodan scan port
```

### x shodan scan protocol

List all protocols that can be used when performing on-demand Internet scans via Shodan


- **Usage**:

```sh
x shodan scan protocol
```

### x shodan scan info

Retrieve scan information based on the given ID.


- **Usage**:

```sh
x shodan scan info
```

### x shodan scan create

Request Shodan to crawl an IP/ netblock


- **Usage**:

```sh
x shodan scan create <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | Provide an IP |


### x shodan scan add

Crawl the Internet for a specific port and protocol using Shodan


- **Usage**:

```sh
x shodan scan add [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--protocol` |  | The name of the protocol that should be used to interrogate the port |
| `--port` |  | The port that Shodan should crawl the Internet for. |
