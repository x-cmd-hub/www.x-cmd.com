---
url: /mod/openclaw.md
---
# x openclaw

OpenClaw is a personal AI assistant that runs locally on your own device.

This module provides one-click environment initialization, supporting automatic detection and installation of OpenClaw and its latest dependencies.

Project: https://github.com/openclaw/openclaw

## Examples

Install OpenClaw and all required dependencies for the latest version.

```sh
x openclaw --install
```

Configure OpenClaw to integrate with WXwork

```sh
x openclaw --setup qywx
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openclaw --install](/mod/openclaw/--install.md) | Install OpenClaw and its latest environment dependencies. |
| [x openclaw --uninstall](/mod/openclaw/--uninstall.md) | Uninstall OpenClaw, including binary files, gateway service, configuration files, and workspace. |
| [x openclaw --setup](/mod/openclaw/--setup.md) | Quickly configure OpenClaw's models, chat software, etc. |
| [x openclaw service](/mod/openclaw/service.md) | Manage Gateway Service |
