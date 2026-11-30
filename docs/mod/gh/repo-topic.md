---
url: /mod/gh/repo-topic.md
---
# x gh repo topic

repo topics management

## Examples

List all repo topics of x-cmd/x-cmd

```sh
x gh repo topic add -r user/x-cmd bug
```

Add repo topics called bug for x-cmd repo

```sh
x gh repo topic ls -r x-cmd/x-cmd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo topic ls](#x-gh-repo-topic-ls) | List all repo topics |
| [x gh repo topic add](#x-gh-repo-topic-add) | Add repo topics |
| [x gh repo topic replace](#x-gh-repo-topic-replace) | Replace all repo topics |


### x gh repo topic ls

List all repo topics


- **Usage**:

```sh
x gh repo topic ls
```

### x gh repo topic add

Add repo topics


- **Usage**:

```sh
x gh repo topic add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The topics to add to the repository.(separated by ,) |


### x gh repo topic replace

Replace all repo topics


- **Usage**:

```sh
x gh repo topic replace <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The topics to replace to the repository.(separated by ,) |
