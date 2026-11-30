---
url: /mod/hub/account.md
---
# x hub account

Account management — view info, rename, bind, upgrade plan

## Examples

View account info (name, region, email, plan, storage usage)

```sh
x hub account info
```

Login/register account

```sh
x hub account login
```

Login with email

```sh
x hub account login email <email>
```

Rename account

```sh
x hub account rename <new_name>
```

Bind email

```sh
x hub account bind email <email>
```

Upgrade account plan

```sh
x hub account upgrade --plan <plan>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | Login/register account, auto-register if not exists |
| [x hub account logout](#x-hub-account-logout) | Logout account, clear local token and keys |
| [x hub account info](#x-hub-account-info) | View account info (name, region, email, plan) and cloud storage usage |
| [x hub account rename](#x-hub-account-rename) | Rename account |
| [x hub account upgrade](#x-hub-account-upgrade) | Upgrade account plan (starter / pro, monthly or yearly) |
| [x hub account bind](#x-hub-account-bind) | Bind email, enables email login after binding |
| [x hub account delete](#x-hub-account-delete) | Delete account (irreversible) |


### x hub account login

Login/register account, auto-register if not exists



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


- **Examples**:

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

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | WeChat QR code login |
| [x hub account login wechat](#x-hub-account-login-wechat) | WeChat login via web page |
| [x hub account login github](#x-hub-account-login-github) | GitHub login via web page |
| [x hub account login email](#x-hub-account-login-email) | Email login (requires binding email first) |
| [x hub account login verify](#x-hub-account-login-verify) | Manually check if login completed (use after auto-poll exits) |


### x hub account login wxqr

WeChat QR code login


- **Usage**:

```sh
x hub account login wxqr
```

### x hub account login wechat

WeChat login via web page


- **Usage**:

```sh
x hub account login wechat
```

### x hub account login github

GitHub login via web page


- **Usage**:

```sh
x hub account login github
```

### x hub account login email

Email login (requires binding email first)


- **Usage**:

```sh
x hub account login email
```

### x hub account login verify

Manually check if login completed (use after auto-poll exits)


- **Usage**:

```sh
x hub account login verify <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Login ticket (optional, defaults to the ticket from the last poll) |


### x hub account logout

Logout account, clear local token and keys


- **Usage**:

```sh
x hub account logout
```

### x hub account info

View account info (name, region, email, plan) and cloud storage usage


- **Usage**:

```sh
x hub account info
```

### x hub account rename

Rename account


- **Usage**:

```sh
x hub account rename <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | New account name [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

Upgrade account plan (starter / pro, monthly or yearly)


- **Usage**:

```sh
x hub account upgrade
```

### x hub account bind

Bind email, enables email login after binding


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | Bind email |


### x hub account bind email

Bind email


- **Usage**:

```sh
x hub account bind email <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Email address |


### x hub account delete

Delete account (irreversible)


- **Usage**:

```sh
x hub account delete
```