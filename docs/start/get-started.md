---
url: /start/get-started.md
---

# Getting Started 🚀

Welcome to **X-CMD**!
X-CMD is a compact yet powerful **command-line toolset**:

::::ul
:::li 🧩 Built-in Modules
**100+ x-cmd functional modules** covering file management, network tools, development assistance, and more
:::
:::li 📦 Package Manager
Built-in package manager with **500+ tools**, no root required
:::
:::li ☁️ AI Support
Integrated **cloud services and AI modules** for one-click access to large language models
:::
::::

## Three Steps to Get Started

:::::ol
::::li Step 1 · Install X-CMD

Run the following command in your terminal:

```sh
eval "$(curl https://get.x-cmd.com)"
```

The installation automatically:
- ✅ Downloads and installs to `~/.x-cmd.root`
- ✅ Creates necessary directories
- ✅ Updates `rc file` (e.g., `~/.bashrc`) to load the `x` command

:::tip After installation
Start using the `x` command directly, for example:
`x ip` · `x ping` · `x theme` · `x openai`
:::

👉 For more installation methods, see [Installation Guide](/start/.md), [x-install Getting Started](/install/get-started.md)
::::

::::li Step 2 · Auto-Completion

X-CMD comes with auto-completion by default:
- Press <kbd>Tab</kbd> to complete commands and options
- Automatically adapts to Chinese/English prompts
- Resources update with X-CMD

Manually update completion resources:

```sh
x advise man update
```
::::

::::li Step 3 · Master the Command Line

**🎨 Beautify Your Terminal** Try 130+ prompt themes:

```sh
x theme use dracula
```

**🌐 Test Network** More intuitive `ping` output:

```sh
x ping bing.com
```

**📦 Install Tools** Install Python without root:

```sh
x env use python
```

**🤖 Use AI** Invoke Gemini / OpenAI / DeepSeek / Grok / Ollama and other LLMs:

```sh
# Interactive initialization
x chat --init

# Send requests to LLM
@ "How to set up persistent MySQL in Docker?"
```
::::
:::::

## Update and Uninstall

::::ul
:::li Update X-CMD
```sh
x upgrade
```
:::
:::li Uninstall X-CMD
```sh
x uninstall self
```
:::
::::

## Next Steps

💡 **Explore More**:

::::ul
:::li [Module Search](/mod/.md)
Browse 100+ functional modules, combine them like building blocks
:::
:::li [x-cmd Package Search](/pkg/.md)
Discover 500+ security-verified binary tools
:::
:::li [Install Command Search](/install/.md)
Collection of installation methods for system package managers and third-party tools
:::
::::

## FAQ

:::details Conflict with Carapace {open}

**Conflict**: Carapace's built-in `x` command completion overrides x-cmd's own completion.

**Solution**: In `~/.zshrc`, `~/.bashrc`, or `elvish.rc`, ensure x-cmd loads after carapace.

More info: `x advise addon -h` and `x advise autoload -h`
:::

:::details Conflict with Zinit Plugin {open}

**Conflict**: Zinit includes a plugin named `x` for file extraction, conflicting with x-cmd.

**Solution**:
1. Disable Zinit's `x` plugin
2. Rename Zinit's `x` plugin
3. In `~/.zshrc`, ensure x-cmd loads after `zinit`

**Future Plans**: We are exploring allowing users to customize x-cmd aliases, but this requires significant effort and will take time.
:::

:::details Conflict with X.org/Xquartz's `X` Command {open}

**Conflict**: On macOS and other case-insensitive filesystems, `X.org/Xquartz`'s `X` command can be invoked via lowercase `x`, potentially conflicting with x-cmd.

**Impact Assessment**: Usually minimal. x-cmd's executable is named `x-cmd`; without the x-cmd environment loaded, calling `X` points to `X.org`. Only when scripts explicitly use lowercase `x` and the x-cmd environment is loaded might x-cmd be called unexpectedly.

**Solution**: Use the more explicit `Xquartz` command in scripts. (`X` is actually a symlink to `Xquartz`.)
:::
