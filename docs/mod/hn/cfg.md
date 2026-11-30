---
url: /mod/hn/cfg.md
---
# x hn cfg

Manage config item like data storage time, data location, and proxy, etc

## Usage

```sh
x hn cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `story_timeout=` &#124; `index_timeout=` &#124; `datadir=` &#124; `proxy=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hn cfg clear](#x-hn-cfg-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x hn cfg cat](#x-hn-cfg-cat) | List all current value in the session |


### x hn cfg clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x hn cfg clear
```

### x hn cfg cat

List all current value in the session


- **Usage**:

```sh
x hn cfg cat
```