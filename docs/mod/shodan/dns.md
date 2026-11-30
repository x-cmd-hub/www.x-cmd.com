---
url: /mod/shodan/dns.md
---
# x shodan dns

View and search domain information

## Examples

Retrieve all subdomains and other DNS records for shodan.io

```sh
x shodan dns domain shodan.io
```

Find the hostnames defined in the list of IP addresses for 8.8.8.8

```sh
x shodan dns rev 8.8.8.8
```

Find the IP addresses for the provided hostnames google.com and facebook.com

```sh
x shodan dns res google.com facebook.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan dns domain](#x-shodan-dns-domain) | Get all the subdomains and other DNS entries for the given domain. Uses 1 query credit per lookup. |
| [x shodan dns resolve](#x-shodan-dns-resolve) | Look up the IP address for the provided list of hostnames |
| [x shodan dns reverse](#x-shodan-dns-reverse) | Look up the hostnames that have been defined for the given list of IP addresses |


### x shodan dns domain

Get all the subdomains and other DNS entries for the given domain. Uses 1 query credit per lookup.


- **Usage**:

```sh
x shodan dns domain|d <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Provide a domain |


### x shodan dns resolve

Look up the IP address for the provided list of hostnames


- **Usage**:

```sh
x shodan dns resolve|res <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Provide one or more hostsname ( ex. google.com facebook.com) |


### x shodan dns reverse

Look up the hostnames that have been defined for the given list of IP addresses


- **Usage**:

```sh
x shodan dns reverse|rev <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Provide one or more IPs ( ex. 8.8.8.8 1.1.1.1 ) |
