---
url: /mod/aur.md
---
# x aur

`x aur` is an AUR helper tool designed for Arch Linux users. It combines with fzf to provide a smooth interactive UI, allowing users to intuitively filter and select packages.

Additionally, it offers features to view popular package rankings (top) and analyze package popularity (stat), helping users quickly locate high-quality and popular applications in the AUR.

## Examples

Interactively search and view package lists using fzf, equivalent to 'x aur fz'

```sh
x aur
```

View the details of the 'x-cmd' package

```sh
x aur info x-cmd
```

View the top 200 most popular applications in AUR

```sh
x aur top 200
```

List packages in TSV (Tab-Separated Values) format

```sh
x aur ls --csv
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x aur fz](/mod/aur/fz.md) | Interactively search and view package lists using fzf |
| [x aur info](/mod/aur/info.md) | View detailed information about a package |
| [x aur ls](/mod/aur/ls.md) | View package list |
| [x aur top](/mod/aur/top.md) | List the most popular packages (displays 1000 by default) |
| [x aur update](/mod/aur/update.md) | Update AUR package list |
| [x aur stat](/mod/aur/stat.md) | Analyze and display the distribution of AUR package popularity by intervals, including the most popular value and the number of packages within each interval |
