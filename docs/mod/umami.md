---
url: /mod/umami.md
---
# x umami

umami's CLI


::: tip Get Umami Cloud access token: https://umami.is/docs/cloud/api-key
- Interactive env use `x umami init` to initialize configuration. The configure will be saved locally.
- Run command `x umami --cfg token=<token>` to add access token.
- V2 API endpoint: https://api.umami.is (cloud) or http://&lt;self-hosted&gt;/api (self-hosted v2)
:::


## Examples

List all websites (default interactive table)

```sh
x umami site ls
```

List websites in CSV format

```sh
x umami site ls --csv
```

List websites in TSV format

```sh
x umami site ls --tsv
```

List websites in JSON format

```sh
x umami site ls --json
```

List websites in YAML format

```sh
x umami site ls --yml
```

Create a website

```sh
x umami site create mysite example.com
```

Get website statistics

```sh
x umami site stat x-cmd
```

Get website stats in JSON

```sh
x umami site stat x-cmd --json
```

Get pageviews

```sh
x umami site pv x-cmd
```

Get pageviews by day

```sh
x umami site pv x-cmd --unit day
```

Get active users now

```sh
x umami site active x-cmd
```

Get URL statistics

```sh
x umami site metric x-cmd --type url
```

Get country distribution

```sh
x umami site metric x-cmd --type country
```

Get browser statistics

```sh
x umami site metric x-cmd --type browser
```

Get OS statistics

```sh
x umami site metric x-cmd --type os
```

Get device statistics

```sh
x umami site metric x-cmd --type device
```

Get referrer statistics

```sh
x umami site metric x-cmd --type referrer
```

Get website events

```sh
x umami site event x-cmd
```

Reset website (delete all data)

```sh
x umami site reset x-cmd
```

Get event data

```sh
x umami event ls x-cmd
```

Get event field statistics

```sh
x umami event field x-cmd
```

Get event statistics summary

```sh
x umami event stat x-cmd
```

Get session statistics

```sh
x umami session stat x-cmd
```

Get current user info

```sh
x umami me ls --me
```

Get user teams

```sh
x umami me ls --teams
```

Get user websites

```sh
x umami me ls --websites
```

Configure token and endpoint

```sh
x umami --cfg set token=<your-token> endpoint=<endpoint>
```

Show current configuration

```sh
x umami --cur
```

Interactive configuration

```sh
x umami init
```

Create website under team

```sh
x umami site create mysite example.com --teamId <team-id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami cfg](/mod/umami/cfg.md) | Manage umami module configuration |
| [x umami cur](/mod/umami/cur.md) | Umami module configuration for managing the current session |
| [x umami init](/mod/umami/init.md) | Initializing configuration using an interactive form |
| [x umami site](/mod/umami/site.md) | Managing and tracking website operations |
| [x umami event](/mod/umami/event.md) | Get event data |
| [x umami me](/mod/umami/me.md) | Get current user info, teams, websites |
| [x umami session](/mod/umami/session.md) | Session related operations |
