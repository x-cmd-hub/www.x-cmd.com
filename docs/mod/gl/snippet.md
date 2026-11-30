---
url: /mod/gl/snippet.md
---
# x gl snippet

snippet management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl snippet list](#x-gl-snippet-list) | List all snippets |
| [x gl snippet add](#x-gl-snippet-add) | Create a new snippet |
| [x gl snippet get](#x-gl-snippet-get) | Get a single snippet |
| [x gl snippet file](#x-gl-snippet-file) | Returns the raw file content as plain text |
| [x gl snippet edit](#x-gl-snippet-edit) | Update an existing snippet |
| [x gl snippet rm](#x-gl-snippet-rm) | Delete an existing snippet |
| [x gl snippet public](#x-gl-snippet-public) | List all public snippets |


### x gl snippet list

List all snippets


- **Usage**:

```sh
x gl snippet list|ls
```

### x gl snippet add

Create a new snippet


- **Usage**:

```sh
x gl snippet add
```

### x gl snippet get

Get a single snippet


- **Usage**:

```sh
x gl snippet get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | ID of snippet to retrieve |


### x gl snippet file

Returns the raw file content as plain text


- **Usage**:

```sh
x gl snippet file|f <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | ID of snippet to retrieve |


### x gl snippet edit

Update an existing snippet


- **Usage**:

```sh
x gl snippet edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | ID of snippet to update |


### x gl snippet rm

Delete an existing snippet


- **Usage**:

```sh
x gl snippet rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | ID of snippet to delete |


### x gl snippet public

List all public snippets


- **Usage**:

```sh
x gl snippet public|p
```