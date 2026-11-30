---
url: /mod/bwh/current.md
---
# x bwh current

View or modify the current VPS configuration.

## Examples

Sets the VEID for the current environment.  This changes which VPS the subsequent commands will affect.

```sh
x bwh current set veid=<new_veid>
```

Prints the current VPS configuration (config path, profile name, VEID, API key, and proxy settings) to the console.

```sh
x bwh current print
```

Gets the path to the current VPS configuration file and assigns it to the variable `x_`.

```sh
`x bwh current get_ config` or `x bwh current config_`
echo "$x_"

```

Gets the VEID of the currently selected VPS.

```sh
x bwh current getor veid
```

Sets the API key for the current VPS.

```sh
x bwh current import apikey:=<API KEY>
```

Clears the current VPS configuration variables.

```sh
x bwh current clear
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh current set](#x-bwh-current-set) | Set the value of the current VPS field, store it in the current environment with variables, and set multiple fields at once. |
| [x bwh current ls](#x-bwh-current-ls) | Lists the values for all fields of the current VPS |
| [x bwh current lsi](#x-bwh-current-lsi) | Lists all the fields of the current VPS and the corresponding environment variables |
| [x bwh current get](#x-bwh-current-get) | Obtain the value of the corresponding field of the current VPS and output it to stdout |
| [x bwh current get_](#x-bwh-current-get) | Gets the value of the profile field corresponding to the current VPS and assigns the value to the specified variable 'x_'. |
| [x bwh current getor](#x-bwh-current-getor) | Get the value of the field corresponding to the current VPS, take the default value if not, and output it to stdout |
| [x bwh current print](#x-bwh-current-print) | Displays the specified parameter information of the current VPS. |
| [x bwh current import](#x-bwh-current-import) | Obtain the value of the field corresponding to the current VPS, and then assign the value to the corresponding variable, you can assign multiple variables at once |
| [x bwh current clear](#x-bwh-current-clear) | clear the specified config yml file, empty use default config |
| [x bwh current let](#x-bwh-current-let) | TODO |


### x bwh current set

Set the value of the current VPS field, store it in the current environment with variables, and set multiple fields at once.


- **Usage**:

```sh
x bwh current set
```

### x bwh current ls

Lists the values for all fields of the current VPS


- **Usage**:

```sh
x bwh current ls
```

### x bwh current lsi

Lists all the fields of the current VPS and the corresponding environment variables


- **Usage**:

```sh
x bwh current lsi
```

### x bwh current get

Obtain the value of the corresponding field of the current VPS and output it to stdout


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x bwh current get veid](#x-bwh-current-get-veid) | View the VEID of the current VPS |
| [x bwh current get apikey](#x-bwh-current-get-apikey) | View the API Key for the current VPS |
| [x bwh current get config](#x-bwh-current-get-config) | View the path to the configuration file for the current VPS |
| [x bwh current get profile](#x-bwh-current-get-profile) | View the value of the profile name field for the current VPS environment |


### x bwh current get veid

View the VEID of the current VPS


- **Usage**:

```sh
x bwh current get veid
```

### x bwh current get apikey

View the API Key for the current VPS


- **Usage**:

```sh
x bwh current get apikey
```

### x bwh current get config

View the path to the configuration file for the current VPS


- **Usage**:

```sh
x bwh current get config
```

### x bwh current get profile

View the value of the profile name field for the current VPS environment


- **Usage**:

```sh
x bwh current get profile
```

### x bwh current get_

Gets the value of the profile field corresponding to the current VPS and assigns the value to the specified variable 'x_'.


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x bwh current get_ config](#x-bwh-current-get-config) | View the path to the configuration file for the current VPS |
| [x bwh current get_ profile](#x-bwh-current-get-profile) | View the value of the profile name field for the current VPS environment |
| [x bwh current get_ veid](#x-bwh-current-get-veid) | View the VEID of the current VPS |
| [x bwh current get_ apikey](#x-bwh-current-get-apikey) | View the API Key for the current VPS |


### x bwh current get_ config

View the path to the configuration file for the current VPS


- **Usage**:

```sh
x bwh current get_ config
```

### x bwh current get_ profile

View the value of the profile name field for the current VPS environment


- **Usage**:

```sh
x bwh current get_ profile
```

### x bwh current get_ veid

View the VEID of the current VPS


- **Usage**:

```sh
x bwh current get_ veid
```

### x bwh current get_ apikey

View the API Key for the current VPS


- **Usage**:

```sh
x bwh current get_ apikey
```

### x bwh current getor

Get the value of the field corresponding to the current VPS, take the default value if not, and output it to stdout


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x bwh current getor veid](#x-bwh-current-getor-veid) | Gets the value of the VEID field of the current VPS and outputs it to stdout |
| [x bwh current getor apikey](#x-bwh-current-getor-apikey) | Get the value of the API Key field of the current VPS and output it to stdout |
| [x bwh current getor config](#x-bwh-current-getor-config) | Get the path to the configuration file for the current VPS and output it to stdout |
| [x bwh current getor profile](#x-bwh-current-getor-profile) | Get the value of the name field of the configuration file for the current VPS environment and output it to stdout |


### x bwh current getor veid

Gets the value of the VEID field of the current VPS and outputs it to stdout


- **Usage**:

```sh
x bwh current getor veid
```

### x bwh current getor apikey

Get the value of the API Key field of the current VPS and output it to stdout


- **Usage**:

```sh
x bwh current getor apikey
```

### x bwh current getor config

Get the path to the configuration file for the current VPS and output it to stdout


- **Usage**:

```sh
x bwh current getor config
```

### x bwh current getor profile

Get the value of the name field of the configuration file for the current VPS environment and output it to stdout


- **Usage**:

```sh
x bwh current getor profile
```

### x bwh current print

Displays the specified parameter information of the current VPS.


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x bwh current print config](#x-bwh-current-print-config) | The current configuration information file for the VPS |
| [x bwh current print profile](#x-bwh-current-print-profile) | The profile for the VPS current environment |
| [x bwh current print veid](#x-bwh-current-print-veid) | Displays the VEID of the current VPS |
| [x bwh current print apikey](#x-bwh-current-print-apikey) | Displays the API key of the current VPS |
| [x bwh current print proxy](#x-bwh-current-print-proxy) | Displays the proxy information of the current VPS |


### x bwh current print config

The current configuration information file for the VPS


- **Usage**:

```sh
x bwh current print config
```

### x bwh current print profile

The profile for the VPS current environment


- **Usage**:

```sh
x bwh current print profile
```

### x bwh current print veid

Displays the VEID of the current VPS


- **Usage**:

```sh
x bwh current print veid
```

### x bwh current print apikey

Displays the API key of the current VPS


- **Usage**:

```sh
x bwh current print apikey
```

### x bwh current print proxy

Displays the proxy information of the current VPS


- **Usage**:

```sh
x bwh current print proxy
```

### x bwh current import

Obtain the value of the field corresponding to the current VPS, and then assign the value to the corresponding variable, you can assign multiple variables at once


- **Usage**:

```sh
x bwh current import
```

### x bwh current clear

clear the specified config yml file, empty use default config


- **Usage**:

```sh
x bwh current clear
```

### x bwh current let

TODO


- **Usage**:

```sh
x bwh current let
```