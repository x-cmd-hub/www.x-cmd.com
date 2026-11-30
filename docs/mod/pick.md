---
url: /mod/pick.md
---
# x pick

Create interactive option-based picklists in the terminal


::: tip
Sometimes you need to specify the loading function command through `___X_CMD_PICK_SHBIN_CODE` in zsh environment
:::


## Examples

Stats file information and creates an interactive selection list in the terminal based on the counted content

```sh
stat `ls | x pick`
```

Enumerates the contents of the "$___X_CMD_ROOT_MOD" file directory and creates an interactive selection list in the terminal based on the enumerated contents

```sh
x pick ls "$___X_CMD_ROOT_MOD"
```

Create an interactive selection list in the terminal based on the enumeration, and you can select up to two items.Use the [Tab] key to select or deselect

```sh
ls | x pick --limit 2
```

Create an interactive picklist in the terminal that is presented as two columns based on the columns of the enumerated content

```sh
ls | x pick --col 2
```

Get the data list in the ___X_CMD_PICK_DATA variable

```sh
___X_CMD_PICK_DATA="$(ls)"; x pick
```

## Usage

```sh
x pick
```