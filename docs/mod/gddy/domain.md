---
url: /mod/gddy/domain.md
---
# x gddy domain

Management domain

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gddy domain ls](#x-gddy-domain-ls) | Shopper ID whose domains are to be retrieved |
| [x gddy domain available](#x-gddy-domain-available) | Determine whether or not the specified domain is available(At least 20 domain are required under the account to use this API) |
| [x gddy domain info](#x-gddy-domain-info) | Retrieve details for the specified Domain |
| [x gddy domain record](#x-gddy-domain-record) | record management |


### x gddy domain ls

Shopper ID whose domains are to be retrieved


- **Usage**:

```sh
x gddy domain ls
```

### x gddy domain available

Determine whether or not the specified domain is available(At least 20 domain are required under the account to use this API)


- **Usage**:

```sh
x gddy domain available <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Domain name whose availability is to be checked |


### x gddy domain info

Retrieve details for the specified Domain


- **Usage**:

```sh
x gddy domain info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Domain name whose details are to be retrieved |


### x gddy domain record

record management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gddy domain record add](#x-gddy-domain-record-add) | Add the specified DNS Records to the specified Domain |
| [x gddy domain record ls](#x-gddy-domain-record-ls) | Retrieve DNS Records for the specified Domain with Interactive UI |
| [x gddy domain record ll](#x-gddy-domain-record-ll) | Retrieve DNS Records for the specified Domain with terminal table |
| [x gddy domain record edit](#x-gddy-domain-record-edit) | Edit the specified Domain with the specified Type and Name |
| [x gddy domain record rm](#x-gddy-domain-record-rm) | Delete all DNS Records for the specified Domain with the specified Type and Name |


### x gddy domain record add

Add the specified DNS Records to the specified Domain


- **Usage**:

```sh
x gddy domain record add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Domain whose DNS Records are to be augmented |


### x gddy domain record ls

Retrieve DNS Records for the specified Domain with Interactive UI


- **Usage**:

```sh
x gddy domain record ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Domain whose DNS Records are to be retrieved |


### x gddy domain record ll

Retrieve DNS Records for the specified Domain with terminal table


- **Usage**:

```sh
x gddy domain record ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Domain whose DNS Records are to be retrieved |


### x gddy domain record edit

Edit the specified Domain with the specified Type and Name


- **Usage**:

```sh
x gddy domain record edit <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Domain whose DNS Records are to be edit |


### x gddy domain record rm

Delete all DNS Records for the specified Domain with the specified Type and Name


- **Usage**:

```sh
x gddy domain record rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Domain whose DNS Records are to be deleted |
