---
url: /mod/shodan/notifier.md
---
# x shodan notifier

notifier Management

## Examples

List notifier with interactive UI

```sh
x shodan notifier ls
```

List notifier with terminal UI

```sh
x shodan notifier ll
```

Find default notifier

```sh
x shodan notifier info default
```

Remove notifier

```sh
x shodan notifier rm <notifier ID>
```

List all available contact methods

```sh
x shodan notifier provider
```

Add a new notifier with contact method as email, description as x-cmd, and sending to email address as x-cmd@x-cmd.com.

```sh
x shodan notifier create --provider email --description "offical email" -- x-cmd@x-cmd.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan notifier ls](#x-shodan-notifier-ls) | List notifier with interactive UI |
| [x shodan notifier ll](#x-shodan-notifier-ll) | List notifier with terminal UI |
| [x shodan notifier info](#x-shodan-notifier-info) | Find management information based on ID |
| [x shodan notifier rm](#x-shodan-notifier-rm) | Remove notifier |
| [x shodan notifier create](#x-shodan-notifier-create) | Add notifier |
| [x shodan notifier edit](#x-shodan-notifier-edit) | Edit notifier |
| [x shodan notifier provider](#x-shodan-notifier-provider) | List all available contact methods |


### x shodan notifier ls

List notifier with interactive UI


- **Usage**:

```sh
x shodan notifier ls
```

### x shodan notifier ll

List notifier with terminal UI


- **Usage**:

```sh
x shodan notifier ll
```

### x shodan notifier info

Find management information based on ID


- **Usage**:

```sh
x shodan notifier info
```

### x shodan notifier rm

Remove notifier


- **Usage**:

```sh
x shodan notifier rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Notifier ID |


### x shodan notifier create

Add notifier


- **Usage**:

```sh
x shodan notifier create [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-p`, `--provider` |  | Notification method |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-d`, `--description` | description |
| `--` | Contact address |


### x shodan notifier edit

Edit notifier


- **Usage**:

```sh
x shodan notifier edit|ed
```

### x shodan notifier provider

List all available contact methods


- **Usage**:

```sh
x shodan notifier provider
```