---
url: /mod/termux/prop.md
---
# x termux prop

Output detailed Termux system property information (nearly a thousand items), beautified based on the getprop command information.

## Examples

View Termux property information, equivalent to -&gt; x termux pp ls

```sh
x termux pp
```

Output all Termux property information and filter for a specific property using grep.

```sh
x termux pp | grep <property>
```

Output all Termux property information and filter for properties starting with "sms" using a regular expression, equivalent to -&gt; x termux pp ls ^sms

```sh
x termux pp ^sms
```

Output all Termux property information in JSON format and filter for properties starting with "sms" using a regular expression, equivalent to -&gt; x termux pp ls -j ^sms

```sh
x termux pp -j ^sms
```

Get specific Termux property information - gsm.sim.operator.alpha, equivalent to -&gt; getprop gsm.sim.operator.alpha

```sh
x termux pp get gsm.sim.operator.alpha
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x termux prop ls](#x-termux-prop-ls) | Output all Termux property information -&gt; This is the default subcommand of x termux pp. |
| [x termux prop get](#x-termux-prop-get) | Get specific Termux property information, equivalent to the getprop command. Users might as well directly call the getprop command. |


### x termux prop ls

Output all Termux property information -&gt; This is the default subcommand of x termux pp.


- **Examples**:

Output all Termux property information in JSON format.

```sh
x termux pp ls -j
```

- **Usage**:

```sh
x termux prop|pp ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Regular expression used to filter Termux property information. |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | Output all Termux property information in JSON format. |
| `-y`, `--yml` | Output all Termux property information in YAML format. |


### x termux prop get

Get specific Termux property information, equivalent to the getprop command. Users might as well directly call the getprop command.


- **Usage**:

```sh
x termux prop|pp get
```