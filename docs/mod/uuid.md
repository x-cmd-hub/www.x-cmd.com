---
url: /mod/uuid.md
---
# x uuid

Generate UUIDs (Universally Unique Identifiers), including UUIDv4 and UUIDv7 formats. UUIDv7 is time-ordered (RFC 9562, 2024), offering natural sortability and better database index locality than UUIDv4.


::: tip
This module was extracted from `x rand uuid` (since v0.8.13); `x rand uuid` now redirects to `x uuid`
:::

::: tip
Use v4 (`x uuid get`) for stronger randomness and timestamp concealment; use v7 for ordered scenarios like logging and sorting
:::


## Examples

Example: Generate a UUID

```sh
x uuid
```

Example: Generate a UUID (uses system command first, falls back to pv4)

```sh
x uuid get
```

Example: Generate a UUIDv7 (uses system UUID randomness with current v7 timestamp)

```sh
x uuid v7
```

Example: Generate a UUIDv4 (system command first, falls back to urandom)

```sh
x uuid v4
```

Example: Extract millisecond timestamp from a UUIDv7

```sh
x uuid parsev7 "019dd021-c7c0-7xxx-xxxx-xxxxxxxxxxxx"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x uuid get](/mod/uuid/get.md) | Generate UUID (uses system uuid/uuidgen command first, falls back to pv4) |
| [x uuid v4](/mod/uuid/v4.md) | Generate UUIDv4 (uses system command first, falls back to pure urandom generation) |
| [x uuid pv4](/mod/uuid/pv4.md) | Pure UUIDv4 generation (uses /dev/urandom, no dependency on system uuid/uuidgen) |
| [x uuid v7](/mod/uuid/v7.md) | Generate UUIDv7 (RFC 9562 time-ordered format).

Prefers system UUID randomness (/proc/sys/kernel/random/uuid or uuid/uuidgen) with a current v7 timestamp;

falls back to pure UUIDv7 (pv7) if no system UUID source is available. |
| [x uuid pv7](/mod/uuid/pv7.md) | Pure UUIDv7 generation (uses /dev/urandom, no dependency on system uuid/uuidgen) |
| [x uuid parsev7](/mod/uuid/parsev7.md) | Extract the encoded millisecond Unix timestamp from a UUIDv7 string |
