---
url: /mod/gl/group.md
---
# x gl group

groups management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl group ls](#x-gl-group-ls) | List all groups |
| [x gl group info](#x-gl-group-info) | Show group information |
| [x gl group create](#x-gl-group-create) | Create group |
| [x gl group edit](#x-gl-group-edit) | Update group |
| [x gl group rm](#x-gl-group-rm) | Remove group |
| [x gl group member](#x-gl-group-member) | group member management |
| [x gl group repo](#x-gl-group-repo) | group repo management |
| [x gl group mr](#x-gl-group-mr) | List group merge request |
| [x gl group variable](#x-gl-group-variable) | group variable management |


### x gl group ls

List all groups


- **Usage**:

```sh
x gl group ls
```

### x gl group info

Show group information


- **Usage**:

```sh
x gl group info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;group_path&gt; or .id=&lt;group_id&gt; |


### x gl group create

Create group


- **Usage**:

```sh
x gl group create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The name of the group |


### x gl group edit

Update group


- **Usage**:

```sh
x gl group edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;group_path&gt; or .id=&lt;group_id&gt; |


### x gl group rm

Remove group


- **Usage**:

```sh
x gl group rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;group_path&gt; or .id=&lt;group_id&gt; |


### x gl group member

group member management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl group member ls](#x-gl-group-member-ls) | List group member |
| [x gl group member info](#x-gl-group-member-info) | Show groups member user info |
| [x gl group member add](#x-gl-group-member-add) | Add group member |
| [x gl group member edit](#x-gl-group-member-edit) | Update group member |
| [x gl group member rm](#x-gl-group-member-rm) | Remove group member |


### x gl group member ls

List group member


- **Usage**:

```sh
x gl group member ls
```

### x gl group member info

Show groups member user info


- **Usage**:

```sh
x gl group member info <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; or .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member add

Add group member


- **Usage**:

```sh
x gl group member add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; or .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member edit

Update group member


- **Usage**:

```sh
x gl group member edit|ed <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; or .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member rm

Remove group member


- **Usage**:

```sh
x gl group member rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; or .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group repo

group repo management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl group repo ls](#x-gl-group-repo-ls) | List all groups |


### x gl group repo ls

List all groups


- **Usage**:

```sh
x gl group repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The ID or group path |


### x gl group mr

List group merge request


- **Usage**:

```sh
x gl group mr
```

### x gl group variable

group variable management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl group variable ls](#x-gl-group-variable-ls) | List groups variable |
| [x gl group variable info](#x-gl-group-variable-info) | Show groups variable info |
| [x gl group variable create](#x-gl-group-variable-create) | Create groups variable |
| [x gl group variable edit](#x-gl-group-variable-edit) | Update groups variable |
| [x gl group variable rm](#x-gl-group-variable-rm) | Remove groups variable |


### x gl group variable ls

List groups variable


- **Usage**:

```sh
x gl group variable ls
```

### x gl group variable info

Show groups variable info


- **Usage**:

```sh
x gl group variable info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The key of a variable |


### x gl group variable create

Create groups variable


- **Usage**:

```sh
x gl group variable create
```

### x gl group variable edit

Update groups variable


- **Usage**:

```sh
x gl group variable edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The key of a variable |


### x gl group variable rm

Remove groups variable


- **Usage**:

```sh
x gl group variable rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The key of a variable |
