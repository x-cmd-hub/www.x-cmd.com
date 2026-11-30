---
url: /mod/rand.md
---
# x rand

Generate random data including UUIDs, integers, floats, strings, email addresses, IP addresses, etc.

## Examples

Example: Generate random integer between 0-32767

```sh
x rand
```

Example: Generate random integer between 0-32767

```sh
x rand int
```

Example: Generate random integer between 1-100

```sh
x rand int 1 100
```

Example: Generate random float between 0-100 with 4 decimal places

```sh
x rand float 0 100 4
```

Example: Generate 6 random digits

```sh
x rand digit 6
```

Example: Generate UUID

```sh
x rand uuid
```

Example: Generate UUIDv7 format unique identifier

```sh
x rand uuidv7
```

Example: Generate 16-character random string

```sh
x rand string 16
```

Example: Generate 5 random 8-character strings

```sh
x rand string 8 5
```

Example: Generate 10-character random alphabetic string

```sh
x rand alpha 10
```

Example: Generate 12-character random alphanumeric string

```sh
x rand alphanum 12
```

Example: Generate 8-character random lowercase letters

```sh
x rand lower 8
```

Example: Generate 8-character random uppercase letters

```sh
x rand upper 8
```

Example: Generate random email address

```sh
x rand email
```

Example: Generate 5 random email addresses

```sh
x rand email 5
```

Example: Generate random IP address

```sh
x rand ip
```

Example: Generate 10 random IP addresses

```sh
x rand ip 10
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x rand uuid](/mod/rand/uuid.md) | Generate UUID (Universally Unique Identifier) |
| [x rand uuidv7](/mod/rand/uuidv7.md) | Generate UUIDv7 format unique identifier |
| [x rand int](/mod/rand/int.md) | Generate random integer in specified range |
| [x rand float](/mod/rand/float.md) | Generate random float in specified range |
| [x rand decimal](/mod/rand/decimal.md) | Generate random decimal between 0 and 1 |
| [x rand digit](/mod/rand/digit.md) | Generate random digit string of specified length |
| [x rand string](/mod/rand/string.md) | Generate random string (including letters, numbers and special characters) |
| [x rand alpha](/mod/rand/alpha.md) | Generate random alphabetic string |
| [x rand alphanum](/mod/rand/alphanum.md) | Generate random alphanumeric string |
| [x rand lower](/mod/rand/lower.md) | Generate random lowercase alphabetic string |
| [x rand upper](/mod/rand/upper.md) | Generate random uppercase alphabetic string |
| [x rand email](/mod/rand/email.md) | Generate random email address |
| [x rand ip](/mod/rand/ip.md) | Generate random IPv4 address |
