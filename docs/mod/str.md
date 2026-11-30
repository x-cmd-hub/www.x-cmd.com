---
url: /mod/str.md
---
# x str

High-performance string manipulation module providing rich string operations.

Supports case conversion, trim, split, replace, encoding/decoding, hash calculation, etc.

Low-level module, subcommand-level help not supported.


::: tip This is a low-level high-performance module, all TLDR examples are at root level.
Supports both pipe input and argument input.
:::

::: info The `split` family uses `eval` to write results back into a caller-side
shell array, so it only works in bash/zsh — not in shells without array

syntax (e.g. dash/sh).

Required form:  x str split &lt;delim&gt; &lt;array_name&gt; &lt;&lt;&lt; &lt;string&gt;

The last argument is the destination array name; the here-string form

is recommended for consistent behavior across shells.
:::


## Examples

Example: convert string to uppercase

```sh
x str upper hello
```

Example: convert string to lowercase via pipe

```sh
echo "Hello World" | x str lower
```

Example: trim whitespace from both ends

```sh
x str trim "  hello  "
```

Example: trim leading whitespace

```sh
x str triml "  hello"
```

Example: trim trailing whitespace

```sh
x str trimr "hello  "
```

Example: slice index 1 to 3 (result: bc)

```sh
x str slice abcdef 1:3
```

Example: slice excluding last char (result: abcde)

```sh
x str slice abcdef 0:-1
```

Example: slice excluding last 2 chars (result: abcd)

```sh
x str slice abcdef 0:-2
```

Example: slice from index 2 to end (result: cdef)

```sh
x str slice abcdef 2:
```

Example: slice from start to index 3 (result: abc)

```sh
x str slice abcdef :3
```

Example: slice last 3 chars (result: def)

```sh
x str slice abcdef -3:
```

Example: slice from -5 to -2 (result: bcd)

```sh
x str slice abcdef -5:-2
```

Example: extract 3 chars from index 2, C-style (result: cde)

```sh
x str substr abcdef 2 3
```

Example: split via here-string, results written into array arr

```sh
x str split "," arr <<<a,b,c
```

Example: split then print every array element

```sh
x str split "," arr <<<a,b,c; echo "${arr[@]}"
```

Example: split by colon and print each segment on its own line

```sh
x str split ":" parts <<<"path:to:file"; printf '%s\n' "${parts[@]}"
```

Example: replace first occurrence

```sh
x str replace "hello world" world bash
```

Example: replace all occurrences

```sh
x str replace_all "a,b,a" a x
```

Example: join strings with comma

```sh
x str join "," a b c
```

Example: calculate string length

```sh
x str len hello
```

Example: check if string starts with 'he'

```sh
x str startswith "hello" "he"
```

Example: check if string ends with 'lo'

```sh
x str endswith "hello" "lo"
```

Example: Base64 encode

```sh
x str base64 hello
```

Example: Base64 decode

```sh
x str unbase64 aGVsbG8=
```

Example: calculate MD5 hash

```sh
x str md5 hello
```

Example: calculate SHA256 hash

```sh
x str sha256 hello
```

Example: convert DOS to Unix line endings

```sh
x str dos2unix file.txt
```

Example: convert Unix to DOS line endings

```sh
x str unix2dos file.txt
```

Example: repeat character 10 times

```sh
x str repeat "*" 10
```

Example: find substring index

```sh
x str indexof "hello world" world
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x str upper](/mod/str/upper.md) | Convert string to uppercase |
| [x str lower](/mod/str/lower.md) | Convert string to lowercase |
| [x str trim](/mod/str/trim.md) | Remove whitespace from both ends |
| [x str triml](/mod/str/triml.md) | Remove leading whitespace |
| [x str trimr](/mod/str/trimr.md) | Remove trailing whitespace |
| [x str split](/mod/str/split.md) | Split string by delimiter |
| [x str replace](/mod/str/replace.md) | Replace first occurrence of substring |
| [x str replace_all](/mod/str/replace_all.md) | Replace all occurrences of substring |
| [x str md5](/mod/str/md5.md) | Calculate MD5 hash |
| [x str sha256](/mod/str/sha256.md) | Calculate SHA256 hash |
| [x str base64](/mod/str/base64.md) | Base64 encoding |
| [x str unbase64](/mod/str/unbase64.md) | Base64 decoding |
| [x str join](/mod/str/join.md) | Join strings with separator |
| [x str len](/mod/str/len.md) | Calculate string length |
| [x str slice](/mod/str/slice.md) | Extract substring (0-based index). Two styles:
- slice: Python-style with colon-separated start:end (e.g. 1:3, 0:-1), negative indices count from end
- substr: C-style with start position and length (e.g. substr str 2 3) |
| [x str startswith](/mod/str/startswith.md) | Check if string starts with specified prefix |
| [x str endswith](/mod/str/endswith.md) | Check if string ends with specified suffix |
| [x str indexof](/mod/str/indexof.md) | Find the index of substring in string |
| [x str repeat](/mod/str/repeat.md) | Repeat string specified number of times |
| [x str work](/mod/str/work.md) | String batch processing framework |
| [x str ml](/mod/str/ml.md) | Multi-line text processing (wrap, trim, etc.) |
| [x str regex](/mod/str/regex.md) | Regular expression matching |
| [x str dos2unix](/mod/str/dos2unix.md) | Convert DOS/Windows line endings to Unix |
| [x str unix2dos](/mod/str/unix2dos.md) | Convert Unix line endings to DOS/Windows |
