---
url: /mod/pkgx/cookbook-1.md
---

# x pkgx - Say Goodbye to Tedious Installations, Run Your Tools Instantly

Tired of configuring development environments and installing dependencies? Worried about version conflicts across different projects? The `x pkgx` module brings you a brand new experience! Built on top of the powerful `pkgx` ([pkgx.dev](https://pkgx.dev)), it allows you to fetch and run thousands of open-source tools without any prior installation or configuration. Imagine launching any tool you need with a single command—like magic!

## Interactive Exploration: Your Portable Toolkit

Want to know what amazing tools `pkgx` supports? Simply type in your terminal:

```sh
x pkgx
```

::: tip
This launches an interactive interface (equivalent to running `x pkgx ls`), listing all available packages
:::

This launches an interactive interface listing all available packages. You can easily browse and search, just like shopping for tools in an app store. Say goodbye to endless web searches—`x pkgx` brings the entire open-source tool world to your fingertips!

![x pkgx](/image/mod/pkgx.1_1.webp)

![x pkgx](/image/mod/pkgx.1_2.webp)

## Instant Execution: Direct Command Access, No Waiting

The coolest thing about `pkgx` is "instant execution." Suppose you want to use the `bun` JavaScript runtime to execute a snippet of code, but you haven't installed it. No problem! With `x pkgx`, you can do this:

```sh
x pkgx bun --eval 'console.log("hello world")'
```

::: info
x pkgx automatically prepares the bun runtime environment on-demand in the background, then executes your specified command
:::

See that? `x pkgx` automatically prepares the `bun` runtime environment on-demand in the background, then executes your command `bun --eval '...'`. The entire process requires no manual downloading, installation, or environment variable configuration. Use it and go, leaving no trace—keeping your system clean and tidy. This is perfect for quick testing, running scripts, or using specific tool versions across different projects!

## Dynamic Environment: On-Demand Loading, Add as Needed

Sometimes, you might need to temporarily use all commands of a tool in your current Shell session, not just run a single command. For example, you want to freely use the powerful fuzzy search tool `fzf` in your current terminal. `x pkgx` handles this easily:

```sh
eval "$(x pkgx +fzf)"
```

After executing this command, `pkgx` cleverly adds `fzf` to your current Shell environment. Now you can directly type `fzf` commands and use all its features, as if you had it installed on your system. When you close this Shell or open a new one, this temporary environment enhancement disappears without making permanent changes to your system. This "on-demand loading" approach is both flexible and secure.

::: tip
Use `eval "$(x pkgx +fzf)"` to temporarily add tools to your current Shell environment
:::

---

The `x pkgx` module opens the door to a new world of convenient and efficient tool usage. Whether it's interactive exploration, instant execution, dynamic environment enhancement, or seamless integration with native commands, it aims to simplify your development workflow and let you focus on what truly matters—creating! Try `x pkgx` now and experience the future of command-line tools!
