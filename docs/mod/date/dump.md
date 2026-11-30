---
url: /mod/date/dump.md
---
# x date dump

Format the current time or a timestamp; defaults to ISO when --&lt;fmt&gt; is omitted

## Examples

Example: Output current time in ISO (dump default)

```sh
x date dump
```

Example: Explicitly request ISO format for current time

```sh
x date dump --iso
```

Example: UTC zero-timezone ISO format

```sh
x date dump --iso0
```

Example: String format suitable for filenames

```sh
x date dump --str
```

Example: Varname format

```sh
x date dump --varname
```

Example: UTC varname format (no timezone offset)

```sh
x date dump --varname0
```

Example: UTC short ID

```sh
x date dump --vlid
```

Example: Output in RFC 3339 format

```sh
x date dump --rfc
```

Example: Email header format (RFC 2822 / RFC 5322)

```sh
x date dump --email
```

Example: Custom strftime-style format output

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

Example: Go-style time format output

```sh
x date dump --go '2006-01-02 15:04:05 Z07:00'
```

Example: Convert timestamp to ISO (supports s/ms/decimal)

```sh
x date dump --iso 1743038674
```

Example: Convert timestamp to string format

```sh
x date dump --str 1743038674
```

Example: Convert timestamp to varname format

```sh
x date dump --varname 1743038674
```

Example: Convert timestamp to UTC short ID

```sh
x date dump --vlid 1743038674
```

Example: Specify timezone offset for output

```sh
x date dump --offset '+0000' --iso
```

Example: Add 1 day to now then format

```sh
x date dump -v 1d --iso
```

Example: Reverse: output raw epoch seconds

```sh
x date dump --second 1743038674
```

## Usage

```sh
x date dump [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Optional timestamp (seconds/milliseconds/decimal); uses current time when omitted |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--iso` | ISO format YYYY-MM-DDThh:mm:ss+tz |
| `--str` | String format YYYY-MM-DD_hh:mm:ss+tz (suitable for filenames) |
| `--varname` | Varname format YYYY_MM_DD_hh_mm_ss_tz |
| `--vlid` | UTC short ID YYMMDD_hhmmss (variable length ID) |
| `--rfc` | RFC 3339 format YYYY-MM-DD hh:mm:ss+tz (ISO 8601 compatible, space-separated) |
| `--email` | Email header format (RFC 2822 / RFC 5322): 'Fri, 27 Mar 2026 09:24:34 +0800' |
| `--fmt` | Custom strftime format string; supports %Y %y %m %d %H %M %S %z %:z %_z %a %A %b %B %N %[1-9]N %% |
| `--go` | Go-style time format (reference 2006-01-02 15:04:05 MST); auto-translated to --fmt |
| `--offset` | Explicit timezone offset (e.g. +0800 / -0500 / +0000); defaults to system TZ when omitted |
| `--second` | Reverse: output raw epoch seconds (other --&lt;fmt&gt; flags produce date strings) |
| `-v` | Apply time delta (humantime units: 1d/2h/30m/1y1mo or bare seconds), then format |
