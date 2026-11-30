---
url: /mod/feishu/login.md
---
# x feishu login

Login to create a Feishu bot via QR code scan


::: tip Feishu Bot Login (x feishu login)
Use case: Create a Feishu intelligent bot by scanning a QR code with the Feishu App

This command retrieves app_id and app_secret and automatically saves them to the config

After successful login, you can directly use the intelligent bot features



Auto-detect runtime environment:

  Interactive terminal - Blocking mode, waits for QR scan and saves config

  Non-terminal (Agent/piped) - Non-blocking mode, returns QR code and session immediately



Agent workflow:
  1. x feishu login          - Get QR code
  2. x feishu login --check   - Check status, saves config on successful scan
:::


## Examples

Scan QR code to login and create Feishu bot

```sh
x feishu login
```

Check login status (agent mode)

```sh
x feishu login --check
```

## Usage

```sh
x feishu login
```