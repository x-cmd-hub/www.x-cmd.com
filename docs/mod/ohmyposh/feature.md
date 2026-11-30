---
url: /mod/ohmyposh/feature.md
---
# x ohmyposh feature

Manage features of the current theme

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ohmyposh feature use](#x-ohmyposh-feature-use) | Set the global theme feature. If the terminal environment is not specified, the value of the default terminal environment will be changed. |
| [x ohmyposh feature cat](#x-ohmyposh-feature-cat) | View the global feature config file |
| [x ohmyposh feature get](#x-ohmyposh-feature-get) | Get the value of the specified feature in the current environment |


### x ohmyposh feature use

Set the global theme feature. If the terminal environment is not specified, the value of the default terminal environment will be changed.


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x ohmyposh feature use zshplugin](#x-ohmyposh-feature-use-zshplugin) | Load default zsh plugins (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x ohmyposh feature use zshplugin

Load default zsh plugins (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Usage**:

```sh
x ohmyposh feature use zshplugin <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Strategy<br>`always` &#124; `never` &#124; `auto` |


### x ohmyposh feature cat

View the global feature config file


- **Usage**:

```sh
x ohmyposh feature cat
```

### x ohmyposh feature get

Get the value of the specified feature in the current environment


- **Usage**:

```sh
x ohmyposh feature get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | feature<br>`zshplugin` |
