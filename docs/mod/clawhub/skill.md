---
url: /mod/clawhub/skill.md
---
# x clawhub skill

Skill management (search/get/publish/delete/transfer)

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x clawhub skill explore](#x-clawhub-skill-explore) | Browse newest skills |
| [x clawhub skill search](#x-clawhub-skill-search) | Search ClawHub skill marketplace |
| [x clawhub skill get](#x-clawhub-skill-get) | View skill details |
| [x clawhub skill versions](#x-clawhub-skill-versions) | List all versions of a skill |
| [x clawhub skill version](#x-clawhub-skill-version) | View specific version details |
| [x clawhub skill scan](#x-clawhub-skill-scan) | Get skill security scan results |
| [x clawhub skill file](#x-clawhub-skill-file) | Get a file from a skill |
| [x clawhub skill moderate](#x-clawhub-skill-moderate) | Get skill moderation status |
| [x clawhub skill publish](#x-clawhub-skill-publish) | Publish a skill package (login required) |
| [x clawhub skill delete](#x-clawhub-skill-delete) | Delete/restore a skill (login required) |
| [x clawhub skill rename](#x-clawhub-skill-rename) | Rename skill slug (login required) |
| [x clawhub skill merge](#x-clawhub-skill-merge) | Merge two skills (login required) |
| [x clawhub skill transfer](#x-clawhub-skill-transfer) | Skill ownership transfer management (login required) |


### x clawhub skill explore

Browse newest skills


- **Usage**:

```sh
x clawhub skill explore [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--limit`, `-n` | Number of results (1-200, default: 25) |
| `--sort` | Sort order (default: newest) |
| `--cursor` | Pagination cursor |
| `--non-suspicious-only` | Only return reviewed skills |
| `--json` | Output in JSON format |


### x clawhub skill search

Search ClawHub skill marketplace


- **Usage**:

```sh
x clawhub skill search [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Search query |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--highlighted-only` | Only return highlighted/recommended skills |
| `--non-suspicious-only` | Only return reviewed skills |


### x clawhub skill get

View skill details


- **Usage**:

```sh
x clawhub skill get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |


### x clawhub skill versions

List all versions of a skill


- **Usage**:

```sh
x clawhub skill versions [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--limit`, `-n` | Items per page |
| `--cursor` | Pagination cursor |


### x clawhub skill version

View specific version details


- **Usage**:

```sh
x clawhub skill version <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |
| `#2` | Version string |


### x clawhub skill scan

Get skill security scan results


- **Usage**:

```sh
x clawhub skill scan [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--version` | Specify version |
| `--tag` | Specify tag |


### x clawhub skill file

Get a file from a skill


- **Usage**:

```sh
x clawhub skill file [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--filepath` | File path |
| `--version` | Specify version |
| `--tag` | Specify tag |


### x clawhub skill moderate

Get skill moderation status


- **Usage**:

```sh
x clawhub skill moderate <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |


### x clawhub skill publish

Publish a skill package (login required)


- **Usage**:

```sh
x clawhub skill publish [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--slug` | Skill slug |
| `--version` | Version string |
| `--archive` | Archive file path |


### x clawhub skill delete

Delete/restore a skill (login required)


- **Usage**:

```sh
x clawhub skill delete|undelete <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |


### x clawhub skill rename

Rename skill slug (login required)


- **Usage**:

```sh
x clawhub skill rename <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Current slug |
| `#2` | New slug |


### x clawhub skill merge

Merge two skills (login required)


- **Usage**:

```sh
x clawhub skill merge <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target skill slug |
| `#2` | Source skill slug |


### x clawhub skill transfer

Skill ownership transfer management (login required)


- **Examples**:

Initiate skill transfer

```sh
x clawhub skill transfer init my-skill target-user
```

Accept skill transfer

```sh
x clawhub skill transfer accept my-skill
```

View incoming transfers

```sh
x clawhub skill transfer incoming
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x clawhub skill transfer init](#x-clawhub-skill-transfer-init) | Initiate skill ownership transfer |
| [x clawhub skill transfer accept](#x-clawhub-skill-transfer-accept) | Accept skill transfer |
| [x clawhub skill transfer reject](#x-clawhub-skill-transfer-reject) | Reject skill transfer |
| [x clawhub skill transfer cancel](#x-clawhub-skill-transfer-cancel) | Cancel skill transfer |
| [x clawhub skill transfer incoming](#x-clawhub-skill-transfer-incoming) | List incoming transfers |
| [x clawhub skill transfer outgoing](#x-clawhub-skill-transfer-outgoing) | List outgoing transfers |


### x clawhub skill transfer init

Initiate skill ownership transfer


- **Usage**:

```sh
x clawhub skill transfer init|start <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |
| `#2` | Target username |


### x clawhub skill transfer accept

Accept skill transfer


- **Usage**:

```sh
x clawhub skill transfer accept <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |


### x clawhub skill transfer reject

Reject skill transfer


- **Usage**:

```sh
x clawhub skill transfer reject <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |


### x clawhub skill transfer cancel

Cancel skill transfer


- **Usage**:

```sh
x clawhub skill transfer cancel <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill slug |


### x clawhub skill transfer incoming

List incoming transfers


- **Usage**:

```sh
x clawhub skill transfer incoming
```

### x clawhub skill transfer outgoing

List outgoing transfers


- **Usage**:

```sh
x clawhub skill transfer outgoing
```