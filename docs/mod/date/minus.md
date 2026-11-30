---
url: /mod/date/minus.md
---
# x date minus

Compute the difference between two times (output seconds, human-readable duration, or days); accepts epoch seconds or date strings; single arg computes distance to now

## Usage

```sh
x date minus <#1> <#2> <#3>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | First time (epoch seconds or date string) |
| `#2` | Second time (optional, defaults to now) |
| `#3` | Modifiers: --human outputs 1d2h3m4s, --day rounds to days (away from zero) |
