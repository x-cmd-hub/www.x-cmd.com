---
url: /mod/hub/login.md
---
# x hub login

Login/register account


::: tip AI Agent login flow:
1. Execute `x hub login`
2. Read the URL=xxx from the output
3. Send the URL to the user, ask them to open it in a browser and complete authorization (no need for the user to confirm, the program polls automatically)
4. Wait for STATUS=success in the output, which means login succeeded

If polling times out or is interrupted (STATUS=timeout), run

`x hub login verify` after the user completes authorization to re-check:

STATUS=success means login succeeded, STATUS=pending means the browser

authorization has not been completed yet.
:::


## Examples

Login/register account, AI agents can run this directly

```sh
x hub login
```

Login with GitHub

```sh
x hub login github
```

Login with email

```sh
x hub login email <email>
```

Login with WeChat, set expiration (e.g., 1d, 7d)

```sh
x hub login --expire <duration> wechat
```

Email login with custom expiration and region

```sh
x hub login --expire <duration> --region <region> email <email>
```

Manually check if login completed (re-check after auto-poll exits)

```sh
x hub login verify
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub login wxqr](#x-hub-login-wxqr) | WeChat QR code login |
| [x hub login wechat](#x-hub-login-wechat) | WeChat login via web page |
| [x hub login github](#x-hub-login-github) | GitHub login via web page |
| [x hub login email](#x-hub-login-email) | Email login (requires binding email first) |
| [x hub login verify](#x-hub-login-verify) | Manually check if login completed (use after auto-poll exits) |


### x hub login wxqr

WeChat QR code login


- **Usage**:

```sh
x hub login wxqr
```

### x hub login wechat

WeChat login via web page


- **Usage**:

```sh
x hub login wechat
```

### x hub login github

GitHub login via web page


- **Usage**:

```sh
x hub login github
```

### x hub login email

Email login (requires binding email first)


- **Usage**:

```sh
x hub login email
```

### x hub login verify

Manually check if login completed (use after auto-poll exits)


- **Usage**:

```sh
x hub login verify <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Login ticket (optional, defaults to the ticket from the last poll) |
