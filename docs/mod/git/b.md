---
url: /mod/git/b.md
---
# x git b

enhance branch manager

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x git b ls](#x-git-b-ls) | List branches |
| [x git b mv](#x-git-b-mv) | Rename branch |
| [x git b cp](#x-git-b-cp) | Copy branch |
| [x git b rm](#x-git-b-rm) | Remove branch |
| [x git b desc](#x-git-b-desc) | Show branch description |
| [x git b map](#x-git-b-map) | Select collective branch action |


### x git b ls

List branches


- **Usage**:

```sh
x git b|branch ls
```

### x git b mv

Rename branch


- **Usage**:

```sh
x git b|branch mv <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | old branch name |
| `#2` | new branch name |


### x git b cp

Copy branch


- **Usage**:

```sh
x git b|branch cp <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | base branch name |
| `#2` | new branch name |


### x git b rm

Remove branch


- **Usage**:

```sh
x git b|branch rm <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | branch name |


### x git b desc

Show branch description


- **Usage**:

```sh
x git b|branch desc <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` |  |


### x git b map

Select collective branch action


- **Usage**:

```sh
x git b|branch map <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | remote name |
| `#2` | action code |
