---
url: /mod/scoop/cookbook-1.md
---

# x scoop - Enhanced Scoop User Experience

## Introduction

`x scoop` is an enhanced Windows package management tool based on Scoop. Scoop itself is a powerful package manager, similar to apt or yum on Linux, but `x scoop` improves upon it to make it more user-friendly and efficient.

## Key Features

::::ul
:::li Automatic Download
`x scoop` simplifies Scoop's installation, update, and uninstallation processes without switching between different terminals
:::

:::li Efficiency Boost
Integrates `scoop-search`, significantly improving software search speed and greatly enhancing user experience
:::

:::li Mirror Configuration
One-click setup for domestic mirrors (e.g., Gitee) to accelerate download speeds, especially for users in mainland China
:::

:::li Powerful Completion
Provides intelligent command completion for quick command input
:::

:::li Proxy Support
Easily configure and use network proxies to bypass network restrictions
:::

:::li Multi-functional Extensions
Provides rich subcommands, such as `x scoop qs` (quick search), `x scoop ls` (list installed apps), `x scoop config` (configuration management), etc.
:::

:::li DuckDuckGo Search Integration
Conveniently use DuckDuckGo to search for Scoop-related materials
:::

:::li AI-Assisted Search
Combines with the AI module to summarize and filter search results, providing more precise information
:::
::::

## Quick Start

### Installation

First, you need to install Scoop. For specific installation instructions, please refer to Scoop's official documentation. After installation, you can start using `x scoop`.

### Basic Usage

Here are some commonly used `x scoop` commands:

::::ul
:::li Install Software
`x scoop install <package>` e.g.: `x scoop install 7zip`
:::

:::li Update Software
`x scoop update <package>` or `x scoop update` to update all software
:::

:::li Uninstall Software
`x scoop uninstall <package>`
:::

:::li List Installed Software
`x scoop ls` or `x scoop list`
:::

:::li Search Software
`x scoop search <keyword>` or use the faster `x scoop qs <keyword>`
:::

:::li View Software Information
`x scoop info <package>`
:::

:::li List All Installable Software
`x scoop la`
:::

:::li Manage Mirrors
`x scoop mirror set gitee` (set Gitee mirror)
:::

:::li Configure Proxy
`x scoop config proxy http://your_proxy:port`
:::

:::li Enable/Disable aria2
`x scoop aria2 enable`/`x scoop aria2 disable`
:::

:::li Use DuckDuckGo Search
`x scoop : <keyword>` (e.g.: `x scoop : 7zip`)
:::

:::li Use AI-Assisted Search
`x scoop :: <keyword>` (e.g.: `x scoop :: bucket`)
:::
::::

### Advanced Usage

#### Using Configuration Files

`x scoop` supports configuration files. You can manage configurations through the `x scoop config` command, such as setting proxies, mirrors, etc.

#### Using Different Buckets

Scoop supports multiple Buckets (software sources). You can add new Buckets via `x scoop bucket add <bucket>`, then install software from the new Bucket. For example: `x scoop bucket add extras`

#### Execute Native Scoop Commands

If you need to execute native Scoop commands, you can use `x scoop -- <scoop command>`. For example: `x scoop -- bucket list`

## Examples

::::ul
:::li Install 7zip using Gitee Mirror
```bash
x scoop mirror set gitee
x scoop install 7zip
```
:::

:::li Install Software Using Proxy
```bash
x scoop config proxy http://127.0.0.1:1080
x scoop install git
```
:::

:::li Quick Search for VSCode
```bash
x scoop qs vscode
```
:::

:::li Use DuckDuckGo to Search Scoop Buckets
```bash
x scoop : bucket
```
:::

:::li Use AI to Summarize Scoop Buckets Information
```bash
x scoop :: bucket
```
:::
::::

## Summary

`x scoop` greatly simplifies Scoop usage and provides many additional features, improving efficiency and user experience. Whether you're a beginner or an experienced user, you can benefit from it. For more information, please visit [x-cmd official website](https://x-cmd.com).
