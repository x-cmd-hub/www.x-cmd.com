---
url: /mod/buse/cookbook-1.md
---

# Control Browser with Natural Language

`x buse` is an enhanced module for the [browser-use](https://github.com/browser-use/browser-use) project. Combining AI and command line, it lets you **drive the browser to complete tasks with just one natural language command**, such as opening web pages, searching content, taking screenshots, filling forms, and even navigating and clicking buttons.

::: tip
For first-time use, it's recommended to run `x buse --init` to configure default model and options
:::

## Prerequisites

Before using `x buse`, ensure these basic requirements are met:

::::ul
:::li Install `browser-use` and its dependencies
Including Python, playwright Chrome browser, etc. If `browser-use` is not locally available, `x buse` will automatically install it for you.
:::

:::li Have an AI model API Key
At least one available AI model API Key (such as OpenAI, Gemini, Grok, DeepSeek).
:::
::::

## Basic Usage

### Launch Interactive Console

```bash
x buse
```

Enter an interactive TUI interface and input natural language commands to control the browser directly, such as "Open OpenAI's official website and take a screenshot". The command will be parsed by the AI model, and Chrome will be driven via CDP to perform clicks, screenshots, and other actions.

### Initialize Configuration with `--init`

For first-time use, it's recommended to execute:

```bash
x buse --init
```

This command guides you to configure the default model, whether to use headless mode, and whether to enable MCP mode. After configuration, it saves to x-cmd's configuration system for subsequent use.

### Run Tasks with Specified AI Model

```bash
x buse --model gpt-4o
```

If no model is explicitly specified, the system reads the model configuration from settings, or defaults to `gemini-2.0-flash`.

You can also pass other model names via `--model` (provided you have configured the corresponding API key):

::::ul
:::li `gpt-4o`
OpenAI model
:::

:::li `gemini-pro` / `gemini-2.0-flash`
Google model
:::

:::li `deepseek-coder`
DeepSeek model
:::
::::

## Run Single Tasks Directly (Prompt Mode)

You can skip the interactive interface and write task commands directly in the command line:

```bash
x buse -p "Search for 'Python decorator usage' and screenshot the first page of results"
```

This will automatically:

::::ol
:::li Launch browser
:::

:::li Perform search
:::

:::li Find and screenshot search results
:::

:::li Save file to local directory
:::
::::

## Advanced Features

### Run Browser in Headless Mode

Use browser headless mode:

```bash
x buse --headless
```

::: tip
Headless mode is suitable for automation tasks, CI environments, or server script execution
:::

### Use MCP Mode for System Integration

MCP (Machine Command Protocol) mode exposes a JSON-RPC interface through standard input/output (stdin/stdout).

This allows `x buse` to be embedded into larger systems, such as:

::::ul
:::li Integration with backend services
:::

:::li Access to web control panels
:::

:::li Embedding into VS Code plugins or GUI frontends
:::
::::

Launch MCP mode:

```bash
x buse --mcp
```

You can send standard JSON-RPC requests from stdin, such as:

```json
{
  "method": "run",
  "params": {
    "prompt": "Open GitHub and take a screenshot"
  }
}
```

### Custom Browser Parameters

You can customize browser window size, user profile directory, and other options:

```bash
x buse --window-width 1280 --window-height 720
x buse --user-data-dir ~/.config/buse/chrome --profile-directory Default
```

Or connect to your existing Chrome instance (debug port needs to be enabled):

```bash
x buse --cdp-url http://localhost:9222
```

## Combine with Shell Scripts for Automation

Through the `x buse -p` format, you can easily embed it into bash scripts:

```bash
#!/bin/bash

keyword="$1"

x buse -p "Search for $keyword and screenshot the first result"
```

After saving as `screenshot.sh`, run:

```bash
chmod +x screenshot.sh
./screenshot.sh "linux command cheat sheet"
```

## Configuration Management and Model API Keys

You can set API keys for each model separately:

```bash
x openai --cur set apikey=sk-xxx
x gemini --cur set apikey=xxx
x grok --cur set apikey=xxx
x deepseek --cur set apikey=xxx
```

View current settings:

```bash
x buse --cur
```

Modify default model:

```bash
x buse --cfg set model=gpt-4o
```

## FAQ and Troubleshooting

::::ul
:::li Missing API Key prompt?
Confirm whether you've set `OPENAI_API_KEY` environment variable, or configured the key via `x xxx --cfg set apikey`.
:::

:::li Cannot screenshot or click?
It may be due to incomplete page loading or CDP call failure. Try running in non-headless mode to observe:

```bash
x buse --headless
```
:::
::::

