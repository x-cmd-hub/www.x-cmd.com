---
url: /mod/shodan/alert.md
---
# x shodan alert

Alert management

## Examples

Intertactive UI for viewing the details for a network alert

```sh
x shodan alert ls
```

Terminal table for viewing the details for a network alert

```sh
x shodan alert ll
```

Delete alert based on Alert ID

```sh
x shodan alert rm <alert ID>
```

Change the IP address associated with the alert to 1.1.1.1

```sh
x shodan alert edit <alert ID> 1.1.1.1
```

Get the details for a network alert

```sh
x shodan alert info <alert ID>
```

Create a Shodan alert named "google" for the target host 8.8.8.8. The alert will expire after 300 seconds

```sh
x shodan alert create google 8.8.8.8 --expire 300
```

View available trigger names, matching rules, and descriptions

```sh
x shodan alert trigger ls
```

Display data with termini table

```sh
x shodan alert trigger ll
```

Add the specified trigger to the specified &lt;Alert ID&gt;. This trigger will monitor port 22 of the target host 8.8.8.8.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Trigger an alert when &lt;trigger name&gt; is detected

```sh
x shodan alert trigger enable <Alert ID> <trigger name>
```

Remove from Whitelist; Start getting notifications again for the specified trigger

```sh
x shodan alert trigger rm <Alert ID> <trigger name>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan alert ls](#x-shodan-alert-ls) | Intertactive UI for viewing the details for a network alert |
| [x shodan alert ll](#x-shodan-alert-ll) | Terminal table for viewing the details for a network alert |
| [x shodan alert info](#x-shodan-alert-info) | Get the details for a network alert |
| [x shodan alert create](#x-shodan-alert-create) | Create an alert to monitor a network range |
| [x shodan alert rm](#x-shodan-alert-rm) | Delete an alert |
| [x shodan alert edit](#x-shodan-alert-edit) | Edit the networks monitored in an alert |
| [x shodan alert trigger](#x-shodan-alert-trigger) | triggers management |


### x shodan alert ls

Intertactive UI for viewing the details for a network alert


- **Usage**:

```sh
x shodan alert ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | output raw JSON data |
| `--csv` | output raw CSV data |
| `--app` | Display data with Intertactive UI |


### x shodan alert ll

Terminal table for viewing the details for a network alert


- **Usage**:

```sh
x shodan alert ll
```

### x shodan alert info

Get the details for a network alert


- **Usage**:

```sh
x shodan alert info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | An alert ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | output raw JSON data |
| `--csv` | output raw CSV data |
| `--app` | Display data with termini table |


### x shodan alert create

Create an alert to monitor a network range


- **Usage**:

```sh
x shodan alert create [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Name of alert |
| `#2` | IP |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--expire` | Number of seconds that the alert should be active |
| `--json` | output raw JSON data |
| `--app` | Display data with yml |


### x shodan alert rm

Delete an alert


- **Usage**:

```sh
x shodan alert rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | An alert ID |


### x shodan alert edit

Edit the networks monitored in an alert


- **Usage**:

```sh
x shodan alert edit|ed [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | An alert ID |
| `#2` | IP |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | output raw JSON data |
| `--app` | Ignore the specified service when it is matched for the trigger. |


### x shodan alert trigger

triggers management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x shodan alert trigger add](#x-shodan-alert-trigger-add) | Add to Whitelist; Ignore the specified service when it is matched for the trigger. |
| [x shodan alert trigger rm](#x-shodan-alert-trigger-rm) | Remove from Whitelist; Start getting notifications again for the specified trigger |
| [x shodan alert trigger enable](#x-shodan-alert-trigger-enable) | Enable a trigger; Get notifications when the specified trigger is met |
| [x shodan alert trigger disable](#x-shodan-alert-trigger-disable) | Disable a trigger; Stop getting notifications for the specified trigger |
| [x shodan alert trigger ls](#x-shodan-alert-trigger-ls) | Get a list of available triggers |
| [x shodan alert trigger ll](#x-shodan-alert-trigger-ll) | Display data with termini table |


### x shodan alert trigger add

Add to Whitelist; Ignore the specified service when it is matched for the trigger.


- **Usage**:

```sh
x shodan alert trigger add <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | An alert ID |
| `#2` | Trigger name |
| `#3` | Service specified in the format "ip:port" (ex. "1.1.1.1:80") |


### x shodan alert trigger rm

Remove from Whitelist; Start getting notifications again for the specified trigger


- **Usage**:

```sh
x shodan alert trigger rm <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | An alert ID |
| `#2` | Trigger name |


### x shodan alert trigger enable

Enable a trigger; Get notifications when the specified trigger is met


- **Usage**:

```sh
x shodan alert trigger enable <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | An alert ID |
| `#2` | Trigger name |


### x shodan alert trigger disable

Disable a trigger; Stop getting notifications for the specified trigger


- **Usage**:

```sh
x shodan alert trigger disable <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | An alert ID |
| `#2` | Trigger name |


### x shodan alert trigger ls

Get a list of available triggers


- **Usage**:

```sh
x shodan alert trigger ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | output raw JSON data |
| `--csv` | output raw CSV data |
| `--app` | Display data with Intertactive UI |


### x shodan alert trigger ll

Display data with termini table


- **Usage**:

```sh
x shodan alert trigger ll
```