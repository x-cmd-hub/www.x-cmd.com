---
url: /mod/ip/cidr.md
---
# x ip cidr

Displaying info related to CIDR

## Examples

Display the classful and CIDR information for the 192.168.1.0/24 network.

```sh
x ip cidr 192.168.1.0/24
```

Display the classful and CIDR information for the 192.168.1.0/24 network.

```sh
x ip 192.168.1.0/24
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ip cidr ls](#x-ip-cidr-ls) | Illustrating the Use of Address Blocks Defined in RFC 3330 |
| [x ip cidr info](#x-ip-cidr-info) | Displaying the IP address's classification attributes, along with its subnet address and the number of IPs within that subnet. |


### x ip cidr ls

Illustrating the Use of Address Blocks Defined in RFC 3330


- **Examples**:

The address blocks defined in RFC 3330, and their purposes, were displayed in an interactive table app.

```sh
x ip cidr ls
```

Feed the address blocks and their uses, as defined in RFC 3330, into a pipe (automatically outputting in TSV format), then use awk to print columns 1 and 3.

```sh
x ip cidr ls | awk -F '\t' '{ print $1, $3 }'
```

The address blocks defined in RFC 3330, and their purposes, were displayed in CSV format.

```sh
x ip cidr ls --csv
```

- **Usage**:

```sh
x ip cidr ls
```

### x ip cidr info

Displaying the IP address's classification attributes, along with its subnet address and the number of IPs within that subnet.


- **Usage**:

```sh
x ip cidr info
```