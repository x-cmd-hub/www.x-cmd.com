---
url: /mod/ip.md
---
# x ip

x ip is used to query IP address information, including the local IP address and the geolocation of a specified IP address

## Examples

List all IP addresses of this machine

```sh
x ip
```

Get the geolocation of the current IP address

```sh
x ip geolite
```

Get the geolocation of IP address 8.8.8.8

```sh
x ip geolite 8.8.8.8
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ip geolite](/mod/ip/geolite.md) | Get the geolocation of an IP address using the ipinfo.io website |
| [x ip ls](/mod/ip/ls.md) | List all IP addresses of this machine |
| [x ip info](/mod/ip/info.md) | Displaying the IP address's classification attributes. |
| [x ip c](/mod/ip/c.md) | Displaying the information using ifconfig(linux), ipconfig(windows). |
| [x ip a](/mod/ip/a.md) | Displaying the information using 'ip addr' |
| [x ip cidr](/mod/ip/cidr.md) | Displaying info related to CIDR |
| [x ip iter](/mod/ip/iter.md) | Iterate all IP in the subnet |
| [x ip map](/mod/ip/map.md) | Discover ip address using ICMP ping and tcping (default for port 22, 80) |
| [x ip tps](/mod/ip/tps.md) | Discover port using tcp request in parallel |
