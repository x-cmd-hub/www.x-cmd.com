---
url: /mod/hub/login.md
---
# x hub login

Login/register account


::: tip
Non-blocking login: send the printed URL to the user to authorize. The TOKEN and local config are already in place; once authorized (up to 60s), APIs and x hub subcommands just work - retry on 401 token_not_active meanwhile.
:::


## Examples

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

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub login website](#x-hub-login-website) | Open browser to log in and authorize |
| [x hub login wxqr](#x-hub-login-wxqr) | WeChat QR in terminal, scan to log in |
| [x hub login email](#x-hub-login-email) | Email verification login (requires a bound email) |
| [x hub login agent](#x-hub-login-agent) | Non-blocking: prints URL and TOKEN then exits with config saved; follow the printed HINT |


### x hub login website

Open browser to log in and authorize


- **Usage**:

```sh
x hub login website
```

### x hub login wxqr

WeChat QR in terminal, scan to log in


- **Usage**:

```sh
x hub login wxqr
```

### x hub login email

Email verification login (requires a bound email)


- **Usage**:

```sh
x hub login email
```

### x hub login agent

Non-blocking: prints URL and TOKEN then exits with config saved; follow the printed HINT


- **Usage**:

```sh
x hub login agent
```