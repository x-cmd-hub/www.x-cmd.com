---
url: /mod/pixi/cookbook-1.md
---

# x pixi - Easily Master Pixi, the Cross-Platform Package Management Tool

For command-line enthusiasts pursuing efficiency and cross-platform consistency, `pixi` is an excellent tool based on the powerful conda ecosystem. The `x pixi` module goes even further, aiming to provide you with a smoother, smarter `pixi` experience. It not only automatically handles `pixi` installation and activation but also optimizes the download experience for users in China, introducing convenient commands like `la`, `use`, etc., making package management and environment configuration simpler than ever.

<Terminal demo="/mod/pixi.en.json" size="large" />

## First Time Running? `x pixi` Handles Everything for You!

Forget tedious installation steps! When you first run `x pixi` related commands, it will automatically detect your environment. If `pixi` is not yet installed, `x pixi` will download, install, and activate it for you. For users in mainland China, it will also intelligently select the faster Codeberg mirror source, saying goodbye to download wait times.

::: tip
If you just want to explore the world of `pixi`, run `x pixi` directly to start the interactive interface
:::

If you just want to explore the world of `pixi`, simply run:

```sh
x pixi
```

This will launch an interactive interface (based on `fzf`), allowing you to:

1.  **Fuzzy search** through the massive number of packages supported by `pixi`.
2.  **Real-time preview** of package details.
3.  **Quickly select** next steps, such as viewing details, temporary run, global install, etc.

**(Illustration: The fzf interactive search and preview interface launched by `x pixi`)**

This interactive browser is an excellent entry point for discovering new tools and learning about package details.

## Package Management: `use` and `unuse`

`x pixi` introduces x-cmd style `use` and `unuse` commands, allowing you to more intuitively manage software packages installed globally through `pixi` (these packages are usually located in the `~/.pixi/bin` directory).

**Install Tools:**

Want to install the `fish` shell in your user environment? Simply:

```sh
x pixi use fish
```

This is equivalent to running `pixi global install fish`. You can also install multiple packages at once:

```sh
x pixi use fish jq  # Install fish and jq simultaneously
```

**View Installed Tools:**

Want to see which `pixi` packages you have installed globally?

```sh
x pixi use ls
```

This will list all globally installed packages and their dependencies, equivalent to `pixi global ls`.

**Uninstall Tools:**

No longer need `fish`?

```sh
x pixi unuse fish
```

Or use the `use rm` subcommand:

```sh
x pixi use rm fish
```

Both methods are equivalent to `pixi global uninstall fish`, removing it from your global environment.

## Environment Activation Control: `--activate` and `--deactivate`

`x pixi` performs "activation" after installation by default, meaning it will add `pixi`'s `bin` directory (usually `~/.pixi/bin`) to your `PATH` environment variable, allowing you to directly run commands installed via `pixi global install` from anywhere.

::: warning
If you want new terminal windows to no longer automatically load the `pixi` environment (e.g., to avoid potential command conflicts), you can use the following command
:::

If you want new terminal windows to no longer automatically load the `pixi` environment (e.g., to avoid potential command conflicts), you can use:

```sh
x pixi --deactivate
```

After execution, newly launched Shells will not include `pixi`'s path, and globally installed `pixi` tools will no longer be directly runnable.

Need to re-enable? Run `x pixi --activate`.

`x pixi` combines the powerful features of `pixi` with x-cmd's philosophy of convenience, providing a seamless, efficient, and user-friendly package management solution. Whether you're new to `pixi` or looking to optimize your existing workflow, `x pixi` is worth a try.
