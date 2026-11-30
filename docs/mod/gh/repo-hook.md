---
url: /mod/gh/repo-hook.md
---
# x gh repo hook

repo webhooks management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo hook ls](#x-gh-repo-hook-ls) | List repo webhook |
| [x gh repo hook create](#x-gh-repo-hook-create) | Create repo webhook |
| [x gh repo hook edit](#x-gh-repo-hook-edit) | Edit repo webhook configure |
| [x gh repo hook info](#x-gh-repo-hook-info) | Show repo webhook detailed information |
| [x gh repo hook rm](#x-gh-repo-hook-rm) | Remove repo webhook |


### x gh repo hook ls

List repo webhook


- **Usage**:

```sh
x gh repo hook ls
```

### x gh repo hook create

Create repo webhook



::: tip
events: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Usage**:

```sh
x gh repo hook create
```

### x gh repo hook edit

Edit repo webhook configure



::: tip
events: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Usage**:

```sh
x gh repo hook edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID (obtain by `x gh repo hook ls`) |


### x gh repo hook info

Show repo webhook detailed information


- **Usage**:

```sh
x gh repo hook info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID (obtain by `x gh repo hook ls`) |


### x gh repo hook rm

Remove repo webhook


- **Usage**:

```sh
x gh repo hook rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID (obtain by `x gh repo hook ls`) |
