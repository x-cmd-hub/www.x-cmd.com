---
url: /mod/shodan/geo.md
---
# x shodan geo

Pinging or sending DNS requests from cloud servers located in different geographical regions.

## Examples

Ping queries to target hosts 8.8.8.8 from multiple geographical locations

```sh
x shodan geo ping 8.8.8.8
```

Ping queries to target hosts 8.8.8.8 from multiple geographical locations

```sh
x shodan geo geoping 8.8.8.8
```

DNS queries to the target host google.com from multiple geographical locations

```sh
x shodan geo dns google.com
```

DNS queries to the target host google.com in the cloud

```sh
x shodan geo dns1 google.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan geo ping](#x-shodan-geo-ping) | Ping target host from multiple geographic locations (This API probably don't work) |
| [x shodan geo geoping](#x-shodan-geo-geoping) | Ping target host from multiple geographic locations |
| [x shodan geo dns](#x-shodan-geo-dns) | Run dns query for target host in cloud |
| [x shodan geo dns1](#x-shodan-geo-dns1) | Run dns query for target host from multiple geographic locations |


### x shodan geo ping

Ping target host from multiple geographic locations (This API probably don't work)


- **Usage**:

```sh
x shodan geo ping <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | IP |


### x shodan geo geoping

Ping target host from multiple geographic locations


- **Usage**:

```sh
x shodan geo geoping <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | IP |


### x shodan geo dns

Run dns query for target host in cloud


- **Usage**:

```sh
x shodan geo dns <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | domain |


### x shodan geo dns1

Run dns query for target host from multiple geographic locations


- **Usage**:

```sh
x shodan geo dns1 <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | domain |
