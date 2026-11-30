---
url: /mod/webtop/--cur.md
---
# x webtop --cur

The webtop configuration that manages the current session

## Examples

When setting up the current session to enable the webtop container, use the Ubuntu system environment by default

```sh
x webtop --cur os=ubuntu
```

List all current value in the session

```sh
x webtop --cur ls
```

## Usage

```sh
x webtop --cur|cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop --cur clear](#x-webtop-cur-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x webtop --cur ls](#x-webtop-cur-ls) | List all current value in the session |


### x webtop --cur clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x webtop --cur|cur clear
```

### x webtop --cur ls

List all current value in the session


- **Usage**:

```sh
x webtop --cur|cur ls
```