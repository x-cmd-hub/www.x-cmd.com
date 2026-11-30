---
url: /mod/git/sp.md
---
# x git sp

Mainly for optimizing access to Bitbucket, Codeberg, GitHub, and GitLab in China, including setting up short names and configuring proxies

## Examples

Set http, https, and socks5 proxies for github, gitlab, codeberg, and bitbucket, with the address localhost:9999；This is the most common scenario

```sh
x git sp setup localhost:9999

```

View the configuration status of the current service provider

```sh
x git sp status

```

Clear the contents of setup

```sh
x git sp cleanup
```

Configure short names and set proxies using HTTP/SSH

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x git sp setup](#x-git-sp-setup) | Initialize configuration service provider short name and set proxy |
| [x git sp cleanup](#x-git-sp-cleanup) | Clear the contents of setup |
| [x git sp status](#x-git-sp-status) | View the configuration status of the current service provider |


### x git sp setup

Initialize configuration service provider short name and set proxy


- **Examples**:

Set http, https, and socks5 proxies for github, gitlab, codeberg, and bitbucket, with the address localhost:9999；This is the most common scenario

```sh
x git sp setup localhost:9999

```

Setting up short names and configuring proxies using HTTP/SSH

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

- **Usage**:

```sh
x git sp setup [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--http` |  | Setup proxy using the http protocol |
| `--ssh` |  | Setup proxy using the SSH protocol |
| `--proxy` |  | Setup proxy using both http and SSH protocols |


### x git sp cleanup

Clear the contents of setup


- **Usage**:

```sh
x git sp cleanup
```

### x git sp status

View the configuration status of the current service provider


- **Usage**:

```sh
x git sp status
```