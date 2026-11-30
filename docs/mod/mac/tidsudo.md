---
url: /mod/mac/tidsudo.md
---
# x mac tidsudo

Manage TouchID support for sudo authentication

## Examples

Use fingerprint (TouchID) for sudo authentication, falling back to password verification on failure

```sh
x mac tidsudo enable
```

Check the current TouchID authentication status

```sh
x mac tidsudo status
```

Disable TouchID for sudo authentication, reverting to password-only verification

```sh
x mac tidsudo disable
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac tidsudo status](#x-mac-tidsudo-status) | Check whether TouchID is enabled for sudo authentication |
| [x mac tidsudo enable](#x-mac-tidsudo-enable) | Use fingerprint (TouchID) for sudo authentication, falling back to password verification on failure |
| [x mac tidsudo disable](#x-mac-tidsudo-disable) | Disable TouchID for sudo authentication, reverting to password-only verification |


### x mac tidsudo status

Check whether TouchID is enabled for sudo authentication


- **Usage**:

```sh
x mac tidsudo status
```

### x mac tidsudo enable

Use fingerprint (TouchID) for sudo authentication, falling back to password verification on failure


- **Usage**:

```sh
x mac tidsudo enable
```

### x mac tidsudo disable

Disable TouchID for sudo authentication, reverting to password-only verification


- **Usage**:

```sh
x mac tidsudo disable
```