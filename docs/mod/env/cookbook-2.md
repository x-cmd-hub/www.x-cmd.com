---
url: /mod/env/cookbook-2.md
---

# x env (2) - Managing and Upgrading Software Tools

## Upgrading Installed Software

`x env` simplifies software management. If you need to upgrade installed software tools to access new features or fix known issues, use the `x env upgrade` command.

For example, to upgrade `deno`:

```sh
x env upgrade deno
x env upgrade deno=v2.2.2
```

<!-- [image] x env upgrade output -->
![x env upgrade](/image/mod/env.2_1.webp)

## Viewing Globally Enabled Software Tools

For easy viewing of software tools installed using `x env use`, `x env ls` provides an interactive app by default in interactive environments.

```sh
x env ls
```

<!-- [image] Showing x env ls interactive app -->
![x env ls 1](/image/mod/env.2_2.webp)
<!-- [image] Showing x env ls next step shortcut menu -->
![x env ls 2](/image/mod/env.2_3.webp)

- Within the interactive app:
    - **Real-time Search:** Type keywords in the input box to quickly search for specific software tools.
    - **Shortcut Menu:** After selecting a software tool, press Enter to display a series of options, such as upgrading or deleting the software.

If you prefer a simple list view, use the following:

```sh
x env ls | cat
```

<!-- [image] Showing x env ls list view -->
![x env ls 3](/image/mod/env.2_4.webp)

This will output a line-by-line list, helping you quickly understand the software tools enabled in the global environment.

## Listing All Installed Software Tools

To view all installed software tools, regardless of whether they are enabled globally, use the `-i` option:

```sh
x env ls -i
```

---
[More] For further information about the env module, please visit the x-cmd website - x-cmd.com/mod/env
