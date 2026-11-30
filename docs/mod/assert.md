---
url: /mod/assert.md
---
# x assert

Test assertion tool for verifying test results.



Returns non-zero exit code on failure.

Project: https://github.com/x-bash/assert


::: tip Test Best Practices:
1. Use 'x assert -- [ test ]' for command success
2. Use 'x assert ! cmd' for expected failures
3. Quote variables: 'x assert === "$a" "$b"'
4. Negate with ^: 'x assert is-file ^nonexist'
5. Var leakage: 'x assert var save' → call function → 'x assert var cmp'
:::


## Examples

Test: verify command succeeds with return 0

```sh
x assert true [ 1 -eq 1 ]
```

Test: verify command fails with non-zero

```sh
x assert ! false
```

Test: ignore stderr, verify command succeeds

```sh
x assert exit-0 noisy_cmd
```

Test: batch verify multiple values are integers

```sh
x assert is-int 1 2 3 4 5
```

Test: batch verify multiple float numbers

```sh
x assert is-float 3.14 2.718 0.5
```

Test: batch verify multiple positive integers (&gt;0)

```sh
x assert is-positive 42 100 999
```

Test: batch verify multiple variables are set

```sh
x assert is-set HOME PATH USER
```

Test: batch verify multiple variables are unset (^negation)

```sh
x assert is-set ^UNDEFINED ^NOTSET ^EMPTY
```

Test: verify multiple values all equal (3+)

```sh
x assert === "$a" "$b" "$c" "$d"
```

Test: verify value is in multiple candidates

```sh
x assert == "$status" pending running completed failed
```

Test: complex regex match

```sh
x assert =~ "$str" "^[a-zA-Z0-9_]+$"
```

Test: glob matches any of multiple patterns (4+)

```sh
x assert =- "$file" "*.yml" "*.yaml" "*.json" "*.toml"
```

Test: batch verify multiple files exist

```sh
x assert is-file /etc/passwd /etc/hosts /etc/resolv.conf
```

Test: batch verify multiple directories exist

```sh
x assert is-folder /tmp /var /home
```

Test: batch verify multiple files do NOT exist (^negation)

```sh
x assert is-file ^nonexist1 ^nonexist2 ^nonexist3
```

Test: verify stdout output (heredoc)

```sh
x assert stdout echo hi <<EOF
hi
EOF

```

Test: verify stdout output (pipe)

```sh
echo expected | x assert stdout cat
```

Test: verify stderr output

```sh
x assert stderr grep pattern file <<EOF
pattern
EOF

```

Test: verify custom exit code

```sh
x assert return-42 mycmd
```

Test: save variable snapshot

```sh
x assert var save
```

Test: compare snapshot (detect variable leakage)

```sh
x assert var cmp
```

Test: detect if function accidentally modifies global variables

```sh
myfunc() { local x=1; y=2; }
x assert var save
myfunc
x assert var cmp

```

Test: allow new my_func_result variable (+declare)

```sh
x assert var save
my_func
x assert var cmp +my_func_result

```

Test: allow count and status to change (:declare)

```sh
x assert var save
process_data
x assert var cmp :count :status

```

Test: verify command fails with specific exit code

```sh
x assert exit-42 false
```

Test: combine multiple assertions for complex validation

```sh
x assert is-file /etc/passwd /etc/hosts && x assert is-folder /tmp /var
```

## Usage

```sh
x assert [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--`, `true` | Expect command to succeed (return 0). Example: x assert -- [ -f file ] |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x assert set-errexit](/mod/assert/set-errexit.md) | Enable errexit mode: exit script immediately on assertion failure |
| [x assert unset-errexit](/mod/assert/unset-errexit.md) | Disable errexit mode |
| [x assert var](/mod/assert/var.md) | Variable snapshot: save snapshot, cmp changes (+new/-removed/:changed), print snapshot |
| [x assert is-nonempty](/mod/assert/is-nonempty.md) | Expect file is non-empty (size &gt; 0) |
| [x assert is-int](/mod/assert/is-int.md) | Expect integer(s). Supports multiple values |
| [x assert is-float](/mod/assert/is-float.md) | Expect float(s) |
| [x assert is-positive](/mod/assert/is-positive.md) | Expect positive integer (&gt;0). Note: 0 is not positive |
| [x assert is-eq](/mod/assert/is-eq.md) | Expect two values equal |
| [x assert is-set](/mod/assert/is-set.md) | Expect variable is set. Use ^var to check unset |
| [x assert is-exsited](/mod/assert/is-exsited.md) | Expect file/folder exists |
| [x assert is-file](/mod/assert/is-file.md) | Expect regular file |
| [x assert is-folder](/mod/assert/is-folder.md) | Expect directory |
| [x assert is-pipe](/mod/assert/is-pipe.md) | Expect named pipe (FIFO) |
| [x assert is-socket](/mod/assert/is-socket.md) | Expect socket file |
| [x assert is-link](/mod/assert/is-link.md) | Expect symbolic link |
| [x assert is-readable](/mod/assert/is-readable.md) | Expect file is readable |
| [x assert is-writable](/mod/assert/is-writable.md) | Expect file is writable |
| [x assert is-executable](/mod/assert/is-executable.md) | Expect file is executable |
| [x assert ===](/mod/assert/===.md) | Expect all values equal |
| [x assert ==](/mod/assert/==.md) | Expect first value matches one in list |
| [x assert =-](/mod/assert/=-.md) | Expect value matches case pattern (glob) |
| [x assert ==-](/mod/assert/==-.md) | Expect value is included in provided values (case insensitive) |
| [x assert stdout](/mod/assert/stdout.md) | Expect stdout equals content from stdin (heredoc style) |
| [x assert stderr](/mod/assert/stderr.md) | Expect stderr equals content from stdin |
| [x assert ypart](/mod/assert/ypart.md) | Expect yml content to contain or equal expected |
