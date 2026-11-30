---
url: /mod/str/slice.md
---
# x str slice

Extract substring (0-based index). Two styles:
- slice: Python-style with colon-separated start:end (e.g. 1:3, 0:-1), negative indices count from end
- substr: C-style with start position and length (e.g. substr str 2 3)

## Usage

```sh
x str slice|substr
```