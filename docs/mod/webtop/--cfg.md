---
url: /mod/webtop/--cfg.md
---
# x webtop --cfg

Configuration Management

## Examples

Setting up the default Ubuntu system environment and KDE desktop environment

```sh
x webtop --cfg set os=ubuntu desktop=kde
```

View All Configurations

```sh
x webtop --cfg cat
```

## Usage

```sh
x webtop --cfg|cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop --cfg cat](#x-webtop-cfg-cat) | Output config item |
| [x webtop --cfg set](#x-webtop-cfg-set) | Setting up the Startup Configuration for the Webtop Container |
| [x webtop --cfg get](#x-webtop-cfg-get) | Output webtop config |


### x webtop --cfg cat

Output config item


- **Usage**:

```sh
x webtop --cfg|cfg cat
```

### x webtop --cfg set

Setting up the Startup Configuration for the Webtop Container


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x webtop --cfg set os=](#x-webtop-cfg-set-os) | system environment |
| [x webtop --cfg set desktop=](#x-webtop-cfg-set-desktop) | desktop environment |
| [x webtop --cfg set timezone=](#x-webtop-cfg-set-timezone) | timezone |
| [x webtop --cfg set locale=](#x-webtop-cfg-set-locale) | locale (Used to control the default language) |
| [x webtop --cfg set user=](#x-webtop-cfg-set-user) | HTTP Basic auth username, abc is default. |
| [x webtop --cfg set password=](#x-webtop-cfg-set-password) | HTTP Basic auth password, abc is default. If unset there will be no auth |


### x webtop --cfg set os=

system environment


- **Usage**:

```sh
x webtop --cfg|cfg set os= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `ubuntu` &#124; `debian` &#124; `alpine` &#124; `arch` &#124; `fedora` |


### x webtop --cfg set desktop=

desktop environment


- **Usage**:

```sh
x webtop --cfg|cfg set desktop= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `kde` &#124; `mate` &#124; `xfce` &#124; `i3` &#124; `icewm` ... |


### x webtop --cfg set timezone=

timezone


- **Usage**:

```sh
x webtop --cfg|cfg set timezone= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `auto` |


### x webtop --cfg set locale=

locale (Used to control the default language)


- **Usage**:

```sh
x webtop --cfg|cfg set locale= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `auto` &#124; `en_US.UTF-8` |


### x webtop --cfg set user=

HTTP Basic auth username, abc is default.


- **Usage**:

```sh
x webtop --cfg|cfg set user= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg set password=

HTTP Basic auth password, abc is default. If unset there will be no auth


- **Usage**:

```sh
x webtop --cfg|cfg set password= <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg get

Output webtop config


- **Usage**:

```sh
x webtop --cfg|cfg get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | configure key<br>`os` &#124; `desktop` &#124; `timezone` &#124; `locale` &#124; `user` ... |
