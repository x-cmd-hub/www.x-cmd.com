---
url: /mod/asdf/cookbook-1.md
---

# x asdf - Master Multi-Version Environments with Ease

As a CLI enthusiast, have you ever struggled with managing different development language and tool versions across projects? Ruby, Node.js, Python, Java... Each project may have its own specific version requirements. Manual switching and configuration is not only tedious but also error-prone. Now, with `x asdf`, all of this becomes simple!

`asdf` itself is a powerful extensible version manager, and x-cmd's `asdf` module builds upon it with careful refinement and enhancement, aiming to provide you with a smoother, more intuitive command-line experience. Say goodbye to lengthy commands and complex configuration. Let `x asdf` become your capable assistant for managing development environments!

<Terminal demo="/mod/asdf.cn.json" size="large" />

## Interactive Exploration: Your Personal Software Manager

When you first run `x asdf`, it acts like an intelligent software manager. If `asdf` isn't installed on your system yet, `x-cmd` will thoughtfully ask and automatically download and install it for you.

```sh
x asdf
```

::: tip
If you just want to explore `x asdf` features, simply run `x asdf` to launch the interactive interface
:::

Once ready, `x asdf` presents you with a clean interactive interface. Here, you can easily browse all software supported by `asdf`, use fuzzy search to quickly locate the tools you need. Whether you want to install the latest Node.js or a specific Python version, just select with up/down arrows and press Enter. `x asdf` handles the subsequent installation and configuration for you.

![x asdf](/image/mod/asdf.1_1.webp)

This interactive interface frees you from memorizing tedious plugin names and version numbers. Manage your development tools as easily as browsing an app store.

## One-Click Ready: Easy Installation and Switching

Tired of the step-by-step operations of `plugin add`, `install`, `global`? The `use` command in `x asdf` combines all these steps into one! Want to install and globally use the latest version of `nodejs` on your system? Just one line:

```sh
x asdf use nodejs
```

`x asdf` automatically helps you:

1.  Add the `nodejs` plugin for `asdf`.
2.  Install the latest stable version of `nodejs`.
3.  Set the newly installed version as the global default.

::: tip
You can also specify a version number, like `x asdf use nodejs 18.17.0`
:::

The entire process flows smoothly, letting you focus on the code itself rather than environment configuration details.

## Clean Up: Uninstalling is Just as Simple

When a tool or version is no longer needed, cleanup can be just as simple. `x asdf` provides the `unuse` command, allowing you to uninstall specified software and its `asdf` plugin with one click. For example, to uninstall `nodejs` you installed earlier:

```sh
x asdf unuse nodejs
```

`x asdf` cleanly removes all installed versions of `nodejs` and deletes the related `asdf` plugin information. Keeping your development environment clean and organized has never been easier.

## Precise Control: Activate and Deactivate

`asdf` manages different versions of executables through the `shims` directory and environment variables. `x asdf` automatically activates `asdf` for you upon first use, meaning versions installed by `asdf` will be prioritized by the system.

But sometimes, you may want to temporarily disable `asdf` management and use system-default or otherwise installed tool versions. The `--deactivate` parameter comes in handy:

```sh
x asdf --deactivate
```

After executing this command, `asdf`'s `shims` path is removed from your `PATH` environment variable. Software installed by `asdf` will no longer be directly available in the current terminal session (unless you specify the full path). This provides more flexible environment control. When you need to re-enable `asdf`, simply run `x asdf --activate`.

---

`x asdf` is more than just a simple wrapper for `asdf`. Through its intelligent interactive interface and convenient `use` / `unuse` commands, it greatly simplifies the complexity of multi-version environment management. Whether you're an experienced developer or new to the command line, `x asdf` helps you manage your development tools more efficiently and elegantly. Open your terminal, type `x asdf`, and start your efficient development journey now!
