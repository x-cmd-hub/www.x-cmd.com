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



::: tip
Non-blocking login: send the printed URL to the user to authorize. The TOKEN and local config are already in place; once authorized (up to 60s), APIs and x hub subcommands just work - retry on 401 token_not_active meanwhile.
:::


- **Examples**:

Login/register account (unified auth), AI agents can run this directly

```sh
x hub login
```

Open browser to authorize login (GitHub/WeChat/email available in browser)

```sh
x hub login website
```

WeChat QR login directly in terminal (owner-authenticated, no consent page)

```sh
x hub login wxqr
```

Email verification login (owner-authenticated, no consent page)

```sh
x hub login email <email>
```

Non-blocking login: prints URL and TOKEN, config saved, returns immediately

```sh
x hub login agent
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub account login website](#x-hub-account-login-website) | Open browser to log in and authorize |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | WeChat QR in terminal, scan to log in |
| [x hub account login email](#x-hub-account-login-email) | Email verification login (requires a bound email) |
| [x hub account login agent](#x-hub-account-login-agent) | Non-blocking: prints URL and TOKEN then exits with config saved; follow the printed HINT |


### x hub account login website

Open browser to log in and authorize


- **Usage**:

```sh
x hub account login website
```

### x hub account login wxqr

WeChat QR in terminal, scan to log in


- **Usage**:

```sh
x hub account login wxqr
```

### x hub account login email

Email verification login (requires a bound email)


- **Usage**:

```sh
x hub account login email
```

### x hub account login agent

Non-blocking: prints URL and TOKEN then exits with config saved; follow the printed HINT


- **Usage**:

```sh
x hub account login agent
```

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