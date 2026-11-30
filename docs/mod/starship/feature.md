---
url: /mod/starship/feature.md
---
# x starship feature

Manage features of the current theme

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x starship feature use](#x-starship-feature-use) | Set the global theme feature. If the terminal environment is not specified, the value of the default terminal environment will be changed. |
| [x starship feature cat](#x-starship-feature-cat) | View the global feature config file |
| [x starship feature get](#x-starship-feature-get) | Get the value of the specified feature in the current environment |


### x starship feature use

Set the global theme feature. If the terminal environment is not specified, the value of the default terminal environment will be changed.


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x starship feature use zshplugin](#x-starship-feature-use-zshplugin) | Load default zsh plugins (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x starship feature use zshplugin

Load default zsh plugins (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Usage**:

```sh
x starship feature use zshplugin <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Strategy<br>`always` &#124; `never` &#124; `auto` |


### x starship feature cat

View the global feature config file


- **Usage**:

```sh
x starship feature cat
```

### x starship feature get

Get the value of the specified feature in the current environment


- **Usage**:

```sh
x starship feature get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | feature<br>`zshplugin` |
