---
url: /mod/umami/site.md
---
# x umami site

Managing and tracking website operations

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami site ls](#x-umami-site-ls) | List all tracked websites |
| [x umami site create](#x-umami-site-create) | Creates a website |
| [x umami site active](#x-umami-site-active) | Gets the number of active users on a website |
| [x umami site event](#x-umami-site-event) | Gets events within a given time range |
| [x umami site pv](#x-umami-site-pv) | Gets pageviews within a given time range |
| [x umami site stats](#x-umami-site-stats) | Gets summarized website statistics |
| [x umami site metric](#x-umami-site-metric) | Gets metrics for a given time range |
| [x umami site reset](#x-umami-site-reset) | Resets a website by removing all data related to the website |


### x umami site ls

List all tracked websites


- **Examples**:

List websites (default interactive)

```sh
x umami site ls
```

List in CSV

```sh
x umami site ls --csv
```

List in TSV

```sh
x umami site ls --tsv
```

List in JSON

```sh
x umami site ls --json
```

- **Usage**:

```sh
x umami site ls
```

### x umami site create

Creates a website


- **Examples**:

Create a website

```sh
x umami site create mysite example.com
```

Create website under team

```sh
x umami site create mysite example.com --teamId <team-id>
```

Create website with share ID

```sh
x umami site create mysite example.com --shareId <share-id>
```

- **Usage**:

```sh
x umami site create <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The name of the website in Umami |
| `#2` | The full domain of the tracked website |


### x umami site active

Gets the number of active users on a website


- **Examples**:

Get active users on a website (default interactive table)

```sh
x umami site active x-cmd
```

Get active users (raw data)

```sh
x umami site active x-cmd --raw
```

Get active users in JSON format

```sh
x umami site active x-cmd --json
```

Get active users by website ID

```sh
x umami site active .id=abc123
```

- **Usage**:

```sh
x umami site active <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | website &lt;name&gt; or .id=&lt;websiteId&gt; |


### x umami site event

Gets events within a given time range


- **Examples**:

Get website events (default interactive table)

```sh
x umami site event x-cmd
```

Get website events (raw data)

```sh
x umami site event x-cmd --raw
```

Get website events in JSON format

```sh
x umami site event x-cmd --json
```

Get events by day

```sh
x umami site event x-cmd --unit day
```

Get events in time range

```sh
x umami site event x-cmd --startAt 0 --endAt 9999999999999
```

Get events with timezone

```sh
x umami site event x-cmd --timezone America/New_York
```

- **Usage**:

```sh
x umami site event <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | website &lt;name&gt; or .id=&lt;websiteId&gt; |


### x umami site pv

Gets pageviews within a given time range


- **Examples**:

Get pageviews (default interactive table)

```sh
x umami site pv x-cmd
```

Get pageviews (raw data)

```sh
x umami site pv x-cmd --raw
```

Get pageviews in JSON format

```sh
x umami site pv x-cmd --json
```

Get pageviews by day

```sh
x umami site pv x-cmd --unit day
```

Get pageviews by month

```sh
x umami site pv x-cmd --unit month
```

Get pageviews in time range

```sh
x umami site pv x-cmd --startAt 0 --endAt 9999999999999
```

Get pageviews with timezone

```sh
x umami site pv x-cmd --timezone America/New_York
```

- **Usage**:

```sh
x umami site pv <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | website &lt;name&gt; or .id=&lt;workflow_id&gt; |


### x umami site stats

Gets summarized website statistics


- **Examples**:

Get website statistics (default interactive table)

```sh
x umami site stat x-cmd
```

Get raw format output

```sh
x umami site stat x-cmd --raw
```

Get stats in JSON format

```sh
x umami site stat x-cmd --json
```

Filter stats by country

```sh
x umami site stat x-cmd --country CN
```

Filter stats by OS

```sh
x umami site stat x-cmd --os linux
```

- **Usage**:

```sh
x umami site stats <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | website &lt;name&gt; or .id=&lt;websiteId&gt; |


### x umami site metric

Gets metrics for a given time range


- **Examples**:

Get URL statistics (default interactive table)

```sh
x umami site metric x-cmd --type url
```

Get URL statistics (raw data)

```sh
x umami site metric x-cmd --type url --raw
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

Get event statistics

```sh
x umami site metric x-cmd --type event
```

Get top 10 URLs

```sh
x umami site metric x-cmd --type url --limit 10
```

Get country distribution in time range

```sh
x umami site metric x-cmd --type country --startAt 0 --endAt 9999999999999
```

- **Usage**:

```sh
x umami site metric <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | website &lt;name&gt; or .id=&lt;workflow_id&gt; |


### x umami site reset

Resets a website by removing all data related to the website


- **Examples**:

Reset website (delete all data)

```sh
x umami site reset x-cmd
```

Reset website by ID

```sh
x umami site reset .id=abc123
```

- **Usage**:

```sh
x umami site reset <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | website &lt;name&gt; or .id=&lt;workflow_id&gt; |
