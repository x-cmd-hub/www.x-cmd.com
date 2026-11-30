---
url: /mod/umami/event.md
---
# x umami event

Get event data

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami event ls](#x-umami-event-ls) | Gets website event and field key record counts within a given time range |
| [x umami event field](#x-umami-event-field) | Gets website field key and value record counts within a given time range |
| [x umami event stat](#x-umami-event-stat) | Gets summarized website events, fields, and records within a given time range |


### x umami event ls

Gets website event and field key record counts within a given time range


- **Examples**:

Get event list (default interactive table)

```sh
x umami event ls x-cmd
```

Get events in CSV format

```sh
x umami event ls x-cmd --csv
```

Get events in JSON format

```sh
x umami event ls x-cmd --raw
```

Get events in time range

```sh
x umami event ls x-cmd --startAt 0 --endAt 9999999999999
```

Filter by event name

```sh
x umami event ls x-cmd --event pageview
```

- **Usage**:

```sh
x umami event ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | website &lt;name&gt; or .id=&lt;workflow_id&gt; |


### x umami event field

Gets website field key and value record counts within a given time range


- **Examples**:

Get event field stats (default interactive table)

```sh
x umami event field x-cmd
```

Get field stats in CSV format

```sh
x umami event field x-cmd --csv
```

Get field stats in JSON format

```sh
x umami event field x-cmd --raw
```

Get field stats in time range

```sh
x umami event field x-cmd --startAt 0 --endAt 9999999999999
```

- **Usage**:

```sh
x umami event field <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | website &lt;name&gt; or .id=&lt;workflow_id&gt; |


### x umami event stat

Gets summarized website events, fields, and records within a given time range


- **Examples**:

Get event statistics summary

```sh
x umami event stat x-cmd
```

Get stats in JSON format

```sh
x umami event stat x-cmd --json
```

Get stats in time range

```sh
x umami event stat x-cmd --startAt 0 --endAt 9999999999999
```

- **Usage**:

```sh
x umami event stat <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | website &lt;name&gt; or .id=&lt;workflow_id&gt; |
